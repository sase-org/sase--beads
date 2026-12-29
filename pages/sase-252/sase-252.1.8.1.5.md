# Bead: sase-252.1.8.1.5 — Wait for commits, pause working agents and order the reboot

[Bead Pages](../README.md) / [sase-252.1.8.1](sase-252.1.8.1.md) / sase-252.1.8.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) · **Assignee:** `sase-252.1.8.1.5` · **Size:** medium
**Created:** 2026-12-28 07:58:08 EST · **Closed:** 2026-12-28 16:47:05 EST
**Plan:** [202612/planned\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)

## Description

engine: implement the shared typed interaction and progress API, durable planned restart, bounded waits, parallel pauses, rescan, order and failure handling.

## Notes

[2026-12-28T21:43:24Z · sase-252.1.8.1.5] PROPOSED FOLLOW-UP: Make concurrent launches tolerate the .git/config lock — third sighting of the flake noted on sase-252.1.8.1.3 #3 and sase-252.1.8.1.4 #3, this time on another key. tests/fakey/test_reboot_pause_e2e.py::test_a_lost_command_continues_its_agent_in_this_boot failed once in launch_prompts with "git config --local sase.workspaceGitObjectsSource true failed ... could not lock config file .git/config" while the repo check ran beside it (1 failed, 15 passed with 4 workers). The whole file then passed 6 of 6 on the same tree. A retry has to cover every key that is written to the shared primary checkout, not just gc.pruneExpire.

[2026-12-28T21:43:33Z · sase-252.1.8.1.5] PROPOSED FOLLOW-UP: Try a cancel and a timeout at the real sudo password prompt on a disposable machine — sudo asks as root, so SIGTERM from its caller probably fails with PermissionError (reasoned from kill(2), not observed, as no test may run sudo). helper.close() now tolerates that: the pipe is closed, so a late password starts a program that reads EOF and exits. The prompt itself could keep reading the terminal, though, and sase-252.1.8.1.6 owns giving the terminal back.

[2026-12-28T21:44:09Z · sase-252.1.8.1.5] sase.reboot.operation.run_reboot(ui, yes=, wait_seconds=, store=) is the whole operation. sase.reboot.operation_models has the typed RebootUI, Step, Question, Choice and RebootResult that the terminal and TUI share.
For sase-252.1.8.1.6: implement RebootUI. authentication() is the block that leaves the terminal to sudo. canceled() is polled about every 0.1s, and choose() must return CANCEL once ended() is true. A KeyboardInterrupt before the order also cancels. After the order a SystemExit leaves the record rebooting. result.started says whether anything was recorded, result.settled whether the job still has work. Remove the run_reboot epic symbol there. Tests drive it with the private _RebootDeps (tests/_reboot_operation_helpers.py).
Also: RebootStore.change(durable=True) raises when the file or its directories cannot be flushed, and helper.close() survives a prompt it may not signal. No sase-core change was needed.
Verified: 65 operation tests with the real store, core, pauses, hold and rollback cover exact ordering, no effects on refusal, cancel, helper death, interrupt and terminal loss at four stages including between saving and sending the order, late agents and risks, finishing during selection, a changed claim, failed saves and stops, failed flush, same-boot timeout, changed boot and a concurrent run. 651 reboot, facade, job and signal-audit tests passed. sase tool run check c6bd213488e1ebc24ade19a48f053f06 passed with the full suite selected. Fakey reboot tests: 15 of 16 passed; the other failed on the known .git/config lock and passed on rerun. The new operation itself has no fakey test yet; that is phase integration. No sudo, no reboot, no real agent paused. Local epic symbols for this phase are gone; origin/master lists them until the host commits.

[2026-12-28T21:47:05Z · sase-252.1.8.1.5] Closed by explicit `sase stitch create -B close` after create_commit landed 8f49fdb4b9 ("feat(reboot): pause working agents and order the reboot only once they are saved"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.8.1.5` if more work remains.

## Dependencies

- **Depends on:** [sase-252.1.8.1.1](sase-252.1.8.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-252.1.8.1.2](sase-252.1.8.1.2.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-252.1.8.1.3](sase-252.1.8.1.3.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-252.1.8.1.4](sase-252.1.8.1.4.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [sase-252.1.8.1.6](sase-252.1.8.1.6.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.5/README.md) | [sase-252.1.8.1.5](sase-252.1.8.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8f49fdb`](https://github.com/sase-org/sase/commit/8f49fdb4b99a27c3a342488bc135134b651cdc3a) | feat(reboot): pause working agents and order the reboot only once they are saved | [sase-252.1.8.1.5](sase-252.1.8.1.5.md) | 2026-12-28 16:45:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.4][1] | Coordinate with sibling phases of the reboot operation | 1 |
| read-by | [agent:sase-252.1.8.1.5][2] | Confirm the close | 3 |
| read-by | [agent:sase-252.1.8.1.7][3] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.7/README.md

<!-- sase:referenced-by:end -->
