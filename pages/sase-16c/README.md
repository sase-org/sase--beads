# Bead: sase-16c — Epic phase agents inherit the live epic-launch monitor's SASE\_MONITOR\_ID, so their sase tool runs record as monitor-owned with no compact output or retained logs

[Bead Pages](../README.md) / sase-16c

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.28.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.28.cld/README.md) · **Size:** medium
**Created:** 2026-09-22 11:14:31 EDT · **Closed:** 2026-09-22 20:00:18 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16a][1] | Both are ToolRun ownership-boundary defects in the same executor (sase.tool.ownership / executor_process); fixes should land together before monitors wrap commands by default |
| related | [bead:sase-16b][2] | Both are ToolRun ownership-boundary defects in the same executor (sase.tool.ownership / executor_process); fixes should land together before monitors wrap commands by default |
| related | [bead:sase-16d][3] | Same ToolRun owner-mode path; land alongside before default monitor wrapping |
| related | [bead:sase-19g][4] | Same class of defect: a child process inherits the launching agent/monitor's SASE_* environment (there SASE_MONITOR_ID) and behaves as if it were that owner |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16a/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16b/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16d/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19g/README.md

<!-- sase:links:end -->

## Description

An agent launched by a monitored command, such as an epic launch (`sase bead work <plan>` runs
as a monitor), inherits that monitor's `SASE_MONITOR_ID` / `SASE_MONITOR_ARTIFACTS_DIR`.
`sase.tool.ownership.resolve_ownership` treats the id as stale only after the monitor has
settled (`done.json`). While the epic-launch monitor is still running, which is the whole
life of its phase agents, every `sase tool run` by a phase agent is recorded as
**monitor-owned**. It gets `owns_output=False`, so the agent gets no compact output (full
passthrough into its context), no stdout/stderr is retained (`sase tool show RUN -l` has
nothing to replay), and the run is attributed to an owner that never captured its output.

Evidence from athena's ledger (2026-09-22): 4 `check` runs by agent `sase-135.7` have
`owner_kind=monitor`, `owner_id=136v0dbr3pv1`. That is `0nm--mon`, the monitor running
`sase bead work .../tool_e1_named_tools.md`. Their `logs` contain only an `events_path`, with
no stdout/stderr paths.

Root cause: the agent-spawn env boundary scrubs `SASE_AGENT*` (`scrub_agent_identity_env`),
but not executor-ownership variables (`SASE_MONITOR_ID`, `SASE_MONITOR_ARTIFACTS_DIR`,
`SASE_PROC_*`, `SASE_TOOL_RUN_ID`, `SASE_TOOL_RUN_EVENTS`). An agent is a new ownership root:
nothing its own shell runs is captured by the ancestor monitor. The same leak would make any
agent launched inside a `sase tool run` record its runs as children of that ancestor run
(`_parent_exists` checks existence, not liveness).

Fix direction: scrub executor-ownership variables at agent launch (the epic launcher reads
`SASE_MONITOR_ARTIFACTS_DIR` in its own process, not in the agents it spawns; verify). Belt
and braces: in `resolve_ownership`, ignore a monitor/proc id when `SASE_AGENT` is set, because
monitor/proc supervisors scrub `SASE_AGENT*`, so the two can only coexist through an agent
launch.

Found while researching `sase tool` enforcement and monitor wrapping
(research:202609/sase_tool_guard_and_monitor_wrap__cld.md).

---

\## Bug

- **Location:** `src/sase/tool/ownership.py::resolve_ownership; agent-launch env boundary (src/sase/agent/env_hygiene.py scrub_agent_identity_env callers)`

\```bash
sase tool runs -a -A sase-135.7 -j | jq '.runs[] | {run_id, owner_kind, owner_id, logs}'
sase monitor list -a -j | jq '.monitors[] | select(.monitor_id=="136v0dbr3pv1") | {member_agent_name, command}'
\```

Live repro: approve an epic, and in a phase agent run `sase tool run check`. The output streams
in full rather than compact, `sase tool show RUN -j` reports `owner_kind: monitor` with the
epic-launch monitor id, and `sase tool show RUN -l` has no retained output.


Every epic phase agent, the heaviest users of `sase tool run check`, silently loses compact
output (a large context cost per check) and retained logs, and its runs are misattributed. It
also blocks the proposed recipe guard and monitor wrapping: an inherited ownership or parent
variable would silently satisfy or distort both for every descendant agent.

## Notes

[2026-09-23T00:00:18Z · sase-16h.land] Fixed by epic sase-16h phase ownership-roots (b33732a41, sase-16h.1): scrub_executor_ownership_env drops SASE_TOOL_*/SASE_MONITOR_*/SASE_PROC_* at launch_spawn, launch_admission_coordinator, and launch_condition_runtime, and resolve_ownership ignores inherited monitor/proc/parent-run ids whenever SASE_AGENT is set. Live evidence from the sase-16h land agent (itself launched by the epic launch monitor): sase tool run check run 595ae05ab7d0fd63c3226bf1dfd6b0dd recorded agent=sase-16h.land with owner_kind=None and no parent, printed compact stage output, retained stdout/stderr/events logs, and sase tool show 595ae05a... -l replays them. tests/tool/test_ownership_roots.py (incl. test_phase_agent_run_is_compact_with_replayable_logs) passes.

## References

- research:202609/sase\_tool\_guard\_and\_monitor\_wrap\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["sase-16c: Epic phase agents inherit the live epic-launch monitor's SASE_MONITOR_ID, so their sase tool runs record as monitor-owned with no compact output or retained logs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.28.final][1] | Verify the prerequisite bugs cld filed for monitor wrapping and enforcement | 1 |
| read-by | [agent:sase-16h.land][2] | Confirm the land close of the epic-linked defect bead | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.28.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md

<!-- sase:referenced-by:end -->
