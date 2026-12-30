# Bead: sase-252.1 — Seamless reboots

[Bead Pages](../README.md) / [sase-252](README.md) / sase-252.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.land`
**Created:** 2026-12-26 11:37:09 EST · **Closed:** 2026-12-30 04:38:46 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/seamless_reboots.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 18 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md

<!-- sase:links:end -->

## Description

After any restart of a machine, SASE brings back the agents that were cut off without losing their work, and `sase reboot` (terminal or TUI) shows what will happen, pauses working agents safely, reboots, and continues them.

## Notes

[2026-12-28T09:27:33Z · sase-262.1.land] DISCOVERED ISSUE: tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[shutdown] failed once in the Master Gate on b8077c8fa2 (run 52252749201, job 161587903573) and passed on the next commit, 15a1e04f50. After the boot, a second sase bead work was refused: 'bead-work cleanup would become destructive after preview; rerun to review ...land' (bead/cli_work_cleanup_apply.py:144). It looks like an agent changed state between the preview and the cleanup. Found while landing sase-262.1, which does not touch this code. I did not reproduce it locally.

[2026-12-28T12:43:24Z · sase-252.1.7.1.land] DISCOVERED ISSUE: Two recovery passes at once can record a delivered hand-over as left alone. Found while landing sase-252.1.7.1. The code is from sase-252.1.6 (1d09173311). hand_over_command saves agent_starting and only then writes a delivery receipt. If a second pass runs settle_hand_overs in between, _fate_of finds no evidence, reports 'never started' and puts the row back to pending. The first pass then loses its save_fate, and the next tick sees a finished command and leaves it. Reproduced every time by calling settle_hand_overs from inside _start_agent: the row went starting, pending, left_alone (finished), with exactly 1 launch. Impact: the follow-up agent does run, and only once, but status and the summary do not say that it was handed over. CI: tests/test_reboot_commands.py::test_two_recoveries_at_once_start_one_agent failed once with 'left_alone' instead of 'back' on c1be3daa58 (run 52269734537, test (4), job 161643746596). successor.py closes the same gap with a lock file per hold (_lock_path), which would fit here too.

[2026-12-28T12:43:31Z · sase-252.1.7.1.land] DISCOVERED ISSUE: tests/test_reboot_replay.py::test_the_launcher_dies is flaky. [noted] and [transferred] failed in one Master Gate job on 9498bdf2da (run 52261678191, test (1), job 161617375420), and [created] failed once locally on 296a8cf101. All three stop at 'alive == [meta pid]' in assert_runs_once (tests/_reboot_replay_helpers.py:193). It is a race in the test, not a second agent. I repeated the three steps 900 times with 16 workers: 2 runs saw an extra process, it never began work, and it was gone within 0.04s. Exactly one runner began in all 900. The launcher dies after it created a process, that process is refused and exits, and the test does not wait for that exit. Likely fix: wait until the refused processes are gone (wait_until_gone exists) before the assertion, and keep the check that only one began. The code is from sase-252.1.5.1, not from sase-252.1.7.1.

[2026-12-28T12:43:37Z · sase-252.1.7.1.land] Follow-up to note 1 (test_everybody_comes_back_in_their_place[shutdown]): it failed a second time on 9498bdf2da (run 52261678191, test (6)), in the same step. That step relaunched the whole epic twice in a row, and the second 'sase bead work' was refused because agents of the first were still starting. eeb8468b9c replaced that step with sase reboot resume, so the test no longer does this. It passed in every gate since and in two local runs. The refusal itself is a safety check that asks for a rerun.

[2026-12-28T17:33:40Z · toobig-e6.facts.0] Seen again: in one -n 4 run of the reboot tests, tests/test_reboot_replay.py::test_the_launcher_dies[transferred] and ::test_the_machine_goes_down_while_it_launches[created] failed. The same tree then passed that file 5 times in a row (46 tests each). The assertion text was not kept.

[2026-12-29T02:43:11Z · sase-252.1.8.1.land] DISCOVERED ISSUE: Nobody is told when the recovery job calls off a planned restart. If the sase reboot command dies or the machine stays up, the job continues the paused agents, and sase reboot status shows the reason, deferred work and next step. It posts no notification, because post_restart_notice needs a boot time. Whoever closed that terminal may believe that the machine restarted. The plan does not ask for a notice here, so sase-252.1.8.1 did not add one. The TUI phase (sase-252.1.9) could show it in its return line. Proposed by sase-252.1.8.1.4 (note 1).

[2026-12-29T02:43:18Z · sase-252.1.8.1.land] DISCOVERED ISSUE: The simulated boot in tests/fakey/_reboot_harness.py can damage SQLite databases. _rename_boot replaces the boot ID in every file, including the -wal file beside a database. That breaks the checksums of the WAL, and SQLite then drops committed rows. I tested this on a small database: after such a rewrite, 400 to 1200 of 1600 committed rows were left, or none. This is the likely cause of the one failure that sase-252.1.8.1.2 (note 2) saw: test_a_job_that_dies_anywhere_starts_nobody_twice[next-boot] stopped with sqlite3.DatabaseError on agent_artifact_index.sqlite. I did not reproduce that error itself. Likely fix: skip -wal and -shm files, because _rename_in_database already changes the rows through SQLite. The helper is from c626591224, before sase-252.1.8.1.

[2026-12-29T02:47:12Z · sase-252.1.8.1.land] DISCOVERED ISSUE: More evidence for note 3. tests/test_reboot_replay.py::test_the_launcher_dies[created] failed once more, in the Master Gate on f57d80f1ab (run 52432849207, test (4), job 162196716318). It stopped at the same line, alive == [meta pid] in assert_runs_once. All its cases passed 3 of 3 times locally on the same commit. This keeps turning the gate red, so the fix proposed in note 3 is worth doing soon.

[2026-12-29T14:11:46Z · dev-2z.1.land] DISCOVERED ISSUE: tests/test_reboot_claims_cleanup.py::test_a_pinned_claim_stays_and_stays_pinned (added in 8d62b77739 for sase-252.1.5.1.5) fails every time on Linux. Line 183 gets 1 from cleanup_stale_running_entries() instead of 0, so a pinned claim is released after a restart. dev-2z.1.1 saw it on clean b8077c8fa2 and eeb8468b9c. The dev-2z.1 land agent reproduced it on master b47cc1db1e by running that file alone: 1 failed, 15 passed.

[2026-12-30T04:00:52Z · sase-252.1.land] LANDING CHECK on 8f3c9dd594. All 11 phases and the 4 child epics are closed, and I read every note, the epic's commits and the engine, recovery, rollback, hand-over and helper code. No phase has a NO COMMIT note. No epic symbols are left. 595 focused reboot tests pass. The epic is complete except for the fixes below, which a tale plan makes before it closes this bead.

LEFT, all caused by this epic:
- Note 2: two recovery passes at once record a delivered hand-over as left alone. Reproduced again: 1 launch, final row left_alone (finished). It also failed test_two_recoveries_at_once_start_one_agent in the Master Gate on 8d23e6a56c (run 52659993224).
- Notes 3, 5 and 8: test_the_launcher_dies does not wait for the refused process to exit.
- Note 7: the simulated boot rewrites -wal and -shm files.
- Note 9: cause found. The sweep reads the real boot time of the host, so the test fails on every machine that is up for more than 14 days. With a faked uptime of 13 days 14 of 14 tests pass, with 15 days exactly this one fails. The product is right; the test has to use the boot time of its simulated machine.
- sase-252.1.10 note 4: sase reboot asks about an agent that is just starting and has no workspace claim yet.

SETTLED: note 1 by note 4. Note 6: the TUI return line shows a called-off restart until it was seen, so nobody has to guess. sase-252.1.10 note 7 (import budget): fixed by sase-26h.1.5, 11 of 11 pass.

INTEGRATION: reviewed what landed since c2f4440d23, most closely what touches dead agents. Taking over a dead agent's bead (de3d81d167) treats a returning agent as recovery in flight. The sweep that starts only when a process died (721310ed64) has a five-minute copy without a trigger, so the warning before a paused workspace expires still goes out. Standing runs (76f363709a) wait for agents that a restart brings back. Reopened plan and question gates (002aed6d24) do not touch the restart record. No change is needed.

DONE while landing: decision record decisions:stop-needs-a-request (stop_record = yes); the glossary correction was in place already. chezmoi b577c9f7 is applied on athena, so reboot runs sase reboot there. The sase_monitor skill is already deployed with the new text for all 7 providers; sase skill init would only rewrap lines. athena runs 480a411ccf, which has every fix that the VM proof found, and its service host was restarted on it.

FOLLOW-UP TRIAGE:
- .1 note 2 (Symvision needs sase-bob): +1 on sase-20b.
- .2 note 1 (temp-leak guard blames other agents' files): new sase-28p.
- .3 note 1 (conftest fixtures lost with mixed file arguments): reproduced, new sase-28q.
- .4 note 2 (test_output_option_keeps_e15): new sase-28o. .4 note 3 (joined ToolRun reads as stopped): new sase-28l.
- .6 note 1 (policy branch loses its next step): new sase-28j. .6 note 2 (lines before the JSON): new sase-28k. .6 note 3 (plain sleep): new sase-28n, because the plan left plain sleeps alone.
- .10 note 5 (other project file writers): new sase-28m. .10 note 8 (git config lock): +1 on sase-270.
- .10 note 9 (KVM): declined as a task. It is a permission on athena that only a person can give: sudo usermod -aG kvm bryan.

WATCH: the lander of sase-252.1.9.1 closed its bead before its commit landed. Its fix for the flaky test_a_crash_is_undone_with_one_key, the tui run of the VM proof and one help golden are not on master yet, and that test still fails in the Master Gate. The tale checks that they landed.

[2026-12-30T04:55:28Z · sase-252.1.9.1.land] DISCOVERED ISSUE: More evidence for note 9. tests/test_reboot_claims_cleanup.py::test_a_pinned_claim_stays_and_stays_pinned also fails every time on apollo at 94034e7910, and passes in the Master Gate (fleet-4p--2, note 5 on sase-252.1.9.1). The test and its code are from sase-252.1.5.1.5, not from the TUI epic.

[2026-12-30T08:18:33Z · sase-252.1.land] DISCOVERED ISSUE: tests/test_reboot_terminal.py can hang the whole test suite. Its answering threads wait only 5 seconds for the prompt (_read_until). If the preview is slower on a busy

… and 1797 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md) | [sase-252.1](sase-252.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`548d7cf`](https://github.com/sase-org/sase/commit/548d7cfc245300ea55552169348e840a2c16a0c2) | docs(memory): record that a stop needs a request | [sase-252.1](sase-252.1.md) | 2026-12-30 03:23:58 EST |
| sase | [`2432ea3`](https://github.com/sase-org/sase/commit/2432ea3cb2c1d895ddc6417cd8be90f8b9b8aafe) | fix(reboot): report delivered hand-overs and wait for starting agents | [sase-252.1](sase-252.1.md) | 2026-12-30 04:41:38 EST |
| sase--plans | [`sase--plans@93a2e15`](https://github.com/sase-org/sase--plans/commit/93a2e152e022fc1624d9f5df0e3a9b0ac3f264cf) | docs(plans): mark the seamless reboots epic as done | [sase-252.1](sase-252.1.md) | 2026-12-30 04:43:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.sase-254.cld][1] | Relevant to running a gateway or updates on the MacBook | 1 |
| read-by | [agent:sase-23j.1.3--1][2] | Will this epic land on master during the 0.20.0 rehearsal? | 1 |
| read-by | [agent:sase-23j.1.3--2][2] | See which reboot phases are landing during the release window | 1 |
| read-by | [agent:sase-252.1.1][3] | Parent epic notes | 2 |
| read-by | [agent:sase-252.1.10][4] | Remaining epic notes | 2 |
| read-by | [agent:sase-252.1.2][5] | Need epic context, other phases and boundaries | 2 |
| read-by | [agent:sase-252.1.3][6] | Need the epic state and sibling phases | 1 |
| read-by | [agent:sase-252.1.5.1.1][7] | Need ancestor epic decisions | 1 |
| read-by | [agent:sase-252.1.5.1.land][8] | Need the parent link | 1 |
| read-by | [agent:sase-252.1.6][9] | See the epic's phase layout and notes before working phase 6 | 1 |
| read-by | [agent:sase-252.1.7.1.land][10] | Need the containing epic's scope for the parent phase check | 4 |
| read-by | [agent:sase-252.1.8.1.land--code][11] | Verify parent epic sase-252.1 remains open while closing child phase sase-252.1.8 | 3 |
| read-by | [agent:sase-252.1.9.1.3][12] | Decisions that govern bulk continuation | 1 |
| read-by | [agent:sase-252.1.9.1.land][13] | Confirm the containing epic stays open | 2 |
| read-by | [agent:sase-252.1.land][14] | Last look for unread changes before proposing the plan | 3 |
| read-by | [agent:sase-264.1.5--2][15] | Check whether it tracks the reboot e2e power-cut failure | 1 |
| read-by | [agent:sase-26s.1.land][16] | Landing sase-26s.1: is the red TUI import budget or the test_configured failure already recorded here | 1 |
| read-by | [agent:toobig-e6.facts.0][17] | Need the epic scope for a flaky reboot replay test | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.sase-254.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.10/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.2/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.3/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.1/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.1.land.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.3/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md
[14]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md
[15]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.1.5.md
[16]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md
[17]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-e6.facts.0/README.md

<!-- sase:referenced-by:end -->
