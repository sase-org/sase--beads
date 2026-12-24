# Bead: sase-249.1.2 — Start nothing new for a canceled bead

[Bead Pages](../README.md) / [sase-249.1](sase-249.1.md) / sase-249.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-249.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-249.plan.md) · **Assignee:** `sase-249.1.2` · **Size:** medium
**Created:** 2026-12-23 19:14:00 EST · **Closed:** 2026-12-24 01:56:39 EST
**Plan:** [202612/canceled\_bead\_stops\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

## Description

guard: ask the core rule before every automatic start, behind a config field that stays off until the stop is wired up.

## Notes

[2026-12-24T06:55:18Z · sase-249.1.2] EVERY AUTOMATIC START, AND WHERE IT ASKS (found by searching for callers of the spawn, follow-up, in-process and provider-invoke primitives; tests/test_agent_hijack_chaos.py keeps an inventory of the successor primitives):

From the plan's table:
- Spawned agents: `spawn_agent_subprocess`, beside the hijack check. Every detached launch ends here.
- Monitor and gate follow-ups: `launch_followup_agent` and `launch_gate_followup_agent` ask first, and `launch_turn_followup` re-raises a refusal instead of trying another workspace.
- Staged handoffs: `dispatch_completed_staged_handoff`, before the adopter and on a refusal inside it; `already_adopted_dispatch` before it restores a successor.
- In-process successors: `continue_as_inprocess_successor`.
- Retries: before the wait, after the wait, before the fallback model, and in the spawned retry.
- Released waits and the runner queue: `_admit_and_launch`, before queueing and again after the slot is granted.
- Launch admission: a unit with `%id(bead=X)` is canceled if X was canceled after the plan was admitted.
- Auto-restart: `apply_skip_rules`. Escalation: strand reservation, reserved strand and non-strand incidents.
- `epic_rearm`: an epic below a canceled bead counts as closed. `epic_liveness`: skipped, and its execution guard refuses.
- Epic launches: before anything is archived and again right before the epic is created. A cancel during the launch rolls the epic back.
- The extra "read this change" turn: `settle_bead_changes`.

Found while searching, not in the table:
- Detached delivery and reconciliation of a dead runner's staged handoff: `recover_staged_handoff`, `recovery_delivery_refusal`.
- Automatic monitor delivery recovery: `reconcile_terminal_delivery`.
- Direct plan approval (`sase plan approve`): its fallback ladder now stops at a refusal.

Not guarded, on purpose:
- Finalizer turns (missing declaration, commit conflict repair). They finish work, and the plan lets a finishing agent finish.
- Mentors, CRS, fix-hook and summarize runs, chop proposals. They belong to a Patch or a schedule, not to a bead.
- A person's `sase run`, `sase bead work`, restart, `sase monitor resume`, `sase agent readopt` and hijack Continue. These record the cancel as known, so the agent runs.

[2026-12-24T06:55:29Z · sase-249.1.2] CONTRACT FOR LATER PHASES (stop, wire, bob):

`sase.agent.bead_cancel` is the one place that asks the core rule:
- `canceled_start(artifacts_dir)`: may this turn be continued? `canceled_work(project, bead_id)`: may anything start for this bead? Both return `CanceledBead` (`.reason` names the bead) or None, and both are None while `bead.cancel.stops_agents` is off or the store is unreadable.
- `refuse_canceled_start` raises `BeadCanceledError`. It and `HijackLatchedError` share the base `StartRefusedError` (`sase.agent.start_refusal`); fallback code must re-raise the base.
- `accept_canceled_bead(artifacts_dir)` is for a person who continues a turn after a cancel. It does nothing for agents and jobs.

How a refused start looks:
- Agent turn: `done.json` has `outcome: "stopped"` and `stop_reason`, never `error`. It shows as STOPPED, sends no notification, and is not restarted or escalated.
- Monitor or gate: `*_followup_outcome: "suppressed"` with `*_followup_canceled_reason`.
- A staged handoff is dropped the way a user kill drops one. A staged monitor that never ran ends as `stopped`.
- Unsaved work: a turn refused after it ran goes through the shared workspace retention policy, so a dirty workspace is kept and Bryan is told; a clean one is released. `stop` can snapshot instead.
- Approved epic: `sase bead work PLAN` prints "Epic not launched: ..." and exits 0. JSON has `launched: false, launch_state: "canceled"`. The launch monitor ends as CANCELED.

Changed from the `facts` contract:
- `launch_close_events` and `assigned_launch_bead_fields` need `deliberate=`. A launch by hand on a bead that is still open under a canceled one now records that cancel; before, the guard would have refused it. Launches by SASE still record nothing there.
- `sase bead work` reads the close events when it starts, so a cancel that lands during the launch stops it.

Known limits, left to the `stop` job:
- An older swarm member that recorded neither a launch bead nor a `bead_id` is not matched through its clan here.
- A cancel in the few seconds between submitting a strand-escalation process (or dispatching an admission unit) and that agent's boot counts as known to it.
- `sase gate answer --resume` after a cancel stays refused, even for a person. Launch the bead again instead.

[2026-12-24T06:55:36Z · sase-249.1.2] PROPOSED FOLLOW-UP: An unknown bead ID makes bead_cancel_facts read every event stream — 4.4 s on the sase store against about 60 ms for a known bead. The guard now asks before each start, so a turn whose bead was removed or renumbered pays that every time. A missing bead could return early in sase-core.

[2026-12-24T06:56:32Z · sase-249.1.2] PROPOSED FOLLOW-UP: `sase tool run check` cannot go green on athena right now, and none of it comes from this phase. Three tests in tests/core/test_disk_footprint_inventory.py fail the same way on the clean base d81b3cf652 (already tracked by sase-22r). tests/tool/test_admission_processes.py::test_limit_two_with_four_runs_never_overlaps_more_than_two failed once in the full run and passed alone twice (triage names sase-1vw).

[2026-12-24T06:56:39Z · sase-249.1.2] Every automatic start in the plan's table, plus the ones found while searching, now asks the core cancel rule first. It is behind bead.cancel.stops_agents, which stays false until wire turns it on. A refused start ends as stopped with the bead named, and causes no retry, escalation, fallback workspace or failure notice. An unreadable store allows the start.

Verified: 62 new tests cover each table row, the unreadable store, the setting turned off, an epic's waiting agents staying down, and launches made by hand after the cancel. Final sase tool run check: every lint stage passed and 70091 tests passed. 4 failed, none from this phase: 3 disk-footprint tests fail the same way on the clean base (sase-22r), and 1 timing test passed alone twice. Not tried against a live agent; the setting is off, so that belongs to wire.

## Dependencies

- **Depends on:** [sase-249.1.1](sase-249.1.1.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-249.1.3](sase-249.1.3.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.2/README.md) | [sase-249.1.2](sase-249.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f13ceb0`](https://github.com/sase-org/sase/commit/f13ceb0560eb29908d510bcd111e7729fd441f3a) | feat(bead): start nothing new for a canceled bead | [sase-249.1.2](sase-249.1.2.md) | 2026-12-24 03:43:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.1][1] | See the consumer of facts phase | 1 |
| read-by | [agent:sase-249.1.2][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-249.1.3.1.1][3] | Need the notes section of sibling phases for binding and guard details | 2 |
| read-by | [agent:sase-249.1.3.1.3][4] | Read note 2: the dispatch-to-boot race this phase closes | 1 |
| read-by | [agent:sase-249.1.4][5] | Need notes that govern the wire phase | 1 |
| read-by | [agent:sase-249.1.5][6] | Read the start guard contract | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.4/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md

<!-- sase:referenced-by:end -->
