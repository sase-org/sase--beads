# Bead: sase-1tw — Skill-use detail lane still caches whole-project SkillUseEvent snapshots (11.4k live objects)

[Bead Pages](../README.md) / sase-1tw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t3.land/README.md) · **Size:** medium
**Created:** 2026-11-18 22:26:43 EST · **Closed:** 2026-11-20 07:48:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nc][1] | Whole-file SkillUseEvent snapshots add to the chronic gen-2 heap sase-1nc tracks |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nc/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/ace/tui/skill_uses.py:_skill_uses_snapshot_cache`

`src/sase/ace/tui/skill_uses.py` still keeps a module-level `_skill_uses_snapshot_cache` (`BoundedLRUCache[str, _SkillUsesSnapshotCacheEntry]`). Each entry holds every `SkillUseEvent` in a project's skill-use log (`_load_skill_use_events_snapshot` -> `read_skill_use_events(project=...)`) so that the per-agent lane can filter in Python. sase-1t3.11.1 replaced this exact pattern for `memory_reads.jsonl` and `artifact_reads.jsonl` with streamed, targeted per-agent/context queries in sase-core (see `src/sase/ace/tui/memory_reads.py` and `src/sase/ace/tui/artifact_reads.py`, with caches capped at 128 x 50 rows). The skill-use lane was not in that phase's named scope.

Evidence: the post-storm GC census in sase-1t3.9 (note #5, 2 h sample, instance 39893a35, `~/.sase/perf/sase-1t3.9/gc_census_20261117T145641Z`) found 11,402 live `sase.skills.use_log.SkillUseEvent` objects (0.55 MB). That matched `_skill_uses_snapshot_cache` at 11,397 events, so the cache was effectively the only owner.

Fix: give skill uses the same targeted per-agent and context query shape as memory reads. Use a sase-core streamed filter plus binding and pin move if this is shared behavior, otherwise a streamed Python reader. Keep stat-before-query with the 0.5 s throttle, and delete the full-log snapshot cache. Add a retention test showing that unrelated events are not materialized.


Long-lived TUI sessions retain every skill-use event of each cached project (about 11k objects on athena and growing with the log), which feeds the chronic gen-2 heap that sase-1nc tracks. Each refresh after a log change reparses the whole file.

## Notes

[2026-11-20T12:48:12Z · sase-1tz.2.1.land] Resolved by heap_retainers phase sase-1tz.2.1.10 (commit 225bfb7ff2): the whole-project _skill_uses_snapshot_cache is deleted; per-agent/per-context loaders use targeted newest-first query_skill_use_events scans keeping <=50 events per agent. Measured on athena's live 11,365-line log: retained SkillUseEvent 11,360 -> 0 (sparse) / <=50 per agent, cold miss 0.268s -> 0.075s. Regression test tests/ace/tui/test_skill_uses_loader.py::test_unrelated_events_are_never_materialized (27/27 loader+use-log tests green on master fb85972f27 during the sase-1tz.2.1 landing). SkillUseEvent is on CENSUS_WATCHLIST for the next SASE_TUI_GC_CENSUS soak.

## Lineage

```mermaid
flowchart TD
    n0["sase-1tw: Skill-use detail lane still caches whole-project SkillUseEvent snapshots (11.4k live objects) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1t3.land][1] | Check whether related link to sase-1nc was recorded | 1 |
| read-by | [agent:sase-1tz.2.1.10][2] | heap_retainers candidate check | 2 |
| read-by | [agent:sase-1tz.2.1.land][3] | Land sase-1tz.2.1: check coordination bead status | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t3.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.2.1.10/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->
