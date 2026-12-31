# Bead: sase-26h.1 — Standing tasks for every scheduled agent

[Bead Pages](../README.md) / [sase-26h](README.md) / sase-26h.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.land`
**Created:** 2026-12-27 23:42:06 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/standing_tasks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md

<!-- sase:links:end -->

## Description

A scheduled job starts agents only through an open standing task: a bead whose title should stay true. Every run is recorded, checked again afterwards, and stopped after repeated misses. File splits, docs refreshes and bob-cli release repairs run this way.

## Notes

[2026-12-28T20:33:56Z · sase-26s.final] DISCOVERED ISSUE: sase-core 0e5a6694 (sase-26h.1.2, 2026-12-28) moved the bead read model to schema v4 but a v3 cache can never upgrade, so every bead read replays the full event history. Cause: in crates/sase_core/src/bead/read_model/store.rs, ensure_schema -> heal_schema_in_place runs CACHE_SCHEMA_DDL before version_mismatch_reason is checked. CREATE TABLE IF NOT EXISTS leaves the v3 issues table alone, then CREATE INDEX issues_runs ON issues(works_on) fails with 'no such column: works_on', so the drop-and-rebuild step is never reached. Seen on athena and the Mac: bead_read_model_status keeps saying 'schema version 3 != 4: the next read rebuilds' after repeated reads, with cache files last written about 09:16 EST on Dec 28. apollo cache files have the same timestamp but were not read. Reproduced on a throwaway copy of the sase bead store on athena. CPU per call, stuck vs rebuilt: bead_closed_ids 0.67 s vs 0.018 s, bead_stranded_snapshot 0.72 s vs 0.008 s, bead_zombie_plan_tree_snapshot 0.76 s vs 0.27 s. Suggested fix: check schema_version before applying the DDL and use recreate_cache_tables_in_place on a mismatch, with a test that starts from a real v3 file (tests_version.rs covers only crate_version). The sase-26s plan may pick this up, so check there before starting. Found by sase-26s.final.

[2026-12-28T23:57:26Z · sase-26s.1.1] The stuck version 3 bead cache reported in note #1 is fixed by sase-26s.1.1: sase-core checks the stored schema version before applying the DDL and recreates the tables in place, with tests that start from the real version 3 tables. The fix lands with that phase, together with the sase-core-revision.txt pin.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.land/README.md) | [sase-26h.1](sase-26h.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-264.1.land][1] | Check whether a weekly release standing task is already planned | 1 |
| read-by | [agent:sase-26h.1.10][2] | Check parent epic status and sibling phases | 1 |
| read-by | [agent:sase-26h.1.12][3] | Need epic notes and sibling status | 1 |
| read-by | [agent:sase-26h.1.4][4] | See epic phase states and landing evidence | 1 |
| read-by | [agent:sase-26s.1.1][5] | Check whether cache schema fix is already covered | 1 |
| read-by | [agent:sase-26s.1.land][6] | Landing sase-26s.1: is the red TUI import budget or the test_configured failure already recorded here | 1 |
| read-by | [agent:sase-26s.final][7] | Is the epic that introduced read-model schema v4 still in progress? | 2 |
| read-by | [agent:sase-27r--code][8] | Attribute preexisting TUI footprint to the applicable ongoing work and check for existing repair evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-264.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.10.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.12.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.1/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.final/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27r.md

<!-- sase:referenced-by:end -->
