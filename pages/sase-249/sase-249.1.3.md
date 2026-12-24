# Bead: sase-249.1.3 — Stop the agents and save their work

[Bead Pages](../README.md) / [sase-249.1](sase-249.1.md) / sase-249.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-249.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-249.plan.md) · **Assignee:** `sase-249.1.3` · **Size:** large
**Created:** 2026-12-23 19:14:01 EST · **Closed:** 2026-12-24 14:31:29 EST
**Plan:** [202612/canceled\_bead\_stops\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

## Description

stop: build the engine that stops each covered agent according to its state, saves unfinished work, proves the process is dead and repeats until nothing is left.

## Notes

[2026-12-24T18:24:51Z · sase-249.1.3.1.land] CONTRACT FOR wire (sase-249.1.4) AND bob (sase-249.1.5, sase-249.1.6), checked on 7ea9854cdf by sase-249.1.3.1.land. The full text is note 1 on sase-249.1.3.1.6.

    from sase.agent.bead_stop import inspect_bead_agents, stop_bead_agents

    report = stop_bead_agents(project, [bead_id], deadline=time.monotonic() + 15)
    if report.disabled: ...        # bead.cancel.stops_agents is off, nothing was looked at
    elif report.remaining: ...     # call it again later
    else: ...                      # all clear

- `inspect_bead_agents(project, bead_ids, *, beads_dir=None)` only looks. `stop_bead_agents(project, bead_ids, *, deadline=None, max_workers=8, beads_dir=None)` acts and returns the same `BeadAgentsReport`.
- `project` is the project's directory name and `bead_ids` are full IDs. Pass `beads_dir` to read the store you just wrote.
- Ask `disabled` first: a disabled report also has `remaining=True`.
- Agents by outcome: `stopped`, `left_to_finish`, `still_running`, `left_alone`. Each has `reason`, `survivor_pids`, `saved`, `save_errors`, `retained_workspace` and `commits`. `elsewhere` lists agents on other machines, which do not count as remaining.
- Use `newly_stopped` for "7 stopped"; a repeated call does not count them again. `late_beads`, `closed_beads` and `cut_short` say what happened to epics created too late and why a call ended early.

**For wire**
- Call it for a reopened bead too, or a workspace that an interrupted stop holds stays taken until the next call for that project.
- Use no deadline in the scheduled job: closing late epics needs 20 s.
- Runners started before 6dc3dd8bca lack the new finish record. Let them end before the setting is turned on.
- The engine has not been tried with a live agent, because the setting is off. Its tests use real processes, Git repositories and core verdicts.

[2026-12-24T19:33:22Z · sase-249.1.3.1.land--1] Closed together with sase-249.1.3.1. Checked on f36653c33e by sase-249.1.3.1.land: the stop engine this phase asked for is on master, its tests pass (559 in the epic's set), and the TUI import budget it broke is repaired. The contract in note 1 still holds for sase-249.1.4, sase-249.1.5 and sase-249.1.6. No real agent has been stopped with it yet, because bead.cancel.stops_agents is off until sase-249.1.4 turns it on.

## Dependencies

- **Depends on:** [sase-249.1.1](sase-249.1.1.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [sase-249.1.2](sase-249.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-249.1.4](sase-249.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.md) | [sase-249.1.3](sase-249.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.1][1] | See the consumer of facts phase | 1 |
| read-by | [agent:sase-249.1.3.1.1][2] | Need the notes section of sibling phases for binding and guard details | 2 |
| read-by | [agent:sase-249.1.3.1.2][3] | Parent phase decisions | 1 |
| read-by | [agent:sase-249.1.3.1.5][4] | Need epic decisions and sibling phase results for the members phase | 1 |
| read-by | [agent:sase-249.1.3.1.land--1][5] | Need the parent phase scope, status and close rules before closing it | 1 |
| read-by | [agent:sase-249.1.4][6] | Need earlier phase's results | 1 |
| read-by | [agent:sase-249.1.5][7] | Read the stop engine contract for the bob phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.1.land.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.4/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md

<!-- sase:referenced-by:end -->
