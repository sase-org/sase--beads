# Bead: sase-1bi — Monitor agent-scan never carries tool\_run\_id: sase-core scan wire lacks monitor\_tool\_run\_id, so monitor list/show and ACE lose the owned ToolRun

[Bead Pages](../README.md) / sase-1bi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.2t.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2t.cld/README.md) · **Size:** medium
**Created:** 2026-09-27 17:09:52 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17p][1] | sase-17p.3 added monitor_tool_run_id on the Python side only; the Rust scan projection was never extended |
| related | [bead:sase-189][2] | A ToolRun-opening notification/TUI surface needs the monitor-to-run link this bug drops |
| related | [bead:sase-1dj][3] | Monitor agent-scan wires lack monitor_tool_run_id; a joined monitor's ⚒ chip may depend on that fix |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17p/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-189/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1dj/README.md

<!-- sase:links:end -->

## Description

Found while researching `sase tool` TUI integration (research:202609/sase_tool_tui_integration_ux__cld.md).

Every monitor read through the agent-scan path reports `tool_run_id: null`, although monitor start
reserves a ToolRun and records it. On athena, `sase monitor list -a -j` has 1,599 rows and 0 with
`tool_run_id`, while the ledger recorded 223 monitor-owned runs in the last 7 days.
`sase monitor show srnrtrezmx4p` (command `sase tool run check`, owner of ToolRun
`04349ecf5cd448d68bc1f9eacfc4488e`) prints no "Tool run" row.

Root cause (verified in both repos):
- sase `src/sase/monitor/start.py:411` writes `monitor_tool_run_id` into the monitor's agent_meta.json.
- sase `src/sase/core/agent_scan_wire_agent_session_turn.py:52,167` has a `tool_run_id` slot mapped
  from `monitor_tool_run_id`, and `src/sase/monitor/models.py:298-300` reads it from the scan result.
- sase-core `crates/sase_core/src/agent_scan/wire.rs` (`AgentSessionTurnMonitorWire`, ~line 857) has no
  `tool_run_id` field, and `crates/sase_core/src/agent_scan/scanner.rs:1526-1540` builds the monitor
  wire without reading `monitor_tool_run_id`. The key was added only on the Python side by
  sase-17p.3 (7f450e0112), so it has never round-tripped.

Fix: add `tool_run_id: Option<String>` to the Rust monitor wire and scanner projection (plus
parity tests), move sase's `sase-core-revision.txt` pin, and cover it with a sase test that scans
a monitor with `monitor_tool_run_id` in meta. The ACE TUI side
(`ace/tui/models/_loaders/_meta_enrichment_monitor.py` has no parameter for it) is a separate
consumer and can follow.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_scan/scanner.rs:1526-1540 + wire.rs AgentSessionTurnMonitorWire; sase src/sase/monitor/models.py:298-300`

sase monitor list -a -j | count rows with tool_run_id (0 of 1599 on athena); sase monitor show srnrtrezmx4p shows no Tool run row though agent_meta.json has monitor_tool_run_id=04349ecf5cd448d68bc1f9eacfc4488e

Monitor-owned ToolRuns (223 in 7 days) are unreachable from monitor list/show JSON and human output, and no TUI surface can show a monitor's run, stages, or verdict.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bi: Monitor agent-scan never carries tool_run_id: sase-core scan wire lacks monitor_tool_run_id, so monitor list/show and ACE lose the owned ToolRun [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2t.cld][1] | Verify status and links after creating the scan-gap bug | 1 |
| read-by | [agent:research.2t.final][2] | Check status of epics that gate or overlap sase tool TUI surfaces (E5) for the consolidated research sequencing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2t.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2t.final/README.md

<!-- sase:referenced-by:end -->
