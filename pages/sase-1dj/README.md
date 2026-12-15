# Bead: sase-1dj — Show detached/joined ToolRuns in the TUI: ⚒ chip on joining monitor rows, detached/joined badges in the Runs card and Tools pane

[Bead Pages](../README.md) / sase-1dj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1cx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cx.land/README.md) · **Size:** large
**Created:** 2026-09-30 15:48:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1bi][1] | Monitor agent-scan wires lack monitor_tool_run_id; a joined monitor's ⚒ chip may depend on that fix |
| related | [bead:sase-1c9][2] | Glossary strands describing the ToolRun TUI surfaces (Runs card, chips, Tools tab) this feature extends |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1bi/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1c9/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Surface inline-then-escalate state in the ACE TUI:

- a `⚒` ToolRun chip on the row of a monitor that joined a detached run (the monitor's meta carries `monitor_tool_run_id` plus `monitor_tool_run_joined: true`, set by src/sase/monitor/start.py);
- "detached" and "joined" badges for ToolRuns in the Agents-tab Runs card and the Admin Tools pane, matching the CLI's `sase tool show` lines ("detached by agent X (stopped when that agent's turn ends unless joined)" / "joined by monitor Y at T", rendered in src/sase/tool/_query_shared.py `_format_detached` / `_format_join`).

`sase tool show -j` already carries `starter` and `join` through the core envelope. If a TUI projection needs them (briefs, live glance, node summaries), add them to the sase-core `tool_run` projections first per the Rust core boundary, then render them in Python. Note related bead sase-1bi: monitor agent-scan wires do not carry `monitor_tool_run_id` yet, so a joined monitor's chip may depend on that fix.


TUI changes were an explicit non-goal of epic sase-1cx (plan:202609/tool_run_escalation.md, "Non-goals: TUI changes"; the core phase kept projections unchanged), and the plan's landing section lists these TUI surfaces as an expected follow-up.

## Lineage

```mermaid
flowchart TD
    n0["sase-1dj: Show detached/joined ToolRuns in the TUI: ⚒ chip on joining monitor rows, detached/joined badges in the Runs card and Tools pane [ready]"]
```
