# Project working agreement

## Execution agreement

- Read the relevant README/runbook and scoped instructions; inspect Git status,
  branch/base and the implementation before editing. Preserve unrelated work.
- An authorized task includes routine implementation decisions, scoped edits,
  self-review, repair and proportionate verification. Proceed independently with
  the smallest coherent solution; record material assumptions.
- Verified code/runtime evidence establishes behavior, not permission to bypass
  policy. Investigate material contradictions; label historical guidance clearly.
- Existing authorization remains valid within its scope. Escalate only for missing
  authority, material policy conflicts, irreversible impact, or a blocker remaining
  after bounded safe alternatives. Finish independent work first; ask once for the
  smallest concrete decision, naming the governing rule. Silence is not approval.
- Review the complete task diff, repair task-caused failures and rerun affected
  checks. Do not weaken checks or silently expand scope. Keep secrets and personal
  content out of Git, routine logs and synthetic fixtures.
- Update handoffs only on material state changes. Finish with a concise receipt:
  outcome, checks actually run/results, unresolved exceptions and accurate local,
  commit, integration, publication and deployment state. Do not stop at an offer
  to continue authorized work.

## Project boundaries and verification

Read README.md, docs/concepts.md and docs/runtime-contract.md, then the affected
service runbook. Applications own their image/schema; this repo owns host operation,
mounts, exposure and recovery. Default to loopback and isolated candidate storage.
Scope lifecycle commands to the named service and exact Compose overlays; never
use global Docker cleanup or unfiltered secret-bearing inspection.
Routine source work and isolated preparation proceed within authorization. Present
exact production/access/migration/destructive impact only when additional authority
is needed. Preserve recovery artifacts under their retention policy.
README.md and .github/workflows/validate.yml define checks: synthetic Python tests
with GTD_UPGRADE_LIVE_TEST=0, Node relay tests and strict MkDocs build. Use an
existing environment; report unavailable dependencies. Manual publication changes
a running service and needs scope that includes publication; source verification
alone does not establish runtime freshness.
