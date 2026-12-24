# Bead: sase-249.1.1 — Know which agents a cancel covers

[Bead Pages](../README.md) / [sase-249.1](sase-249.1.md) / sase-249.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-249.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-249.plan.md) · **Assignee:** `sase-249.1.1` · **Size:** medium
**Created:** 2026-12-23 19:14:00 EST · **Closed:** 2026-12-23 22:13:09 EST
**Plan:** [202612/canceled\_bead\_stops\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

## Description

facts: record the launch bead on every agent, store the keep-agents choice on the close event, and add the sase-core rule that names the agents a cancel stops.

## Notes

[2026-12-24T03:12:43Z · sase-249.1.1] CONTRACT FOR LATER PHASES (guard, stop, wire, bob):

Core bindings (`sase-core` `bead/cancel`):
- `bead_cancel_facts(beads_dir, bead_ids)`: how each bead and all its ancestors are closed. Full IDs only; unknown beads are left out; reads only the lineage's streams. An unreadable store raises `ValueError`.
- `bead_cancel_verdicts({"beads": <facts>, "agents": [...]})`: one verdict per agent, in order: `stop`, `let_finish`, `leave_alone` (with `reason`: `hijacked`, `settled`, `keep_agents`, `launched_after_cancel`, `not_canceled_by_person`) or `not_covered`. Also names the bead, the canceled bead and its close event. Pass the artifacts directory as `key`, plus `launch_bead_id`, `launch_bead_close_event`, `bead_id`, `epic_bead_id`, `agent_clan`, `agent_clan_generation`, `hijacked`, `settled`, `turn_phase`, `finalizer_phase`.
- `bead_launch_close_events(beads_dir, bead_ids)`: the event a launch records.

Python: `sase.agent.launch_bead` owns the two `agent_meta.json` fields and their environment variables. `BeadProject.close(..., keep_agents=True)` saves the flag on every close event in the batch, swept descendants included. The index finds agents with `candidate_filter={"kind": "equals", "field": "launch_bead", "value": <id>}`.

Choices the plan left open:
- `launch_bead_close_event` is the OUTERMOST closed bead's event in the launch bead's ancestry, and only when the launch bead is itself closed. Recording only the bead's own event would stop a deliberate relaunch of a phase whose epic was canceled with it. A bead still open under a canceled ancestor records nothing, so that cancel still covers it.
- An agent bound with `%id(bead=X)` outside `sase bead work` also records X as its launch bead.
- With no launch bead the rule uses the turn's own `bead_id`, then its clan's bead. So `sase bob claim`, which only sets `bead_id`, is already covered.
- The clan fallback needs the clan's settled members in `agents` too, because the member that names the bead may have ended. It ignores clans whose bead-holding member already records a launch bead.
- `sase agent restart` and a hijack start-over by a person take the bead as it is now, so they are allowed after a cancel. Automatic restarts keep the old value and stay covered.
- A close through `sase bead update` counts as well, including changing a finished bead to canceled.

[2026-12-24T03:12:50Z · sase-249.1.1] PROPOSED FOLLOW-UP: Editing and relaunching a research-swarm member under its own name drops its launch bead — kill-and-edit in the TUI, or any `%id(!name, clan=…)` prompt, relaunches through `plan_force_reuse_launch`, which carries a bead only when the prompt names one. Most swarm members do not, so canceling the bead would leave the edited member running. Restarts, retries, hijack recovery and `sase bead work` relaunches are not affected.

[2026-12-24T03:13:09Z · sase-249.1.1] Verified: the full sase gate passes on the final tree (sase tool run check 3b927d941d6d6dcb8ae86a7acb6e4e50, every lint stage plus the full test lane), and so does the sase-core gate (b9c3f04ea09e4ea9814832affa93f3fa). New tests cover: launch-bead recording for every swarm member, task worker, phase and land agent; its carry-over to in-process and spawned follow-ups, monitors, gates, retries, restarts, hijack start-overs and standalone coders; and no inheritance by unrelated launches. Core tests cover each close origin, a reopened bead, a launch after the cancel, keep_agents, a canceled ancestor, the clan fallback, a hijacked agent and look-alike names. Also checked that the released core installed on this machine loads a store whose close has keep_agents.

## Dependencies

- **Blocks:** [sase-249.1.2](sase-249.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-249.1.3](sase-249.1.3.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.1/README.md) | [sase-249.1.1](sase-249.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d40e565`](https://github.com/sase-org/sase-core/commit/d40e5658822caef9177fd6b6c9be37d7f7919b33) | feat(bead): decide which agents a canceled bead stops | [sase-249.1.1](sase-249.1.1.md) | 2026-12-23 22:14:18 EST |
| sase | [`d81b3cf`](https://github.com/sase-org/sase/commit/d81b3cf6525da1e3a516382f30e073e0423c2361) | feat(bead): record the bead each agent was launched for | [sase-249.1.1](sase-249.1.1.md) | 2026-12-23 22:15:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.1][1] | Confirm notes and check for changes before closing | 2 |
| read-by | [agent:sase-249.1.2][2] | Read the core rule API that landed | 2 |
| read-by | [agent:sase-249.1.3.1.1][3] | Need notes from sibling phases that this one builds on | 2 |
| read-by | [agent:sase-249.1.4][4] | Need notes that govern the wire phase | 1 |
| read-by | [agent:sase-249.1.5][5] | Read the launch bead facts contract for sase bob claim | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md

<!-- sase:referenced-by:end -->
