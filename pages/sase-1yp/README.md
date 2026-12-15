# Bead: sase-1yp — Admin Center Tools Runs detail pane drops live stage/elapsed/typ/waiting facts

[Bead Pages](../README.md) / sase-1yp

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.9b.final` · **Size:** small
**Created:** 2026-12-14 19:00:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ih][1] | In-progress epic touches ToolRun glance surfaces and test_ace_png_snapshots_tool_runs_header.py; coordinate to avoid colliding edits and golden churn |
| related | [bead:sase-1yq][2] | Sibling header/Runs presentation gap for live tool runs from the same research; both touch how live elapsed and typ are shown |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ih/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yq/README.md

<!-- sase:links:end -->

## Description

ToolRunsPaneRenderMixin._runs_detail_text() (src/sase/ace/tui/modals/tool_runs_pane_render.py:176-181) calls render_tool_run_block() without now_s and with the settled ToolRunBrief only, never overlaying the live ToolRunGlance. _live_outcome_line() in src/sase/ace/tui/tool_runs/deck.py returns None when now_s is None, and a live brief has duration_ms=None, so the detail pane falls through to the settled formatter and shows no stage, no elapsed, no typ, and no waiting state for live runs. Visible in the committed golden tests/ace/tui/visual/snapshots/png/tool_runs_admin_runs_120x40.png: the selected list row says 'waiting for check (2 ahead)' while the detail pane says '? untriaged'. Likely fix is ~10 lines (pass now_s=time.time() and overlay the live glance from self._live_by_id) plus one golden rebaseline and a unit test in tests/ace/tui/test_tool_runs_pane.py. Root cause is precisely known. See the consolidated research report for full context.

---

\## Bug

- **Location:** `src/sase/ace/tui/modals/tool_runs_pane_render.py:176-181 (_runs_detail_text)`

Open Admin Center -> Tools -> Runs while a run is live (or waiting in the admission queue) and select it; the detail pane shows '? untriaged' instead of stage/elapsed/typ/waiting. Already visible in the committed golden tool_runs_admin_runs_120x40.png.

Anyone inspecting a live tool run through the Admin Center detail pane loses stage, elapsed, typical, and waiting facts; the pane contradicts the list row beside it.

## References

- file:explicit:79d1afab9eb8c0f9b2ef4ef1

## Lineage

```mermaid
flowchart TD
    n0["sase-1yp: Admin Center Tools Runs detail pane drops live stage/elapsed/typ/waiting facts [open]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.9b.final][1] | Verify event-stream repair and confirm status after the timed-out update | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9b.final/README.md

<!-- sase:referenced-by:end -->
