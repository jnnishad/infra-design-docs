# infra-design-docs

Written system design docs — the artifact every other repo in
[this profile](https://github.com/jnnishad) is the *implementation*
of. Infrastructure code shows you can build a thing; a design doc
shows you can think through the tradeoffs, alternatives, and failure
modes *before* building it, and communicate that reasoning to
reviewers who weren't in your head while you were deciding.

## Why this exists

None of the infra/tooling repos in this profile demonstrate written
design reasoning on their own — a Terraform module shows the answer,
not the alternatives that were rejected and why. This repo is that
missing half, in the format most infra orgs actually use for
significant technical decisions: context, goals/non-goals, proposed
design, alternatives considered, rollout plan, risks.

## Docs

| Doc | What it covers |
|---|---|
| [`01-multi-region-gke-rollout-strategy.md`](docs/01-multi-region-gke-rollout-strategy.md) | Region-sequential progressive rollout + automatic halt-on-regression for a multi-region GKE topology |
| [`02-openstack-to-aws-zero-downtime-migration.md`](docs/02-openstack-to-aws-zero-downtime-migration.md) | Zero-downtime, fully-revertible migration of a workload from on-prem OpenStack to AWS, service by service |
| [`03-multi-cluster-observability-platform.md`](docs/03-multi-cluster-observability-platform.md) | The actual design behind [`k8s-observability-stack`](https://github.com/jnnishad/k8s-observability-stack) — centralized metrics/logs across on-prem OpenStack, Azure, and Hetzner clusters |

Docs 1 and 2 are proposals (forward-looking design exercises); doc 3
is written retrospectively against a system that was actually built,
to show what a design doc looks like when it's describing a real
implemented decision rather than a hypothetical one.

## Format

Every doc follows the same shape on purpose — consistency matters more
than any individual section's format:

- **Context** — why this doc exists, what's broken or missing today
- **Goals / Non-goals** — explicit scope boundaries, since half of
  what makes a design review fast is agreeing on what's *not* being
  decided in this doc
- **Proposed design**
- **Alternatives considered** — and specifically why they were
  rejected, not just that they were considered
- **Rollout plan** — how the change itself gets deployed safely
- **Risks / open questions** — the parts I'd want a reviewer to push
  back on

<!-- test commit 2026-06-08T19:13:05 -->

<!-- test commit 2026-03-29T23:52:24 -->

<!-- test commit 2026-03-18T18:20:02 -->

<!-- test commit 2026-06-10T13:16:25 -->

<!-- JN -->

<!-- JN -->

<!-- JN -->

<!-- JN -->

<!-- JN -->

<!-- JN -->
