# Bead: sase-252.1.5.1.4 — Find and classify interrupted turns

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.4` · **Size:** medium
**Created:** 2026-12-26 17:03:56 EST · **Closed:** 2026-12-27 01:09:51 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

inventory: gather local facts from exact turns, ask the core for verdicts and checkpoint a bounded startup scan.

## Notes

[2026-12-27T06:05:12Z · sase-252.1.5.1.4] For claims, replay and service: sase.reboot.scan.scan_for_cut_off_agents(store, seconds=...) notes the running boot, finds every turn that an ended boot cut off, saves one decision each and retires the boots once nothing is open. It can stop at any time and goes on later; result.complete says whether everything is accounted for, result.unfinished says what is not. sase.reboot.facts.judge_turns(state, turns) reads the same facts again and saves nothing: use it right before a launch. A row's key is the directory of the running turn, and state.turns[key] has the launch directory, project file, PID, process token, bead and epic. Reason no_saved_start means a genuine legacy waiter; a lost, damaged or mismatched start file is missing_fact instead. The scan never decides about a carried agent that says starting unless the turn already names a newer process, so replay has to reconcile it before the boots can be retired. Gates and monitors are left out. A turn whose claims, hijacks or bead cannot be read goes to the user, and that decision stands. New core fact left_to_user (sase-core): an agent that an earlier restart held or listed is held again, never started.

[2026-12-27T06:05:24Z · sase-252.1.5.1.4] Verified: sase tool run check passed in sase (f0f7651d5027ff2552195ccdabc15494, every lint gate plus the full test suite) and in sase-core (c2aae4152b182bb52f82840ee8ec7562). An earlier sase run (e01d5ad602060cdf3544bf434e407ed2) had 71,408 passes and one audit failure from this change, fixed since. 72 new tests use the real core, store, index, bead store, hijack ledger and start files, and real runner processes that were stopped or killed. A read-only dry run on athena's own 30,000 turns found all 42 unfinished agents in about a second, the same with and without the artifact index. Nothing calls the scan yet; sase-252.1.5.1.7 does.

[2026-12-27T06:05:59Z · sase-252.1.5.1.4] Correction to the note above: 80 new tests, not 72.

[2026-12-27T06:09:51Z · sase-252.1.5.1.4] Closed by explicit `sase stitch create -B close` after create_commit landed e3292d5f2b ("feat(reboot): find and judge the agents a restart cut off"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.5.1.4` if more work remains.

## Dependencies

- **Depends on:** [sase-252.1.5.1.1](sase-252.1.5.1.1.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.5.1.3](sase-252.1.5.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.5](sase-252.1.5.1.5.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.6](sase-252.1.5.1.6.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.7](sase-252.1.5.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.4/README.md) | [sase-252.1.5.1.4](sase-252.1.5.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@743c234`](https://github.com/sase-org/sase-core/commit/743c2348926688879968058225199782595a4aa4) | feat(machine-restart): keep agents with the user across restarts | [sase-252.1.5.1.4](sase-252.1.5.1.4.md) | 2026-12-27 01:07:03 EST |
| sase | [`e3292d5`](https://github.com/sase-org/sase/commit/e3292d5f2bd6e0f26dda8aaa7a9e82bc1cf8c31f) | feat(reboot): find and judge the agents a restart cut off | [sase-252.1.5.1.4](sase-252.1.5.1.4.md) | 2026-12-27 01:08:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.5.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-252.1.5.1.5][2] | Need sibling phase notes for claims | 1 |
| read-by | [agent:sase-252.1.5.1.6][3] | Need sibling phase notes and handoffs for replay phase | 1 |
| read-by | [agent:sase-252.1.5.1.7][4] | Need sibling phase notes and handoffs for the service phase | 1 |
| read-by | [agent:sase-252.1.5.1.8][5] | Sibling phase notes for the exercise phase | 1 |
| read-by | [agent:sase-252.1.5.1.land][6] | Need the child scope and notes | 1 |
| read-by | [agent:sase-252.1.6][7] | Notes that bind the commands phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md

<!-- sase:referenced-by:end -->
