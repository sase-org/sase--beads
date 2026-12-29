# Bead: sase-26h.1.5 — Record a run, then launch its agents

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.5` · **Size:** medium
**Created:** 2026-12-27 23:42:10 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

record: make the scheduler record a run before it launches agents, tie every agent to that run, survive crashes without a second copy, and honor cancels while agents wait in the queue.

## Notes

[2026-12-28T20:08:39Z · sase-26h.1.5] Integration for brakes and start: src/sase/axe/standing_store.py holds the leased store. leased_standing_store(project, holder=) yields a refreshed StandingStore that writes as host, commits and publishes. record_run is repeatable by external_ref job-run:<routine>/<job>/<run id>. settle_unstarted settles only a run that started nobody, always as interrupted. recent_runs plus decide_start is the only path to the core start decision, and the TUI detail uses it too. Runs of finished launches stay open until brakes settles them; find a run by the external_ref of its job run. src/sase/axe/standing_launch.py keeps standing_launch.json beside the job run history until it is known whether an agent started. One host lock per project and key covers a start. ChopConfig.runs (StandingRunsConfig) replaced runs_per_day. runs.observe launches exactly as before and writes no records yet. runs.review each launches nothing until the bob-review hook exists.

[2026-12-28T20:08:54Z · sase-26h.1.5] Verified: sase-core check 7ee135ae11386e516e3c3e5b149d06a2 passed with the new rule that a person canceling a standing task cancels its open and requested runs in the same mutation. 38 new sase tests cover a crash before recording, before the hold and before launching, a crash halfway through a two-agent launch, a cancel while queued and while running, two ticks at once, a clan, typed admission, and a job without standing. Four of them use a real git remote, including a renumbered run and a rejected push. Symvision failed at first only because this workspace had no sase-bob checkout; it passes after sase repo open sase-bob. No epic symbols. The final full check runs as the host completion check of this turn.

[2026-12-28T20:09:42Z · sase-26h.1.5] Correction: the new tests are 36 in sase and one in sase-core, not 38.

[2026-12-28T21:33:39Z · sase-26h.1.5--1] Repair after the first full check: the findings docs moved from scheduler-jobs.md (39 words over its cap) to standing-tasks.md, and the job editor in the TUI now lists standing and runs next to once_per. A scoped test run before the editor fix had one failure in 72,694 tests, the editor field order; that test, the related editor tests and mypy pass after it, and the 12 editor screenshots are unchanged.

[2026-12-28T23:25:52Z · sase-26h.1.5--2] Second repair: the full check stopped in symvision only because this checkout still had whitelist rows of closed bead sase-252.1.8.1.5 that upstream had removed. No phase code changed; sase moved to upstream 3ac0a510de and sase-core to fdbdf13c, both by fast-forward. On these bases mypy, ruff and symvision pass, as do 2059 scheduler tests, 1030 TUI and agents_sync tests, and the full sase-core check 8c4eac915903f66d9b131d78c43ca862.

[2026-12-29T01:35:21Z · sase-26h.1.5--3] Third repair: the full check stopped in symvision again only because of a stale checkout, this time a whitelist row of sase-252.1.8.1.6 that upstream removed while the check waited 39 minutes for a slot. No phase code changed; sase moved to upstream 14c543784c and sase-core to f8ea145f (the revision sase pins), both by fast-forward. On these bases symvision, mypy, ruff and the feature flag lint pass, as do 3568 scheduler, TUI, agents_sync and bead tests, 763 LSP and reboot tests, and the full sase-core check 620f70602f766aaff40afd9b8cca4627.

[2026-12-29T03:34:04Z · sase-26h.1.5--4] Fourth repair: the full check ran the whole suite (73004 passed, 1 failed). The failure was this phase's own: chop_runner_script and chop_runner_script_result imported standing_launch and standing_store at module level, which put 18 modules on the TUI startup path and exceeded its import budget by 5944 bytes. Those imports now happen where a job run uses them, and both modules are on the guard's deferred list; the cap is unchanged. Startup loads the same modules as upstream again (+1862 bytes). sase moved to upstream f442d7d8fd by fast-forward. The budget test, 2291 scheduler tests, mypy, ruff and symvision pass. In the job, reboot and TUI group 1931 passed and two reboot end-to-end tests failed once under parallel load, then passed 3 of 3 alone; one is the Git config lock race sase-270. Later phases: keep imports of the standing modules inside functions in anything the runner loads.

## Dependencies

- **Depends on:** [sase-26h.1.3](sase-26h.1.3.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.4](sase-26h.1.4.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.6](sase-26h.1.6.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.5.md) | [sase-26h.1.5](sase-26h.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e83db1f`](https://github.com/sase-org/sase-core/commit/e83db1f5a12f062c96940c61e861e89cce5b8895) | feat(bead): cancel a standing task's runs when a person cancels the task | [sase-26h.1.5](sase-26h.1.5.md) | 2026-12-29 00:12:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.4][1] | Check sibling landing state for phase 4 | 1 |
| read-by | [agent:sase-26h.1.8][2] | Sibling landing state for the TUI phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md

<!-- sase:referenced-by:end -->
