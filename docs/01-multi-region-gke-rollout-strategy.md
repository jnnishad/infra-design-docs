# Design Doc: Multi-Region GKE Progressive Rollout Strategy

**Status:** Proposed
**Author:** Jaihind Nishad
**Reviewers:** (platform-eng, SRE)

## Context

A service currently runs as a single-region GKE deployment. Two
problems are forcing a redesign: a regional GCP outage takes the
service down entirely (no failover), and every deploy ships to 100% of
traffic in one region simultaneously — a bad rollout is a full outage,
not a partial one.

This doc proposes a multi-region GKE topology with a progressive,
region-by-region rollout strategy, generalizing the same "don't bet
the whole fleet on one change" principle already applied at the
container level in
[`gitops-cicd-pipelines`](https://github.com/jnnishad/gitops-cicd-pipelines)'s
canary/blue-green deploy manifests, up to the level of entire regions.

## Goals

- Survive a full regional outage with automatic failover and no manual
  intervention for read-heavy traffic
- No single deploy can regress more than one region's traffic at a time
- Rollout of a new version across all regions completes within 90
  minutes when healthy, with automatic halt-and-alert on regression
- Keep the operational model close to the existing single-cluster GKE
  setup — this should not require the team to adopt an entirely new
  deployment paradigm to get regional resilience

## Non-goals

- Active-active multi-region **writes** with strong consistency —
  this doc covers active-active for reads and active-passive-with-fast-failover
  for writes, not a distributed-consensus datastore redesign
- Multi-cloud (this is GKE-specific; a multi-cloud version would need
  a separate doc, closer to the pattern in
  [`terraform-multicloud-infra`](https://github.com/jnnishad/terraform-multicloud-infra))

## Proposed design

### Topology

Three GKE regional clusters (e.g. `us-central1`, `us-east1`,
`europe-west1`), each running the full service stack, fronted by a
single global external HTTPS load balancer with regional backends.
Cloud DNS + the LB's health-checked backend routing handles regional
failover: if a region's backend fails health checks, the LB stops
routing to it within its configured check interval, with no DNS TTL
wait involved (unlike a DNS-based failover approach).

### Rollout sequence

A new version deploys one region at a time, gated by automated health
checks between stages rather than a fixed timer:

1. **Canary region** (smallest-traffic region) receives the new
   version at 100% of its own regional traffic.
2. A **rollout gate** watches the canary region's SLO burn rate (via
   the same multi-window burn-rate method as
   [`sre-slo-toolkit`](https://github.com/jnnishad/sre-slo-toolkit))
   for a fixed bake period (default: 20 minutes).
3. If burn rate stays under the ticket-level threshold, the pipeline
   proceeds to the next region. If it breaches the page-level
   threshold at any point, the rollout **halts automatically** and
   pages on-call — it does not silently continue rolling out to
   remaining regions.
4. Repeat per region until all regions are on the new version.

This means a bad deploy is contained to one region's worth of traffic
for the bake period, not 100% of global traffic — the core goal.

### Data layer

Reads: each region reads from a local read replica. Writes: single
primary region (promotable), with cross-region replication lag
monitored and surfaced as its own SLI — a failover runbook promotes a
replica if the primary region is unreachable, accepting a bounded
window of potential data loss (replication lag at time of failure),
which is called out explicitly rather than implied away.

### Rollback

Because rollout is already staged per-region, rollback is the same
mechanism run in reverse: the pipeline can re-target any region
independently back to the last-known-good version without needing to
touch regions that haven't been rolled forward yet.

## Alternatives considered

**DNS-based regional failover (Route53/Cloud DNS weighted routing with
health checks).** Rejected as primary mechanism because DNS TTL and
client-side caching mean failover isn't as fast or as reliably
observed by all clients as LB-level backend health routing; kept as a
secondary/defense-in-depth layer, not the primary failover path.

**Single rollout across all regions simultaneously with a global
canary percentage (e.g. 5% of traffic in every region at once).**
Simpler to implement, but a systemic bug that only manifests under a
specific regional condition (e.g. a config referencing a
region-specific resource) could pass a global 5% canary and still
break 100% of one region on full rollout. Region-sequential rollout
catches region-specific failures the global-percentage approach can
miss.

## Rollout plan (of this change itself)

1. Stand up the second and third regional clusters with the existing
   Terraform module set, initially receiving zero production traffic
2. Validate cross-region data replication and failover in a game-day
   exercise before any real traffic shifts
3. Move read traffic to multi-region first (lower risk — reads don't
   need write-path failover logic)
4. Enable the staged rollout pipeline for deploys, starting in a
   lower-traffic environment before production

## Open questions

- Bake-period duration (20 minutes) is a starting guess — should be
  tuned against how long it actually takes the multi-window burn-rate
  alert to have statistical confidence at this service's traffic
  volume per region
- Does the smallest-traffic region have enough volume for the canary
  bake period to be statistically meaningful, or does canarying need a
  minimum-traffic floor independent of "smallest region"?
