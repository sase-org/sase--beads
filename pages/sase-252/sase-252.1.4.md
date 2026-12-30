# Bead: sase-252.1.4 — A shutdown stops erasing the evidence

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.4` · **Size:** medium
**Created:** 2026-12-26 11:37:11 EST · **Closed:** 2026-12-26 16:46:57 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

records: when an agent or watched command is told to exit and nobody asked for it, leave its record in place so the next boot can tell it was cut off.

## Notes

[2026-12-26T21:46:30Z · sase-252.1.4] HANDOFF for waiters, pause and commands. Agents: sase.agent.cut_off holds the shared facts. A runner that is signalled with no stop request keeps waiting.json, ready.json, its workspace claim and its bead claim, writes no done.json or stopped_at, and drops a note in ~/.sase/axe/cut_off_runs/. The runner queue counts too (run_agent_wait_slots.py), and an agent whose turn already has done.json finishes as usual. stale_running_cleanup settles noted runs 30 seconds after the signal (sase.core.cut_off.CUT_OFF_GRACE_SECONDS), because the sweep can still run while the machine goes down. dead_claim_action() decides: same boot is killed/external; an earlier boot with run_started_at is settled as before (pause should change this); an earlier boot without run_started_at is left alone, and its claim is kept until workspace.held_claim_ttl_days. waiters should replace that last rule with "recovery has looked at it". The agent list no longer frees those claims either. NOT covered: the bead_claim_checks job still releases the bead claim of a dead waiter soon after boot, so waiters has to protect it or claim it again. Commands: the supervisor leaves the proc row active and writes termination intent "cut-off"; after a restart the row settles as lost with reason reboot.

[2026-12-26T21:46:37Z · sase-252.1.4] PROPOSED FOLLOW-UP: tests/monitor/test_monitor_tool_handoff.py::test_output_option_keeps_e15 races with its own command — it expects "stopped", but the refused "sase tool run -q check" exits with code 2 by itself after about 0.5 seconds on an idle host. If that comes before stop_monitor, the monitor ends as "failed". Failed once in tool run check on a loaded host, passed on every rerun. The supervisor change of this phase is not involved: the row was already settling with its own exit code before any stop.

[2026-12-26T21:46:43Z · sase-252.1.4] PROPOSED FOLLOW-UP: a shutdown can mark a joined ToolRun as stopped on request — sase/tool/join_worker.py answers any SIGTERM by asking the owner of the joined run to stop, so after a restart that run can read as stop_requested although nobody asked. Found by reading the code, not reproduced. The monitor itself is not affected.

[2026-12-26T21:46:57Z · sase-252.1.4] When an agent or a watched command is told to exit and nobody asked for it, its records and claims now stay as they are, so the next boot can tell it was cut off. If the machine stays up, the stale-running sweep records the agent as killed from outside and frees its workspace, about 30 seconds after the signal. The "lost to a reboot" notice now names sase monitor show in both places that build it. Verified with real signals to real runners (waiting, lean waiter, queued, working), to real supervisors and to a real monitor, each with and without a recorded request: tests/test_runner_cut_off.py, tests/test_procs_supervisor_cut_off.py, tests/monitor/test_monitor_cut_off.py, tests/test_stale_running_cut_off.py. The epic_rearm scan finds a cut-off waiter after a simulated next boot and does not find a stopped one; no real reboot was tried. sase tool run check 5cc20023b70d02bdd85f1933ccfb8402: every lint stage passed and 71019 tests passed; it exited 1 on two tests that are tracked flakes with the same signature (sase-1up, sase-1vw), and both files passed three reruns on the same tree.

## Dependencies

- **Depends on:** [sase-252.1.1](sase-252.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5](sase-252.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.4/README.md) | [sase-252.1.4](sase-252.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6e73fa5`](https://github.com/sase-org/sase/commit/6e73fa58e3f7529df5d207499969b6235dfc868b) | feat(agent): keep the records of agents that a shutdown cuts off | [sase-252.1.4](sase-252.1.4.md) | 2026-12-26 16:49:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 1 |
| read-by | [agent:sase-252.1.4][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-252.1.6][3] | Earlier phase notes: what commands phase inherits | 1 |
| read-by | [agent:sase-252.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
