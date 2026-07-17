# Design Doc: Multi-Cluster Observability Platform (Metrics, Logs, Alerting)

**Status:** Implemented (reference design for [`k8s-observability-stack`](https://github.com/jnnishad/k8s-observability-stack))
**Author:** Jaihind Nishad
**Reviewers:** (platform-eng, SRE)

## Context

Kubernetes workloads run across multiple clusters spanning on-prem
OpenStack, Azure, and Hetzner Cloud. Each cluster originally shipped
with its own Prometheus + Grafana instance, clicked together
per-cluster: dashboards drifted between clusters, alert rules were
edited ad hoc in the Grafana UI with no review or history, and
answering "is this a problem on one cluster or everywhere" meant
manually checking N separate Grafana instances.

This doc describes the design actually implemented as
`k8s-observability-stack`: a centralized, multi-cluster observability
platform where every cluster's telemetry lands in one place, and every
dashboard/alert is version-controlled.

## Goals

- One place to ask "is this happening on one cluster or all of them"
- Dashboards and alert rules defined as code, reviewed via PR, with
  history — not edited by hand in a UI
- Onboarding a new cluster to full observability parity with every
  existing cluster is a config change, not a rebuild
- Survive a single cluster's observability agent failing without
  losing visibility into every other cluster

## Non-goals

- Distributed tracing (this design covers metrics and logs; tracing
  was deliberately deferred as a separate initiative given the
  clusters' workloads were not yet consistently instrumented for it)
- Long-term (>1 year) metrics retention/cold storage strategy — this
  design covers the operational retention window (13 months in Mimir's
  default config), not a data-warehouse-scale archival plan

## Proposed design

### Metrics: Prometheus → Mimir

Each cluster runs a lightweight Prometheus (via the kube-prometheus-stack
Helm chart) scoped to **local scraping only** — it does not serve
long-term queries itself. Each cluster's Prometheus remote-writes
into a central Grafana Mimir instance, which is the actual source of
truth for querying and alerting across all clusters. This keeps
per-cluster Prometheus instances small and disposable (losing one
loses a few minutes of buffered data, not history) while giving a
single multi-cluster query surface in Mimir.

A `cluster` label is injected at the remote-write layer (not left to
each workload to set correctly), guaranteeing every metric is
attributable to its source cluster without relying on scrape configs
being consistent everywhere.

### Logs: Alloy → Loki

Grafana Alloy runs as a DaemonSet per cluster, tailing container logs
and forwarding to a central Loki instance — mirroring the
metrics pattern (local collection, centralized storage/query) for the
same reasons: a logging agent crash on one node loses that node's
buffer, not cluster-wide log history, and Loki gives one query surface
across every cluster.

### Dashboards and alerts as code

Dashboards are Grafana JSON model files checked into
`k8s-observability-stack`, applied via the Grafana provisioning
sidecar (ConfigMap-mounted, auto-reloaded — no manual "import
dashboard" step). Alert rules are Prometheus/Mimir rule-group YAML,
also checked in and applied via the ruler API. A new cluster gets the
same dashboards and alert rules as every existing one by running
`scripts/bootstrap.sh` against it — parity is structural, not a manual
checklist.

### Alerting philosophy

Alert rules follow the multi-window burn-rate approach detailed in
[`sre-slo-toolkit`](https://github.com/jnnishad/sre-slo-toolkit) rather
than static single-threshold alerts (e.g. "CPU > 80%") — the goal is
alerting on symptoms that map to actual SLO risk, not on every resource
metric crossing an arbitrary line.

## Alternatives considered

**Federation (each cluster's Prometheus federates into a central
Prometheus).** Rejected: federation still requires each cluster's
Prometheus to stay up and reachable for the central instance to scrape
it, and doesn't solve long-term retention any better than remote-write
does — remote-write's push model tolerates a cluster's network being
temporarily unreachable (buffers and retries) better than a pull-based
federation scrape does.

**Fully separate observability stack per cluster, unified only via a
shared Grafana with multiple datasources.** This was the original
state and is exactly what motivated this redesign — cross-cluster
queries (e.g. "show me this metric across every cluster on one graph")
aren't possible when each cluster is a separate datasource with
separate retention and no shared label schema.

**Managed SaaS observability platform (Grafana Cloud, Datadog).**
Viable and simpler operationally, but self-hosting Mimir/Loki was
chosen given the on-prem OpenStack footprint already required
self-managed infrastructure for other reasons, and centralizing spend
on a per-metric-series SaaS billing model was a cost concern at this
telemetry volume across multiple clusters. Worth revisiting if the
operational burden of self-hosting outweighs the cost delta.

## Rollout (as actually executed)

1. Stood up central Mimir + Loki with no traffic
2. Migrated one lower-traffic cluster's remote-write target first,
   validated dashboards/alerts matched pre-migration behavior
   before cutting over its Grafana datasource
3. Repeated per cluster, decommissioning each cluster's standalone
   Grafana only after its dashboards were confirmed working against
   the central stack
4. Removed per-cluster Prometheus long-term storage last, once
   confident remote-write had been reliable for each cluster

## Known limitations

- Remote-write buffering has a bounded window — an extended network
  partition between a cluster and the central Mimir instance still
  loses data beyond the buffer's capacity, not just delays it
- Centralization is itself a single point of failure for
  *observability* (not for the workloads themselves) — a Mimir/Loki
  outage means reduced multi-cluster visibility, mitigated by each
  cluster's local Prometheus/Alloy continuing to hold a short local
  buffer independent of central availability
