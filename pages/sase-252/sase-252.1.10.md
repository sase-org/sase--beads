# Bead: sase-252.1.10 — Prove it with real shutdowns

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.10` · **Size:** medium
**Created:** 2026-12-26 11:37:13 EST · **Closed:** 2026-12-29 03:36:34 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

proof: build a disposable virtual machine test that runs sase reboot, a plain reboot and a forced power-off against an agent in every state, and fix what it finds.

## Notes

[2026-12-29T02:43:25Z · sase-252.1.8.1.land] From landing sase-252.1.8.1, for the virtual machine test: also cancel sase reboot, and let it time out, while sudo is asking for the password. No test may run sudo, so this was never tried. sudo asks as root, so our SIGTERM probably fails with PermissionError. helper.close() allows for that, and a late password only starts a program that finds its pipe closed and exits. But the prompt might keep reading the terminal after the command is gone. Check that the terminal works normally afterwards and that nothing reboots. Proposed by sase-252.1.8.1.5 (note 2).

[2026-12-29T06:39:47Z · sase-252.1.10] PROGRESS: tools/reboot_vm_proof boots disposable QEMU machines and runs sase reboot, a plain reboot, a power cut and the sudo prompt. It found and I fixed: (1) sase reboot never got to a password on Debian 13, because sudo 1.9.16p2 segfaults with an empty environment (helper.py); (2) after a planned restart an open question was listed as "needs you" (_facts_reader.py); (3) a commit glued its section onto the last line of a project file without a final newline (read_patch_lines). The final run on the finished tree is under way.

[2026-12-29T06:54:29Z · sase-252.1.10] RESULTS of tools/reboot_vm_proof on the finished tree (4 machines, 36 minutes, emulated CPU): 83 of 83 checks passed.
- sase reboot: 20 of 20. A person typed the sudo password, SASE waited for a commit that was being pushed, paused 2 working agents with verified snapshots and rebooted. Both continued by themselves, once, in the same workspace with their unsaved work.
- Plain reboot: 20 of 20, then sase reboot resume --all 3 of 3, then a second reboot within ten minutes 9 of 9 (nothing started by itself, everything needs you).
- Power cut (QEMU killed): 20 of 20, then resume --all 3 of 3.
- Each restart had every state of the promise table, an epic with one working and three waiting phases, a bead canceled and a timer run out while the machine was off.
- Password prompt of sudo (note 1): 8 of 8. Ctrl-C, two minutes of silence and three wrong passwords leave no sudo, a normal terminal, no restart record, and no reboot.
FOUND AND FIXED: sudo 1.9.16p2 (Debian 13) crashes when it gets an empty environment, so sase reboot failed before the password prompt every time. After a planned restart, an open question was listed as needing you. A commit damaged the last line of a project file that has no final newline.
LIMITS: /dev/kvm is closed to this user, so the CPU was emulated, and in the test image only, a watched command gets more time to start. "Without a workspace" was made by dropping the claim of a working agent, because every launch gets a workspace today. The restart condition for the alias in phase switch (all three restarts pass) is met.

[2026-12-29T06:54:40Z · sase-252.1.10] PROPOSED FOLLOW-UP: sase reboot stops to ask about an agent that is just starting — an agent admitted from the queue right before the launch hold has no workspace claim for some seconds, so it is judged "has no workspace to keep" and the person must answer a question that would settle by itself. Seen once in the VM. Looking again after a few seconds before asking would avoid it.

[2026-12-29T06:54:51Z · sase-252.1.10] PROPOSED FOLLOW-UP: other writers of project files read them without read_patch_lines — hooks/persistence.py, mentors/entries.py, mentors/status.py and comments/operations.py still use readlines() and may glue a new section onto a last line without newline. I fixed only the commit, timestamp and delta writers, where I reproduced it.

[2026-12-29T08:36:05Z · sase-252.1.10] FINAL RESULTS of tools/reboot_vm_proof on the finished tree, based on bbffb521de (this replaces my earlier results note): 83 of 83 checks passed in 33 minutes, no row failed.
- sase reboot 20 of 20; plain reboot 20, resume --all 3, second reboot within ten minutes 9; power cut 20, resume --all 3; password prompt (note 1) 8.
FIXED, each with a test: (1) sudo 1.9.16p2 on Debian 13 crashes when it gets an empty environment, so sase reboot failed before the password prompt every time. (2) stale_running_cleanup starts when a runner dies. If it ran in the middle of a pause, it wrote to the hijack record of that pause, and sase reboot called the restart off ("the hijack changed during readback"). It took every immediate stop for a latch (_latch_reconcile.py). (3) After a planned restart, an open question was listed as needing you. (4) A commit damaged the last line of a project file without a final newline.
CHECK: every lint stage passed. Scoped tests: 73,061 passed, 2 failed, neither from this phase (see the follow-ups).
The condition of phase switch for the alias, that all three restarts pass, is met.

[2026-12-29T08:36:11Z · sase-252.1.10] PROPOSED FOLLOW-UP: the TUI imports sase.core.atomic_temp and sase.notification_gates.durability at startup — tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails on clean master bbffb521de as well. It probably came with 4456040133 (phase sase-252.1.9), which reads the reboot store. sase-1ai tracks the CPU time of the same test, not this.

[2026-12-29T08:36:18Z · sase-252.1.10] PROPOSED FOLLOW-UP: two launches at the same moment can fail on the lock of .git/config — "git config --local gc.pruneExpire never failed: could not lock config file .git/config: File exists" ended a sase run once in tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[power-cut], and the test passed on rerun. The launch could retry.

[2026-12-29T08:36:25Z · sase-252.1.10] PROPOSED FOLLOW-UP: tools/reboot_vm_proof is about ten times slower than it has to be on athena — bryan is not in the kvm group, so the processor is emulated. A person can add bryan to that group as root (usermod -aG kvm bryan) and log in again.

[2026-12-29T08:36:34Z · sase-252.1.10] Real restarts in disposable QEMU machines keep every row of the promise table: 83 of 83 checks on the finished tree (sase reboot, plain reboot, power cut, resume --all, second reboot within ten minutes, password prompt). Found and fixed 4 bugs, two of which stopped sase reboot itself. All lint stages pass; 73,061 scoped tests pass and the 2 failures are not from this phase (one reproduces on clean master, one is a git config lock race that passed on rerun).

## Dependencies

- **Blocks:** [sase-252.1.11](sase-252.1.11.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.8](sase-252.1.8.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.10/README.md) | [sase-252.1.10](sase-252.1.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ad8f0cb`](https://github.com/sase-org/sase/commit/ad8f0cb65700f3349a64de2d257b6279c44c1b59) | fix(reboot): prove recovery with real restarts and fix what they found | [sase-252.1.10](sase-252.1.10.md) | 2026-12-29 03:38:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 1 |
| read-by | [agent:sase-252.1.10][2] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-252.1.9.1.land][3] | Did the VM phase cover Esc after the password? | 1 |
| read-by | [agent:sase-252.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.10/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
