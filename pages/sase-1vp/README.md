# Bead: sase-1vp — Stop artifact-link admission from reloading the full event snapshot on every publish

[Bead Pages](../README.md) / sase-1vp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hb--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md) · **Size:** large
**Created:** 2026-11-27 13:12:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1rt][1] | preview_aggregate snapshot reuse landed; publish admission still rebuilds the snapshot |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1rt/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Stop artifact-link admission from reloading the full event snapshot on every
publish.

The 2026-11-27 10:33 apollo digest (plan
`plan:202611/artifact_link_job_budgets.md`) timed bob-cli's publication-pass
link drain at `publish=100.48s admission=39.29s beads=31.12s
aggregate=27.96s`. Admission loads the full event snapshot (about 11.4k event
files for bob-cli) whenever a deadline-bearing publish still has budget, so
one drain can spend ~40s before any new events are admitted. Closed bug
sase-1rt made `preview_aggregate` reuse one snapshot; publish admission still
rebuilds it.

\## Why this is out of scope

`plan:202611/artifact_link_job_budgets.md` only adds a 60s publish headroom
gate and a bounded `artifact-link-events.lock` wait so admission cannot start
with too little budget. Caching or incrementally updating the snapshot is the
base-cost work that plan left as follow-up.

---

\## Feature proposal

Stop artifact-link admission from reloading the full event snapshot on every publish (~40s / ~11.4k event files for bob-cli).


plan:202611/artifact_link_job_budgets.md only adds 60s publish headroom and a bounded event-lock wait; snapshot reuse is the base cost that plan left as follow-up.

## References

- [plan:202611/artifact\_link\_job\_budgets.md](https://github.com/sase-org/sase--plans/blob/main/202611/artifact_link_job_budgets.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1vp: Stop artifact-link admission from reloading the full event snapshot on every publish [ready]"]
```
