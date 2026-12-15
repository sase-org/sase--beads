# Bead: sase-189 — Give the tool-run settlement notification a real action that opens the settled ToolRun

[Bead Pages](../README.md) / sase-189

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17p.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md) · **Size:** medium
**Created:** 2026-09-24 16:16:32 EDT · **Closed:** 2026-09-28 15:33:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1bi][1] | A ToolRun-opening notification/TUI surface needs the monitor-to-run link this bug drops |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1bi/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-17p.5 (epic sase-17p, E2 durable ToolRun hand-off) as a
PROPOSED FOLLOW-UP note; filed by the sase-17p land agent on 2026-09-24.

A proc-owned hand-off (`sase tool run -H ...`) publishes exactly one settlement
notification (src/sase/tool/notify.py `deliver_handoff_settlement`: sender `tool-run`,
deterministic uuid5 id over `tool-run-settled:<run_id>`). It is published with
`action=None` and `action_data={"run_id": RUN, "command": "sase tool show RUN"}`,
because no generic "run command" / "open ToolRun" notification action exists and an
unknown action string makes the TUI notification modal warn. So the notification can
say what happened but gives the user no one-key way to open the run; they have to copy
the command out of the body.

Wanted: a real notification action (routed through the shared notification action
dispatcher from sase-16j.1) that opens the settled ToolRun — e.g. prints
`sase tool show RUN` / `sase tool show RUN -l` in a pager, or jumps to a ToolRun detail
view once one exists — and switch `deliver_handoff_settlement` to it. Keep the id
deterministic and the delivery exactly-once; monitor-owned runs must still never notify.

---

\## Feature proposal

A notification action for sender=tool-run that opens the settled ToolRun (sase tool show RUN / -l) from the TUI, replacing action=None in deliver_handoff_settlement.

E2 (sase-17p) scoped TUI surfaces out (E5 in the sase tool roadmap); the settlement phase could only publish the notification with the command in action_data.

## Notes

[2026-09-28T19:33:58Z · sase-1bt.land] OpenToolRun now selects the run's Runs block: handle_open_tool_run jumps to the visible node then reveal_selected_node_run shows the Tools deck, activates the runs card, and selects the block (pending across the document worker load, single-run docs count as success). Verified by test_open_tool_run_selects_runs_block plus the shared reveal tests.

## Lineage

```mermaid
flowchart TD
    n0["sase-189: Give the tool-run settlement notification a real action that opens the settled ToolRun [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2t.cld][1] | Research: TUI integration of sase tool; need related open follow-up beads | 1 |
| read-by | [agent:research.2t.final][2] | Check status of epics that gate or overlap sase tool TUI surfaces (E5) for the consolidated research sequencing | 1 |
| read-by | [agent:sase-1bt.land--2][3] | closeout check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2t.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2t.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.land.md

<!-- sase:referenced-by:end -->
