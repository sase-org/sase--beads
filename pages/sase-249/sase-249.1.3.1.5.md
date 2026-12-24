# Bead: sase-249.1.3.1.5 — Cancel pending gates and stop exact monitors

[Bead Pages](../README.md) / [sase-249.1.3.1](sase-249.1.3.1.md) / sase-249.1.3.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.md) · **Assignee:** `sase-249.1.3.1.5` · **Size:** medium
**Created:** 2026-12-24 03:56:25 EST · **Closed:** 2026-12-24 09:09:12 EST
**Plan:** [202612/stop\_canceled\_bead\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/stop_canceled_bead_agents.md)

## Description

members: apply the gate and monitor APIs to exact turns, preserve inherited work and defer accepted answers and epic launches. Verify suppression of follow-ups, identity changes and settlement races.

## Notes

[2026-12-24T14:08:19Z · sase-249.1.3.1.5] CONTRACT FOR LATER PHASES (reconcile): how to stop a gate or monitor

`sase.agent.bead_stop.stop_member(target)` takes a target from `find_targets` whose `turn.identity` has a `gate_id` or `monitor_id`, and returns a `MemberStop`. It does the whole order from the preserve contract itself (hold and save, look again, stop, verify, save the last changes, release), so call neither prepare_save nor finish_save around it. It raises ValueError for an ordinary agent turn. It never raises otherwise.

`status`:
- `stopped`: over because of the cancel, and its work is saved.
- `ended`: over in another way first, and its work is saved.
- `finishing`: left to finish. An accepted gate answer, a commit that the host already started for a monitor, or an epic launch. Look again later.
- `left_alone`: the cancel no longer covers it (reopened, hijacked, relaunched).
- `pending`: not proven stopped, or its work is not safe yet. `reason` says why, `survivor_pids` what still runs. Call it again later.
`save` is the SaveResult once its work was looked at. A workspace kept because something could not be saved is still `stopped`, with `save.errors` and `save.retained_workspace`.

It can be repeated, also after a crash or a reopen: a hold that an earlier call left is then finished or taken back. Also call it for a gate or monitor in state `cleanup`; it finishes that one.

Time: it waits for a monitor to stop, normally a second or two, but up to about half a minute for one that hangs. It takes no deadline. It holds no lane lock, so different targets can run side by side.

What the report shows now:
- An epic launch without a session of its own (the leased process fallback) is listed as `epic_launch` / `finishing` with key `proc:<proc id>`. `find_targets(...).epic_launches` has them. Nothing may interrupt one. Once it is over, the epic's agents show up through the bead's children.
- A monitor whose commit the host already started shows as `finishing`.
- A gate whose accepted command failed, or lost its process, counts as `running` again, because it can still be canceled. It used to look as if it were finishing for good.
- Gates and monitors that were stopped show as `stopped` with the reason "bead <id> was canceled".

Shared pieces: `canceled_bead_reason(bead_id)` in `sase.agent.bead_cancel` is the wording that `names_canceled_bead` looks for. `sase.monitor.exact_stop.stop_current_monitor(record)` is what this and the note interrupt both use. `sase.monitor.leftovers` finds and ends what a command left running in its process group.

Known limits:
- A gate whose creator still runs stays `pending` until the creator is over, because the creator is never signalled. The gate itself is canceled at once.
- A child of a monitor's command that moved to a process group of its own is not killed. It keeps the workspace held until it exits.
- A monitor from before launch beads were recorded that also had a bead-note interrupt pending can still start its follow-up. That agent is a member of the same clan, so the next look finds it.

[2026-12-24T14:09:05Z · sase-249.1.3.1.5] PROPOSED FOLLOW-UP: an ordinary `sase monitor stop` can leave part of the command running — the supervisor waits only for the process it started, so a child that ignores SIGTERM lives on and can still write to a workspace that was already released. tests/monitor/test_monitor_interrupt.py::test_an_ordinary_stop_still_starts_nothing records this as "the known gap". Only a bead-note interrupt and, now, a canceled bead clear the rest of the process group. `sase.monitor.leftovers.end_leftovers` does it and could be called from the ordinary stop too. Exists on the base a1c6dd9a2e.

[2026-12-24T14:09:12Z · sase-249.1.3.1.5] Built stop_member in sase.agent.bead_stop, which stops the pending gate or the monitor of a canceled bead, saves its unfinished work around that and starts no follow-up. Accepted gate answers, commits the host already started and epic launches are left to finish, and an epic launch that runs as a plain process is now listed as outstanding (see the contract note). Verified: 43 new tests with real supervisors, processes, Git repositories, gate bundles, claim files and core verdicts cover pending, creating, accepted, answered and failed gates, running, staged, hung, replaced and recycled monitors, a blocked stop, a surviving child, a joined run, epic launches, dirty carried work, reopening, crashes that are then repeated, and turns from before launch beads. Breaking 14 safeguards one at a time made a test fail each time. Final sase tool run check e198ded55810c3deb0da63009b1f515f passed completely. Not tried with a live agent: bead.cancel.stops_agents is still off, and nothing calls stop_member yet.

## Dependencies

- **Depends on:** [sase-249.1.3.1.1](sase-249.1.3.1.1.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [sase-249.1.3.1.2](sase-249.1.3.1.2.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.6](sase-249.1.3.1.6.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.3.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.5/README.md) | [sase-249.1.3.1.5](sase-249.1.3.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fca90e5`](https://github.com/sase-org/sase/commit/fca90e5a91182f68ee6e568ceb26883f3c76cff1) | feat(bead): stop the gates and monitors of a canceled bead | [sase-249.1.3.1.5](sase-249.1.3.1.5.md) | 2026-12-24 09:10:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.3.1.4][1] | Check what the parallel members phase owns | 1 |
| read-by | [agent:sase-249.1.3.1.5][2] | Check for changes before closing | 2 |
| read-by | [agent:sase-249.1.3.1.6][3] | Need sibling phase result for reconcile | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.6/README.md

<!-- sase:referenced-by:end -->
