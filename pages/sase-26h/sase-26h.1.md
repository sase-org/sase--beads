# Bead: sase-26h.1 — Standing tasks for every scheduled agent

[Bead Pages](../README.md) / [sase-26h](README.md) / sase-26h.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.land`
**Created:** 2026-12-27 23:42:06 EST · **Closed:** 2026-12-31 13:54:21 EST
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

[2026-12-31T16:33:25Z · sase-26h.1.land] LANDING REVIEW (lander, 2026-12-31). Two gaps are left; the tale "Finish and land standing tasks" closes them and then this epic.

VERIFIED. All 13 phases and their notes, the source, and the commits in sase, sase-core (63047779, 0e5a6694, e83db1f5, 9ce12928, all inside the pinned revision), sase-bob f455b47, bugyi-chops b07fb99 and d74a84d, chezmoi cd242540, 3ce6fd9c, 4bd3a55e and 74e9f8dd, and bob-cli fafcad70b (glossary). DECISIONS honored: per_day 12, both jobs land without review, release_watch has review: each, both glossary entries and the +1 rule are in. No NO COMMIT notes. No epic symbols. 138 standing-task and import-budget tests pass on 308499974a. Live on athena: 7 standing tasks; sase-29s shows verdict, before value and commit; the 3 jobs with proposed launches all name a standing task. The refusal (308499974a) is not installed there yet; it starts with the next sase update.

INTEGRATION. Reviewed the commits since d8dad2f996. Swarm ownership, bead followers, roles and capacity weights need no change: runs record no swarm owner and follow nothing, and sase bead work refuses or reroutes both bead types before it plans a swarm.

REMAINING, in the tale:
1. Import deadlock (sase-26h.1.11 note 1). Five routine crashes on athena: refresh_docs Dec 30 09:50 and 09:51, run_every Dec 31 07:38, 07:39 and 07:40. Reproduced in 9 of 12 fresh processes.
2. sase standing calls a run "running" while all its agents still wait in the queue, and hides why a check could not tell.

FOLLOW-UPS, by proposing phase:
- .1 note 3, stale Symvision rows: declined, 32c964c542 had fixed it.
- .2 note 2 and .4 note 1, disk inventory tests: +1 on sase-22r.
- .5 note 8, conflicts in generated config pages: new sase-2a4, which also covers the README counts of .9 note 7.
- .6 note 2, checkout behind the landed commits: new sase-2a2. The approved plan chose to wait, so this is an improvement and not a defect.
- .6 note 3, show the new value of a fixed item: declined. The return has the old value and the commit; the new value needs a wire change in three repos.
- .6 note 8, temp-leak guard: +1 on sase-28p.
- .7 note 6, completion hint for adopt-project: declined, fixed by 8f3c9dd594.
- .7 note 7, queue time in the monitor budget: new sase-2a3.
- .8 note 2, stale golden: declined, refreshed in that phase.
- .9 note 4, sase-bob without sase-research-artifacts: +1 on sase-20u.
- .9 note 7, resuming a conflicted stitch: +1 on sase-271.
- .11 note 2, stale symvision clones: +1 on sase-20b.
- .11 note 3, a waiter behind a failed agent: declined. The wait_checks notice named the waiter and the way out 16 seconds after the failure, and bob-cli-1bb is settled.
- .13 note 1, unresolved-secret test: +1 on sase-1up, with the cause.
- .13 note 3, GIT_EDITOR=false: +1 on sase-200.
- .13 note 4, sase-core pin: noted on dev-4s.1, which owns the change. CI passes on the current pin.
Found while landing: Master Gate shards pass the 20-minute limit, new sase-2a5. A flaky follower test failed the gate of 308499974a, noted on dev-4s.1.

[2026-12-31T18:54:21Z · sase-26h.1.land--code] Closed both gaps from the lander's note (note #3), which covers the 13 phases, the integration review and the follow-ups. Verified here:
1. Import deadlock: a routine loads the standing modules on its main thread before the job threads start. Two racing imports failed in 12 of 12 fresh processes without the preload and in 0 of 12 with it. A test fails when a standing module gains a lazy import that the preload lacks.
2. `sase standing`, the TUI details and the preview say `waiting`, how long and for what, while no agent of a run has started. A failed check shows its report's headline. Run from this checkout against the live state on athena, sase-29x and bob-cli-1bk read `waiting`, and `sase agent list` shows their agents queued or waiting.
`sase tool run check` passed (run a18fd6a8bb23c4d3d9972a99bc910a0e, full suite by escalation). The two standing-task screenshots are unchanged. No epic symbols are left. Both fixes go live with the next `sase update`.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.land.md) | [sase-26h.1](sase-26h.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`234b2ad`](https://github.com/sase-org/sase/commit/234b2ad03eeffd4200f269749a85e0e85b6f89b7) | fix(axe): load the standing modules before job threads start | [sase-26h.1](sase-26h.1.md) | 2026-12-31 13:57:48 EST |
| sase--plans | [`sase--plans@bb2bea1`](https://github.com/sase-org/sase--plans/commit/bb2bea1c6b3d8be7aa321d69122da12162fac516) | docs(plans): mark the standing tasks epic as done | [sase-26h.1](sase-26h.1.md) | 2026-12-31 13:59:22 EST |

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
