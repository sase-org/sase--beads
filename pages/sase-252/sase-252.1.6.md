# Bead: sase-252.1.6 — Hand over commands that were cut off

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.6` · **Size:** medium
**Created:** 2026-12-26 11:37:11 EST · **Closed:** 2026-12-27 20:47:24 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

commands: start the follow-up agent of a watched command lost to a restart and tell it the result is unknown, without ever committing on an unknown result.

## Notes

[2026-12-28T01:39:52Z · sase-252.1.6] PROPOSED FOLLOW-UP: A monitor policy loses its own next step to --next — with both -P and --next, docs/reference/automation/monitors.md says that an explicit branch overrides the shared --next, but launch_followup_agent (src/sase/monitor/followup.py) reads the next action from the start intent first, which holds the shared one. Reproduced on settlement of a failed command: the prompt had the shared step and not the one of the failed branch. This phase only fixed it for commands that a restart cut off (next_action_override).

[2026-12-28T01:40:03Z · sase-252.1.6] PROPOSED FOLLOW-UP: "sase monitor list --json" can print lines before its JSON — if the listing settles a monitor, the scratch cleanup prints one {"event": "launch_scratch_cleanup", ...} line per monitor to stdout first, so json.loads fails. Seen in the reboot end-to-end test; the test reads the metadata instead.

[2026-12-28T01:40:11Z · sase-252.1.6] PROPOSED FOLLOW-UP: A plain sleep monitor can lose its follow-up in a reboot — if its proc is settled after the boot but before the deadline of the sleep, it becomes lost and nobody continues it. The plan keeps the behavior of plain sleeps, so this phase left it alone: the restart record says plain_sleep, and the user can run "sase monitor resume". The promise table has no row for it.

[2026-12-28T01:40:19Z · sase-252.1.6] HANDOFF for pause, reboot, proof and land. The restart record now has watched commands as well. A row with how=hand_over is one: due_agents returns it, sase.reboot.handover starts it, and sase.reboot.returns has the steps that it shares with replay. Commands never start in settlement. A monitor that a restart cut off settles as lost with monitor_termination_reason=reboot, and monitor_after_restart says who starts its follow-up: "recovery" (the workspace stays pinned until then) or "person". Both go through resume_monitor and its delivery receipts. sase.monitor.restart_loss tells the whole story. In sase-core, a frozen outcome policy has a new branch "restarted", and ContinuationOutcomePolicyWire.lost is optional now, so SASE can tell a policy that names lost. sase reboot resume NAME should run hand_over_command for a held command, or name sase monitor resume. The skill source changed, so the land agent has to deploy it.

[2026-12-28T01:41:08Z · sase-252.1.6] Verified: sase tool run check passed in sase (f243946bbc8de43a3dbc1ed5b8436e01: exit 0, every lint gate, the docs build and the full test suite) and in sase-core (fc841ec85c265bfb1bd13c56d2d35cb0).

End to end (tests/fakey/test_reboot_e2e.py, after a shutdown and after a power cut): real agents left commands to real monitors with sase monitor start, all processes were taken down, and the real service host and jobs ran. The command with a follow-up got one agent, in its own workspace, although two recovery jobs ran at once beside all cleanup jobs. It waited until the provider was there, and its prompt has the restart, the unknown result and the saved output. The command without a follow-up was listed for the user. The model is scripted and the restart is simulated. No machine was rebooted.

tests/test_reboot_commands.py and tests/monitor/test_monitor_restart_loss.py cover: no follow-up, a prepared completion with either acceptance (host completion is never entered), a policy with its own lost branch beside --next, one that wants nobody and one without that branch, a damaged policy, a plain sleep, a stop saved just before the restart (also on a real proc), a hijack, an interrupt, a canceled bead, a repeated restart, recovery switched off before and midway, a second run, three runs at once, and a recovery that dies at each of 5 steps with and without another boot. A launch that leaves no trace is locked out, and the command in the summary then really starts another agent.

An earlier check of this turn (c7d0b82b05b520bc58ce3d0579ac406e) also hit the tracked flake sase-1ry. epic-symbols is clean. The skill was not deployed.

[2026-12-28T01:47:24Z · sase-252.1.6] Closed by explicit `sase stitch create -B close` after create_commit landed 1d09173311 ("feat(reboot): hand a command that a restart cut off to its follow-up agent"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.6` if more work remains.

## Dependencies

- **Depends on:** [sase-252.1.5](sase-252.1.5.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.8](sase-252.1.8.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md) | [sase-252.1.6](sase-252.1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@7fa3c43`](https://github.com/sase-org/sase-core/commit/7fa3c43f6e1b0d6b8d9ce4fc828ca7fc998e3e03) | feat(continuation): say what follows a command that a restart cut off | [sase-252.1.6](sase-252.1.6.md) | 2026-12-27 20:42:47 EST |
| sase | [`1d09173`](https://github.com/sase-org/sase/commit/1d091733117e937de39a47a6c27fbeff5ff1dc8b) | feat(reboot): hand a command that a restart cut off to its follow-up agent | [sase-252.1.6](sase-252.1.6.md) | 2026-12-27 20:45:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 1 |
| read-by | [agent:sase-252.1.6][2] | Check for changes before closing | 2 |
| read-by | [agent:sase-252.1.7.1.land][3] | Its command hand-over code has the race found while landing sase-252.1.7.1 | 1 |
| read-by | [agent:sase-252.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
