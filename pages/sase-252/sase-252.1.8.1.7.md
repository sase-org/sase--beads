# Bead: sase-252.1.8.1.7 — Prove shutdown ordering and recovery with real agent processes

[Bead Pages](../README.md) / [sase-252.1.8.1](sase-252.1.8.1.md) / sase-252.1.8.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) · **Assignee:** `sase-252.1.8.1.7` · **Size:** medium
**Created:** 2026-12-28 07:58:09 EST · **Closed:** 2026-12-28 21:22:53 EST
**Plan:** [202612/planned\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)

## Description

integration: use the isolated fakey harness and a harmless substitute helper to test the complete command, process death, cancellation races and simulated boot.

## Notes

[2026-12-29T02:22:31Z · sase-252.1.8.1.7] PROPOSED FOLLOW-UP: Make concurrent launches tolerate the .git/config lock — fourth sighting of the flake noted on sase-252.1.8.1.3 #3, .4 #3 and .5 #1. tests/fakey/test_reboot_pause_e2e.py::test_a_lost_command_continues_its_agent_in_this_boot failed once in launch_prompts on the unchanged tree 7767fedfb5 ('git config --local gc.pruneExpire never failed ... could not lock config file .git/config'), then passed on rerun. The new command tests launch their agents one after another to avoid it.

[2026-12-29T02:22:44Z · sase-252.1.8.1.7] PROPOSED FOLLOW-UP: Decide whether a planned reboot should wait for a finished runner to exit — inventory drops a turn once done.json exists, so in test_a_commit_ends_before_the_reboot the finisher's process was still in /proc when the helper got the order. Its commit was pushed and its turn done by then. What the runner still does after done.json (workspace release, scratch cleanup, notification) can be cut off; I did not check whether anything there matters.

[2026-12-29T02:22:53Z · sase-252.1.8.1.7] Added tests/fakey/test_reboot_command_e2e.py (19 tests) and _reboot_command_harness.py: the real sase reboot command in its own process, with real runners, supervisor, terminal and recovery jobs, and a harmless child behind the real pipe protocol. Only the helper factory and the systemd boot probe are replaced. Covered: the helper reads a durable order from disk only after verified pauses; after the simulated boot one new turn with work intact, waiter and queue place kept, monitor handed over, no duplicates; no change before authentication (no, hang-up, kill, denied, dry run); kill before the hold, while waiting, while held, mid-pause, all saved, order saved but not sent, and during rollback, each with jobs and a second command racing the live owner; Esc and hang-up during a parallel pause with late agents; refused, ignored and lost-helper reboots; canceled, dismissed and earlier-held work stays down; failed save canceled or accepted; a commit finishes first. Every test checks that no helper, hold, owner or active restart is left and nobody tried to get root. Found and fixed one bug: while a question was open, the cancel check swallowed typed keys, so an answer could lose its Enter (src/sase/main/_reboot_terminal.py, regression in tests/test_reboot_terminal.py, old behavior confirmed failing). Verified: 19/19 command tests passed in the last run, 717 reboot unit and job tests, 30 older fakey tests, and sase tool run check d66b11b71fc04f6749ad5b6bc660fbd7 passed. The first check c96eb96a3b9c9bfdb3add7fcfbaa5c62 stopped at symvision on the missing sase-bob checkout (known, sase-252.1.8.1.2 #3) and passed once it was opened. No sudo, no reboot, no real agent paused.

## Dependencies

- **Depends on:** [sase-252.1.8.1.6](sase-252.1.8.1.6.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.7/README.md) | [sase-252.1.8.1.7](sase-252.1.8.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f57d80f`](https://github.com/sase-org/sase/commit/f57d80f1ab229a3cc4e221ebf7d425e744aafa33) | fix(reboot): keep typed answers and prove the reboot command end to end | [sase-252.1.8.1.7](sase-252.1.8.1.7.md) | 2026-12-28 21:24:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.7][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.7/README.md

<!-- sase:referenced-by:end -->
