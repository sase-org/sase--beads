# Bead: sase-252.1.9.1.1 — The reboot screen

[Bead Pages](../README.md) / [sase-252.1.9.1](sase-252.1.9.1.md) / sase-252.1.9.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.9.md) · **Assignee:** `sase-252.1.9.1.1` · **Size:** medium
**Created:** 2026-12-28 23:53:01 EST · **Closed:** 2026-12-29 05:19:10 EST
**Plan:** [202612/tui\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/tui_reboot.md)

## Description

screen: add Reboot to the Q menu and the command palette, and one screen that previews the restart, runs the shared engine as a live checklist, asks its questions, and can cancel until the order.

## Notes

[2026-12-29T05:06:10Z · sase-252.1.9.1.1] PROPOSED FOLLOW-UP: Ask phase sase-252.1.10 to verify Esc after the password in its virtual machine — confirm that Textual receives Esc while real sudo stays alive, no order is sent, and paused agents continue.

[2026-12-29T10:18:55Z · sase-252.1.9.1.1] PROPOSED FOLLOW-UP: Already tracked by sase-270 — check e4916c8d949da065b33f2b042a3d9c95 had 73079 passes and one KNOWN failure in test_a_cut_off_command_is_handed_over_once[shutdown]. Concurrent launches hit the .git/config lock setting sase.workspaceGitObjectsSource at _reboot_harness.py:483. Both shutdown and power-cut passed on the same tree when rerun. No new task needed.

[2026-12-29T10:19:10Z · sase-252.1.9.1.1] Implemented Q 4/b and palette reboot preview, wait picker, shared engine checklist, questions, draft protection and cancellation through rollback. Verified with an injected helper and simulated agents. Nine PNG checks matched locally and in UTC. Check e4916c8d949da065b33f2b042a3d9c95 passed lint and docs, 73079 tests passed and 26 skipped. Only failure was the known sase-270 Git lock race, both variants passed on unchanged rerun. No epic symbols. Recorded the real post-password Esc VM check for sase-252.1.10.

[2026-12-29T11:41:09Z · sase-252.1.9.1.1] PROPOSED FOLLOW-UP: Investigate intermittent failure of tests/service/test_service_host_orphans.py::test_a_new_host_replaces_the_procs_of_two_dead_hosts during rebase verification. Check 8b5f15e188339004e20fad502c3fe780 failed once under 12 workers. The ready file existed, but only receiver was in the host children snapshot at line 534. The test passed serially on the identical tree (1 failure in 2 observations), then passed again with 12 workers in dffa5efdf9ea87f86b22f8cd4415dff1. Check whether child registration can lag the ready file.

[2026-12-29T13:57:50Z · sase-252.1.9.1.1] Service-host follow-up resolved during verification. The startup race recurred in check 603792a544f6487ce09b9471c53ecd22. A controlled 250 ms delay in claim_proc_supervisor reproduced the missing web entry. Waiting for the port marker and both launch registrations in the test fixed the delayed case, and all 23 service-host orphan tests passed. No separate task needed.

## Dependencies

- **Blocks:** [sase-252.1.9.1.3](sase-252.1.9.1.3.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.9.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.1/README.md) | [sase-252.1.9.1.1](sase-252.1.9.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3c5182b`](https://github.com/sase-org/sase/commit/3c5182b094f359d3793a719832b78b23d5f4d073) | feat(tui): preview and cancel machine reboots from the quit menu and palette | [sase-252.1.9.1.1](sase-252.1.9.1.1.md) | 2026-12-29 11:44:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.9.1.1][1] | Need the phase scope and design file | 4 |
| read-by | [agent:sase-252.1.9.1.3][2] | prior phase notes | 1 |
| read-by | [agent:sase-252.1.9.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md

<!-- sase:referenced-by:end -->
