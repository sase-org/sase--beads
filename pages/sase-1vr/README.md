# Bead: sase-1vr — Cut artifact-link sweep cost for tiny document batches

[Bead Pages](../README.md) / sase-1vr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hb--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md) · **Size:** large
**Created:** 2026-11-27 13:12:45 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1vo][1] | sweep and outbox read compete for the same backfill tick budget |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vo/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Cut the artifact-link derivation sweep's cost on tiny document batches.

The 2026-11-27 10:33 apollo digest (plan
`plan:202611/artifact_link_job_budgets.md`) timed bob-cli sweeps at 90–195s
while scanning only 1–7 documents, against a 45s sweep budget. That leftover
time then starved reconcile. The job-budgets plan added a `sweep phases:
documents=… inputs=… derive=… persist=…` log line so the next pass can see
which phase dominates; it did not change the sweep implementation.

\## Why this is out of scope

`plan:202611/artifact_link_job_budgets.md` only records per-phase timings and
skips the sweep on a reconcile-priority tick. Speeding up
`sweepable_artifact_link_documents`, derivation inputs, derive, or persist
for a handful of documents is the base-cost work that plan left as follow-up.

---

\## Feature proposal

Cut the artifact-link derivation sweep's cost on tiny batches (bob-cli: 90–195s while scanning 1–7 documents).


plan:202611/artifact_link_job_budgets.md only added sweep-phase timings and skip-sweep on priority ticks; speeding up the sweep itself is the base cost that plan left as follow-up.

## References

- [plan:202611/artifact\_link\_job\_budgets.md](https://github.com/sase-org/sase--plans/blob/main/202611/artifact_link_job_budgets.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1vr: Cut artifact-link sweep cost for tiny document batches [ready]"]
```
