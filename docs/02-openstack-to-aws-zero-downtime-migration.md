# Design Doc: Zero-Downtime Kubernetes Workload Migration, On-Prem OpenStack → AWS

**Status:** Proposed
**Author:** Jaihind Nishad
**Reviewers:** (platform-eng, network, on-call leads)

## Context

Workloads currently run on a Kubernetes cluster on top of on-prem
OpenStack. The org is moving this workload to AWS (EKS) for capacity
and operational reasons. This doc generalizes migration patterns used
running Kubernetes across on-prem OpenStack, AWS, and Azure/Hetzner
hybrid environments (the same footprint covered by
[`terraform-multicloud-infra`](https://github.com/jnnishad/terraform-multicloud-infra)
and [`pulumi-hybrid-cluster-csharp`](https://github.com/jnnishad/pulumi-hybrid-cluster-csharp))
into a single, sequenced migration plan for one specific workload, with an
explicit answer to "what happens to in-flight requests and stateful data
during cutover."

## Goals

- Zero customer-visible downtime during cutover
- Ability to abort and fully revert to OpenStack at any point before
  the final DNS cutover, with no data loss
- Migrate incrementally (service by service), not as a single big-bang
  cutover of the entire platform
- Validate AWS-side behavior under real production traffic *before*
  committing to it as the source of truth

## Non-goals

- Re-architecting services during the migration — this is a platform
  migration, not a rewrite. Application code changes are out of scope
  except where strictly required for portability (e.g. removing
  hardcoded OpenStack Cinder volume assumptions)
- Migrating CI/CD tooling itself (assumed to already be
  platform-agnostic via the GitHub Actions/Jenkins patterns in
  [`gitops-cicd-pipelines`](https://github.com/jnnishad/gitops-cicd-pipelines))

## Proposed design

### Phase 0 — parallel infrastructure, zero traffic

Stand up the EKS cluster and supporting AWS infrastructure
(VPC/networking, RDS or equivalent for stateful services, IAM)
alongside the existing OpenStack cluster, using the same Terraform
module structure already in place for the multicloud footprint. No
production traffic is routed here yet.

### Phase 1 — data replication

For stateful services, establish continuous replication from the
OpenStack-hosted datastore to its AWS equivalent (e.g. logical
replication for Postgres, or an application-level dual-write if the
datastore doesn't support native cross-environment replication).
Replication lag becomes a monitored SLI before cutover is allowed to
proceed for that service — this is a hard gate, not a best-effort
step.

### Phase 2 — dark traffic validation

Mirror a copy of production read traffic to the AWS deployment (via a
service mesh traffic-mirroring feature, or a lightweight sidecar that
duplicates requests) without serving responses from AWS to real users.
Compare AWS-side response correctness and latency against the
OpenStack baseline. This surfaces environment-specific bugs (DNS
resolution differences, IAM/permission gaps, resource limit
mismatches) before they can affect a real user.

### Phase 3 — progressive traffic cutover, per service

Once dark-traffic validation is clean for a service:

1. Shift a small percentage (5%) of real traffic to AWS via
   weighted routing at the ingress/load-balancer layer
2. Monitor the same multi-window burn-rate SLO alerting used
   elsewhere (see [`sre-slo-toolkit`](https://github.com/jnnishad/sre-slo-toolkit))
   comparing AWS-served traffic's error rate specifically, not just
   the aggregate
3. Ramp in stages (5% → 25% → 50% → 100%) with a bake period at each
   stage, following the same halt-on-regression logic as the
   multi-region rollout gate
4. At 100%, OpenStack keeps serving as a hot standby (still receiving
   replicated data) for an observation window before decommission

### Rollback

Because traffic shifting is weighted and gradual, rollback at any
stage before 100% is just re-weighting traffic back to OpenStack — no
data migration needed since OpenStack was never stopped. After 100%
cutover, rollback requires replicating any AWS-side writes back to
OpenStack during the observation window before OpenStack can safely be
decommissioned; this window's length is a direct lever on how costly a
late-discovered issue is to recover from, and is set deliberately
conservative (2 weeks) for the first service migrated, with room to
shorten it for later services once the process is proven.

## Alternatives considered

**Big-bang cutover (migrate all data over a maintenance window, switch
DNS, done).** Simpler to plan, but makes "zero customer-visible
downtime" impossible to guarantee and makes a bad migration
all-or-nothing to revert. Rejected given the explicit zero-downtime
goal.

**Migrate by full environment (dev → staging → prod) instead of by
service within prod.** Doesn't actually validate production traffic
patterns and load characteristics, which are exactly the things most
likely to surface environment-specific issues (network behavior under
real load, actual query patterns against the datastore). Service-by-service-in-prod
with dark traffic and gradual weighting was chosen specifically to
validate against real conditions without risking real users until
confidence is established.

## Risks

- **Replication lag under peak load** could exceed the SLI budget
  right when it matters most (before a cutover during a traffic
  spike) — mitigated by gating cutover progression on replication lag
  as a hard signal, not a one-time check
- **Cost of running parallel infrastructure** during the migration
  window — bounded by migrating service-by-service rather than
  standing up the full parallel footprint for every service at once
- **Network path differences** (OpenStack on-prem network vs. AWS VPC)
  could affect latency-sensitive services differently than
  dark-traffic validation predicts if the mirrored traffic doesn't
  represent true production concurrency — flagged as a known
  limitation of Phase 2, not fully solved by this design
