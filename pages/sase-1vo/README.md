# Bead: sase-1vo — Shrink bob-cli artifact-link-outbox.jsonl so drain does not reread 8k retained rows

[Bead Pages](../README.md) / sase-1vo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hb--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md) · **Size:** large
**Created:** 2026-11-27 13:12:25 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1it][1] | closed derived-edge drain; remaining cost is per-agent observation rows |
| related | [bead:sase-1vr][2] | sweep and outbox read compete for the same backfill tick budget |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1it/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vr/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Compact or incrementally read `gh_bobs-org__bob-cli`'s
`artifact-link-outbox.jsonl` so each drain does not re-parse thousands of
retained per-agent observation rows.

The 2026-11-27 10:33 apollo digest (plan
`plan:202611/artifact_link_job_budgets.md`) measured this file at 8,341
retained rows from 1,543 agents (5.4 MB). Every `drain_artifact_link_outbox`
pass spends about 9s just reading it, before eligibility, catalog, or publish
work. Closed bug sase-1it drained the trusted derived-edge backlog; the
remaining lines are per-agent observation entries, a different cost.

\## Why this is out of scope

`plan:202611/artifact_link_job_budgets.md` only bounds the
`artifact_link_backfill` and `agent_publication` chops so an overloaded tick
defers instead of taking SIGKILL. Shrinking or incrementally reading the
outbox is the base-cost work that plan explicitly left as follow-up.

---

\## Feature proposal

Compact or incrementally read bob-cli's artifact-link-outbox.jsonl so each drain does not re-parse ~8k retained per-agent observation rows (~9s / 5.4 MB).


plan:202611/artifact_link_job_budgets.md only bounds the chops so overloaded ticks defer instead of SIGKILL; shrinking the outbox is the base cost that plan left as follow-up.

## References

- [plan:202611/artifact\_link\_job\_budgets.md](https://github.com/sase-org/sase--plans/blob/main/202611/artifact_link_job_budgets.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1vo: Shrink bob-cli artifact-link-outbox.jsonl so drain does not reread 8k retained rows [ready]"]
```
