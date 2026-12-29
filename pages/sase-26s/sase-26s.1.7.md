# Bead: sase-26s.1.7 — Update the Mac, measure and check it

[Bead Pages](../README.md) / [sase-26s.1](sase-26s.1.md) / sase-26s.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.plan.md) · **Assignee:** `sase-26s.1.7` · **Size:** medium
**Created:** 2026-12-28 15:53:20 EST · **Closed:** 2026-12-29 08:59:08 EST
**Plan:** [202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Description

mac-rollout: put the changes on the Mac after approval, measure again, check that its features work, and record the result.

## Notes

[2026-12-29T03:53:52Z · sase-26s.1.7] Before the rollout (2026-12-28 22:52 EST): Mac awake, on AC power, no agents; phases 1-6 and sase-26r are on master. The Mac is at sase 3ac0a510de / sase-core fdbdf13c, so it needs the update. Approval is requested through a gate; steps 3-7 (settings, caches, 30-minute measurement, feature check, runbook After column) remain.

[2026-12-29T04:43:52Z · sase-26s.1.7--1] Progress after the approved update (Mac on sase 721310ed64, sase-core 5fecd1333b, TUI re-executed in place at 23:30:29 as PID 48138, tui_startup record confirms the new revision). Step 3 done: merged config on the Mac has checks/orphan_agent_scope_reap disabled, usage interval 300, epic_liveness and epic_rearm run_every 5m, max_running_agents 2, tmux status-interval 10; Bob jobs unchanged (bob_dispatch 60s, bob_dispatch_lane 2s with fs trigger, max_quiet 1h). Step 4 done: all 8 bead caches (4 under ~/projects, 4 under ~/.sase/projects) are at schema 4 / reducer 5 after one read and match a full replay (sase 9766, bob-cli 5459/5458, fleet 400, dev 291 issues); roost is a legacy store without a cache. Part of step 6 done: watching the idle TUI's children for 40 s, 15 s and 30 s showed no ps or sysctl. It showed about 10-25 git starts a second instead: the MEMORY lane of the selected agent row (sase-26y) re-queries every memory note that agent read once its timeline is over 2 s old (_memory_history_timelines.py _spawn_timeline_revalidation, sase_core memory_history path_status), about 9 git calls per note. Pre-existing code (October), not from this epic. Step 5 running: 30-minute sample started 23:43:23 EST on the Mac, output in /tmp/mr_after.txt.

[2026-12-29T07:36:58Z · sase-26s.1.7--2] Step 5 and 7 result, 30 idle minutes on the Mac (2026-12-28 23:43:23 to 2026-12-29 00:13:23 EST, STABLE, TUI open, no agents, no sleep, AC power): SASE 71.80% of a core, down from 99.39%. The 60% target was MISSED by 11.8 points. Job starts 19.66/min, down from 31.60 (target 25 met). Memory 2005.1 MiB, up from 1970.2 (+1.8%). tmux 3.69%, down from 21.52%. The runbook has the full tables. Step 6 so far: one Telegram receiver (PID 62521), no ps or sysctl from the idle TUI, no new kind of job error since the update; escalation_chop timed out once in the window (23:46:59) and dispatch_tick once after it (00:45:08), and both did so many times before the update. Still open: one local agent and one waiting agent finishing on the Mac, asked for through a gate because agents may not start agents directly. Only Bryan can try: start a mac Bob task, answer a gate from Obsidian, reply in Telegram.

[2026-12-29T07:37:12Z · sase-26s.1.7--2] PROPOSED FOLLOW-UP: stop the TUI's MEMORY lane from rechecking git history on a timer while idle. With row sase-26y selected, the idle TUI started about 10-25 git processes a second. Its child CPU was 9.05% of a core in the 30-minute sample, against 4.43% before (whose selected row is unknown). Cause: _memory_history_timelines.py _spawn_timeline_revalidation re-queries every note the agent read once its timeline is 2 s old, about 9 git calls per note. A recheck only when HEAD or the note changed would avoid it.

[2026-12-29T07:37:19Z · sase-26s.1.7--2] PROPOSED FOLLOW-UP: make Bob's dispatch_tick cheaper and find out why it hangs. routine:bob_dispatch used 12.44% of a core, the largest routine; the job ran 0.87 times a minute at about 7 s each and was a no-op every time. It also hit its 180 s timeout 12 times from 2026-12-27 13:09 to 2026-12-29 00:45:08, before and after the update, each time blocking its routine (the 00:45 tick took 214.7 s). An fs trigger with a max_quiet backstop is one option.

[2026-12-29T07:37:26Z · sase-26s.1.7--2] PROPOSED FOLLOW-UP: reduce the idle cost of sidecar_auto_sync and bead_task_triage on the Mac. routine:sidecar_sync used 5.76% of a core (5.34% before, so no gain) and 74% of its runs did nothing. routine:checks used 6.12%; bead_task_triage is its slowest job, averaging 17.3 s a run and up to 111.5 s over 9 runs.

[2026-12-29T07:37:34Z · sase-26s.1.7--2] PROPOSED FOLLOW-UP: look at the idle TUI's own CPU on macOS, for example with a file watcher instead of polling. The TUI process itself used 12.35% of a core with nothing happening (13.38% before), so this epic barely changed it.

[2026-12-29T07:37:42Z · sase-26s.1.7--2] PROPOSED FOLLOW-UP: run the routines in fewer processes to save memory. The 14 routine processes hold 874.8 MiB of SASE's 2005.1 MiB on the 8 GiB Mac, about 62 MiB each, and this epic did not change that. It needs its own plan, because it makes routines less isolated from each other.

[2026-12-29T07:37:49Z · sase-26s.1.7--2] PROPOSED FOLLOW-UP: find out why escalation_chop hits its 40 s timeout on the Mac. It normally finishes in about 2 s, but it timed out more than 35 times on 2026-12-28, before and after the update, including once in the idle window (23:46:59) with no agents running.

[2026-12-29T12:04:25Z · sase-26s.1.7--3] The agent check on the Mac (2026-12-29 06:24 EST) gave NO valid result. mac_check_a failed after 16 s with "Not logged in - Please run /login"; mac_check_b never got past waiting for it and was killed from the TUI at 06:31. Cause: my gate started them over SSH, where the macOS login Keychain cannot be used (claude auth status over ssh says loggedIn false; the keychain reports "User interaction is not allowed"). Agents started the normal way finished on the Mac on 2026-12-28 before the update. No agent has yet been confirmed to finish on the updated Mac. A second try through the Mac tmux server is asked for in a new gate. Runbook commit 47a8852e9b is on master.

[2026-12-29T13:49:38Z · sase-26s.1.7--4] The second agent check (2026-12-29 07:46 EST) also gave NO valid result, and no agent was started. Its "not_logged_in" was wrong about the desktop session: the script looked for tmux in /tmp, but the Mac keeps its socket under ~/tmp/tmux (TMUX_TMPDIR in ~/.profile, not loaded over ssh), so it started a new tmux server inside the ssh session, again without Keychain access. Checked 08:48 EST: claude auth status says loggedIn true through the desktop tmux server (PID 46887) and false over ssh. Not caused by this epic. No agent has yet been confirmed to finish on the updated Mac. A corrected script passed a dry run through the desktop tmux with the real login check (launch and wait stubbed); a third gate asks to run it. The Mac checkout has since moved to 6196901933.

[2026-12-29T13:59:01Z · sase-26s.1.7--5] Step 6 agent check PASSED on the updated Mac (2026-12-29, Mac checkout 6196901933, which contains 721310ed64). Started through the desktop tmux server by the approved gate; wait exit 0, 2 succeeded. mac_check_c replied READY and finished at 08:54:51 EST; mac_check_d waited for it, started at 08:54:53, replied DONE and finished at 08:55:13. This replaces the two invalid tries in notes 10 and 11. No temp files remain on the Mac or athena; the dead tmux socket left by the second try is removed. Not tested, only Bryan can: start a mac Bob task, answer a gate from Obsidian, reply in Telegram.

[2026-12-29T13:59:08Z · sase-26s.1.7--5] Verified: Mac updated and settings live; 8 bead caches at schema 4 match a full replay; 30-minute idle sample 99.39% -> 71.80% of a core (60% target MISSED), 31.60 -> 19.66 job starts/min (25 target met), memory 1970 -> 2005 MiB; runbook commit 47a8852e9b on master; one Telegram receiver, no ps/sysctl from the idle TUI, no new kind of job error; a local agent and a waiting agent both finished on the Mac. Six PROPOSED FOLLOW-UP notes for the land agent.

## Dependencies

- **Depends on:** [sase-26s.1.1](sase-26s.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-26s.1.2](sase-26s.1.2.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-26s.1.3](sase-26s.1.3.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-26s.1.4](sase-26s.1.4.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-26s.1.5](sase-26s.1.5.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-26s.1.6](sase-26s.1.6.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26s.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.1.7.md) | [sase-26s.1.7](sase-26s.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`47a8852`](https://github.com/sase-org/sase/commit/47a8852e9b96170727baee557e8bad5c7e56ea2b) | docs(perf): record MacBook CPU numbers after the diet | [sase-26s.1.7](sase-26s.1.7.md) | 2026-12-29 02:39:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26s.1.7--2][1] | Continue the mac-rollout phase: notes from the earlier turn and remaining acceptance steps | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.1.7.md

<!-- sase:referenced-by:end -->
