# Bead: sase-23j.1.2 — Prove the landed commit and answer the CI REPAIRS gate

[Bead Pages](../README.md) / [sase-23j.1](sase-23j.1.md) / sase-23j.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23j--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.md) · **Assignee:** `sase-23j.1.2` · **Size:** small
**Created:** 2026-12-22 20:28:24 EST · **Closed:** 2026-12-22 23:48:30 EST
**Plan:** [202612/ship\_sase\_0\_20\_0.md](https://github.com/sase-org/sase--plans/blob/main/202612/ship_sase_0_20_0.md)

## Description

answer-repairs-gate: require a green Master Gate, start Full CI, close sase-23d and sase-1vf, hand the window rules to the release phases, and answer recheck. No commit is expected because it only verifies CI and updates beads and one gate.

## Notes

[2026-12-23T03:28:12Z · sase-23j.1.2] PROPOSED FOLLOW-UP: tests/ace/tui/test_logs_pane_toasts.py::test_ace_app_notify_records_toast_history is flaky in Master Gate — line 166, assert toast_log.flush_toasts(timeout=2.0) returned False, meaning the toast writer thread had not drained three records in 2 seconds. Seen once in the last 60 Master Gate runs: https://github.com/sase-org/sase/actions/runs/51233624629/job/158253027893 on 859f17bd07 (Python 3.12, xdist gw1). The same commit passed 15 of 15 local runs on Python 3.14. Cause not proven; a slow or starved writer thread on the runner is the likely one. No existing bead tracks it.

[2026-12-23T03:28:20Z · sase-23j.1.2] Progress at 03:30 UTC Dec 23. The CI REPAIRS gate is still pending and unanswered.

MASTER GATE 51233624629 on the repair commit 859f17bd07 finished red: 10 of 11 jobs green, including shard 7 with the startup budget. Shard 1 (job 158253027893) failed only test_ace_app_notify_records_toast_history. That looks intermittent: it passed 15 of 15 local runs on the same commit, it is the only failure of that test in the last 60 Master Gate runs, and the repair does not touch the toast writer. No rerun was used, because master moved to 738104663e, which contains every repair and has its own Master Gate run, 51237000893. That run is the one to require green.

FULL CI: none dispatched yet. 51228287673 is on e1ba0e8461, before the repairs. Its one failure so far is the startup budget that 859f17bd07 fixes.

DONE: release instructions noted on sase-1zz.6.4, .2 and .3; deferral noted on sase-1vv; sase-23d closed. LEFT: green Master Gate, one Full CI on the repaired tip, close sase-1vf, answer the gate, verify the successor.

[2026-12-23T04:17:50Z · sase-23j.1.2--1] PROPOSED FOLLOW-UP: fix the race behind sase-1r6 (test_muse_invoke_survives_a_provider_the_watchdog_had_to_kill) — cause now shown. MuseProvider._run_subprocess spawns the provider first; start_completion_watchdog then records final_submission_signature() as the "already present" baseline. A declaration written before that moment is treated as an old one and ignored, so the watchdog never fires and the test waits out the 300s sleep of its fake provider. Delaying the watchdog start by 1s made it miss 5 of 5 times; with no delay it fired 28 of 28 times, and the test itself passed 12 of 12 local runs. Likely fix: take the baseline before Popen and pass it in, for every provider that uses the watchdog. Seen in CI at https://github.com/sase-org/sase/actions/runs/51237000893/job/158272584045 (300.04s, Python 3.12). Already tracked by sase-1r6, so this needs evidence added there, not a new bead.

[2026-12-23T04:18:04Z · sase-23j.1.2--1] Progress at 04:20 UTC Dec 23. The CI REPAIRS gate is still pending and unanswered.

MASTER GATE 51237000893 on 738104663e, attempt 1: 10 of 11 jobs green. Shard 7 failed only the sase-1r6 test, a confirmed intermittent race (see the previous note). Neither 859f17bd07 nor 738104663e touches src/sase/llm_provider or that test. Shard 1, red on 859f17bd07, passed here.

RERUN: the one allowed failed-jobs rerun is now used. Attempt 2 reruns shard 7 only. Do not rerun again; if it is red, use a newer green Master Gate on a descendant of 859f17bd07, or record the blocker on sase-23j.

LEFT: green Master Gate, one Full CI on the repaired tip (none dispatched yet), close sase-1vf, answer the gate, verify the successor.

[2026-12-23T04:48:30Z · sase-23j.1.2--2] Verified by sase-23j.1.2--2, 04:50 UTC Dec 23.

MASTER GATE: 51237000893 attempt 2 on 738104663e is green in all 11 jobs. 738104663e contains 859f17bd07 and was still the master tip.

FULL CI: dispatched one manual run, https://github.com/sase-org/sase/actions/runs/51249046847, head SHA confirmed as 738104663e. At close it was in build-core with no failed job. Its lint and test results are NOT proven; sase-1zz.6.4.2 waits for them.

BEADS: sase-1vf closed with the repair SHA, repeat counts and green run. sase-23d was closed earlier in this phase.

GATE: custom-07231080-fcce-436c-b323-d36e6bc6b99e answered recheck at 04:43 UTC and settled. Its follow-up sase-1zz.6.4.2--a launched and was alive in workspace 15 with the full feedback. No merge authority was given.

PROPOSED FOLLOW-UP: add evidence to sase-129, no new bead. test_rows_apply_and_loading_clears_while_cleanup_is_blocked was the only failure in the Python 3.13 shard 2 job of Full CI 51228287673 on e1ba0e8461 (job 158243338963): a 1.0 s asyncio wait_for expired. Its test file passed 12 of 12 local runs on Python 3.14 at 859f17bd07. It can turn the new Full CI red without a real regression. The other three red shards in that run were the startup budget, fixed by 859f17bd07.

## Dependencies

- **Depends on:** [sase-23j.1.1](sase-23j.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23j.1.3](sase-23j.1.3.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23j.1.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.2.md) | [sase-23j.1.2](sase-23j.1.2.md) | 0 |
