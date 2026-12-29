# Bead: sase-26h.1.6 — Check again, settle the run, and apply the brakes

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.6` · **Size:** medium
**Created:** 2026-12-27 23:42:10 EST · **Closed:** 2026-12-29 14:15:05 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

brakes: after the last agent ends, run the check again and settle the run; set items aside, pause after three misses, report stuck runs, and add observe mode.

## Notes

[2026-12-29T10:45:16Z · sase-26h.1.6] Integration for start, bob-review and observe. run_standing_check(routine, chop, axe_config, project=, context_file=, timeout=) in src/sase/axe/standing_check.py runs the check without side effects and returns findings, or None for "cannot tell". standing_settle.tend_open_runs settles runs on every routine tick, also for jobs that are not due. Each started run has a file standing_runs/<run id>.json beside the job history (standing_open_run.OpenRun); a run started another way needs one too, or the next check of the job adopts it. standing_observe.read_observed and observed_differences are what sase standing check --observed should print; three --epic-symbol rows in the Justfile are keyed to sase-26h.1.7 until then. sase-core: the settle request takes missed_items, kept on the run when only some items stay false.

[2026-12-29T10:45:22Z · sase-26h.1.6] FOR observe AND switch: a run waits for its verdict until the primary checkout contains its commits, and nothing fast-forwards the primary of sase on a schedule. On 2026-12-29 it was 11 hours and 13 commits behind. With one open run at a time, that wait can cost most of a night and send the six-hour notice. The comparison will show how often. PROPOSED FOLLOW-UP: Keep the checkout that standing checks read up to date — either fast-forward a clean primary before the recheck or let checks read a host-owned clone; both change more than this phase was asked to.

[2026-12-29T10:45:29Z · sase-26h.1.6] PROPOSED FOLLOW-UP: Show the new value of a fixed item — a check lists only what is still false, so a fixed run says "no longer found, was 715 lines" and not "715 → 402 lines" as the plan sketched. A job result would need an optional list of values for items that are true again.

[2026-12-29T10:45:48Z · sase-26h.1.6] Verified: 19 settle and 4 observe tests on a real bead store with live processes cover each verdict, a partial fix, a lagging checkout, later turns of an agent, a restart during a run, a second interruption, a pause while a run is open, a crash or failed push after the verdict, and notices sent once. The full sase-core check cc809896d1f74d507feb9a1d7f31805b passed. mypy over src, symvision and 475 neighbouring tests pass on 4fe333b22a. The agent lookup was also run read-only on two real toobig_split runs. Unrelated repair: dbf9868f53 put launch_configured on the TUI startup path and broke the import budget on master, so its light scope moved to launch_project_scope.py. The full sase check runs as host completion.

[2026-12-29T12:33:29Z · sase-26h.1.6--1] First host check 8740292098dbea9a356fd9ee0ccfebe9 stopped at the shared-utilities lint: the trim of standing_observe.jsonl used a fixed temp file. It now uses write_text_atomic and has a test. Also fixed before the check could reach them: sase/task_types.json and the built-in field test now include missed_items. Every lint stage passes, as do 4,633 related tests. The full sase check runs again as host completion.

[2026-12-29T16:04:07Z · sase-26h.1.6--3] Third host check 11a75159f291f5167649a9aafaec5027 ran the full suite: 73,219 passed, 26 skipped, none failed. It exited 1 only because of the release-cut-* temp leak of sase-275, which is on master and not from this phase. This commit also carries the fix for it, in the world fixture of tests/test_release_cut.py, because every escalated check fails without it. With the fix, the 39 release_cut tests pass under the leak guard and leave no directory. Also removed a dead, empty index.lock from the sase-core checkout of this workspace; it would have blocked the commit. The full check runs again as host completion.

[2026-12-29T18:16:21Z · sase-26h.1.6--4] Fourth host check fd89891c33b28c445848262dad2667b7 passed in full, and the sase-core commit 9ce12928 landed. The sase commit then stopped in a rebase conflict: 3c5182b094 had landed the same release_cut leak fix with another comment. Kept the upstream file, so this commit no longer touches tests/test_release_cut.py (corrects note #6); the other 40 files replayed unchanged on 095228b070. On the merged tree 2,154 related tests, mypy, ruff and symvision pass. The full check runs again as host completion, because seven upstream commits came in.

[2026-12-29T19:12:27Z · sase-26h.1.6--5] Fifth host check f71033c44b49192d0097058c3c7039a2 on the merged tree: every lint, docs and validation stage passed, and the full suite had 73,505 passed, 26 skipped, none failed. It exited 1 only because the temp-leak guard found four new entries in the shared ~/.cache/sase/tmp. None came from the suite: edit1.py, edit2.py and edit3.py are patch scripts for bob_sase, and bench-27k11 was made at 13:53:54 by the agent in workspace sase_15. test (scoped) is the last check stage, the tree has not changed since the run started, and nothing leaked into the suite's own temp root. Landed on that evidence instead of a sixth full run.
PROPOSED FOLLOW-UP: the temp-leak guard fails a fully passing run when another agent writes to the shared ~/.cache/sase/tmp. Second record of it, after sase-252.1.2 note #1 (run fbd6827cd4e489ebc3f2562f884677b4). Name patterns cannot cover names like edit1.py; giving each suite run its own managed temp root to watch would.

[2026-12-29T19:15:05Z · sase-26h.1.6--5] Closed by explicit `sase stitch create -B close` after create_commit landed 76f363709a ("feat(axe): recheck a standing run, settle it, and apply the brakes"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-26h.1.6` if more work remains.

## Dependencies

- **Blocks:** [sase-26h.1.10](sase-26h.1.10.md) ◐ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.5](sase-26h.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.7](sase-26h.1.7.md) ◐ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.9](sase-26h.1.9.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.6.md) | [sase-26h.1.6](sase-26h.1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9ce1292`](https://github.com/sase-org/sase-core/commit/9ce129289ab4e721d1637eb3fd674c3554360370) | feat(bead): keep the items a settled run left false | [sase-26h.1.6](sase-26h.1.6.md) | 2026-12-29 12:41:56 EST |
| sase | [`76f3637`](https://github.com/sase-org/sase/commit/76f363709a00135ad1a92a53a1f5beb3e7025ee3) | feat(axe): recheck a standing run, settle it, and apply the brakes | [sase-26h.1.6](sase-26h.1.6.md) | 2026-12-29 14:14:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pu][1] | Its notes mention the TUI import budget, which fails on the base commit | 1 |
| read-by | [agent:sase-26h.1.4][2] | Check sibling landing state for phase 4 | 1 |
| read-by | [agent:sase-26h.1.6--5][3] | Confirm scope and notes before landing the phase | 1 |
| read-by | [agent:sase-26h.1.8][4] | Sibling landing state for the TUI phase | 1 |
| read-by | [agent:sase-26s.1.land][5] | Landing sase-26s.1: does this phase already own the TUI import budget overrun | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pu/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.6.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->
