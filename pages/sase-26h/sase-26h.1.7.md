# Bead: sase-26h.1.7 — Check or start a standing task on request

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.7` · **Size:** medium
**Created:** 2026-12-27 23:42:11 EST · **Closed:** 2026-12-29 20:15:57 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

start: add sase standing check and start; a person's start runs now, and an agent's start becomes a ready run that the existing triage gate asks about.

## Notes

[2026-12-29T19:37:12Z · sase-26h.1.7] Integration for observe and switch: sase standing check <job> -P <project> -o prints the comparison records and differences. It takes a job name, so it works before any standing bead exists. sase standing check <id> runs the check as a scheduled tick would. src/sase/axe/standing_start.py has find_target, check_now, start_now and start_request; runs that skip the schedule pass RunStart into run_configured_chop_once. The three epic-symbol rows are gone.

[2026-12-29T19:37:25Z · sase-26h.1.7] Behavior the plan left open: a start keeps the inhibit_if guards and the set-aside items, and ignores once_per keys. It evaluates the trigger with threshold 1 and moves its checkpoint, or a docs run could never be judged as fixed. A requested run has a TaskTriage gate with Launch and Close only, because the core refuses to snooze runs. While another run is open or the task is paused, no new gate is raised for the request, so nobody is asked a question whose yes cannot start anything. An agent whose check says true files no request. A run started below the trigger threshold is judged by the normal trigger, so fixed says little there (documented).

[2026-12-29T19:37:35Z · sase-26h.1.7] Verified: 16 new tests on a real temporary bead store cover a start by a person and a request by an agent end to end, approval after the statement became true, approval while another run is open, decline, pause, daily limit, threshold and checkpoint, once_per, observing jobs and the gate text; one more goes through the real CLI mutation. 97 standing tests, 478 scheduler, gate and completion tests, 151 bead work tests, the triage tests, mypy and symvision pass. sase-core needed no change. Not tried live: this machine has no standing task or standing: job yet. The full sase check runs as host completion.

[2026-12-30T01:13:02Z · sase-26h.1.7--1] Integrated with sase-26h.1.9 (runs.review each): a start then asks the review plugin for a task and launches nothing. An approved request closes as canceled and names that task, because the plugin bead is the run. While the last run is in review, or without a plugin, the request keeps waiting. New: ChopRunOutcome.review_task and StandingStore.cancel_request, four more tests, and a paragraph in standing-tasks.md.

[2026-12-30T01:13:09Z · sase-26h.1.7--1] Verified on top of ffd082e23d: every just check lint and docs stage passes, and the full suite ran in four shards (about 73,900 tests). The monitored just check had timed out after 41 of its 60 minutes in the check queue. Not green: test_kind_coverage (upstream, see the follow-up), one setup error in test_bead_changes_tracking (a git clone failed once, then 3 of 3 passes), and two worker gate tests that failed only because the shards set SASE_PYTEST_WORKER_CEILING; both pass without it.

[2026-12-30T01:13:16Z · sase-26h.1.7--1] PROPOSED FOLLOW-UP: Give the two values of sase artifact link adopt-project a completion hint — since 2e0c1fc1a5 tests/completion/test_kind_coverage.py fails on master for artifact/link/adopt-project:apply and :former_key. This phase does not touch that command, and no open bead tracks it.

[2026-12-30T01:13:23Z · sase-26h.1.7--1] PROPOSED FOLLOW-UP: Do not count the check queue against the time budget of a verify monitor — just check waited 41m 13s for a slot, so a 1h budget left 19 minutes for a run that typically takes 35.

[2026-12-30T01:15:57Z · sase-26h.1.7--1] Closed by explicit `sase stitch create -B close` after create_commit landed dce76e1bf6 ("feat(axe): check or start a standing task on request"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-26h.1.7` if more work remains.

## Dependencies

- **Blocks:** [sase-26h.1.11](sase-26h.1.11.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.6](sase-26h.1.6.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.7.md) | [sase-26h.1.7](sase-26h.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`dce76e1`](https://github.com/sase-org/sase/commit/dce76e1bf6aa2d271b66ccd1e6b9dc30d63e2aa3) | feat(axe): check or start a standing task on request | [sase-26h.1.7](sase-26h.1.7.md) | 2026-12-29 20:15:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.4][1] | Check sibling landing state for phase 4 | 1 |
| read-by | [agent:sase-26h.1.7--1][2] | Confirm status and notes after the timed-out verification | 1 |
| read-by | [agent:sase-26h.1.8][3] | Sibling landing state for the TUI phase | 1 |
| read-by | [agent:sase-288--code][4] | Identify the owner of the pre-existing stale Symvision declarations in the base Justfile. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.7.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-288.md

<!-- sase:referenced-by:end -->
