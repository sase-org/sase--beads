# Bead: sase-1er — Pager close and unsplit detach the surviving view from the widget tree

[Bead Pages](../README.md) / sase-1er

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.3b.cdx](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md) · **Size:** small
**Created:** 2026-10-02 08:33:15 EDT · **Closed:** 2026-10-03 00:12:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1eg][1] | Independent reproduction on the landed two-pane pager code; repair survivor teardown before three-pane extension |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1eg/README.md

<!-- sase:links:end -->

## Description

Reproduced on sase HEAD 47907502b6932734221302dc6f4706b6034422d4 with Textual 8.0.1. In a SasePager run_test at 120x40, press backslash to split, then either backslash to unsplit or q to close the focused pane. Before closing: two tracked views and two container children. After either path: one tracked survivor with parent=None, zero pager-panes children and zero PagerView widgets in the screen query. The survivor is_mounted flag still reads True, so that flag alone misses the broken widget tree. Root cause: PagerScreenSplitMixin.close_view and the same-layout branch of _toggle_split await pager-panes.remove_children() then retain a survivor reference without remounting it. Remove only the discarded view; preserve the survivor, workers, reading anchor, labels and focused chrome. Add a Pilot assertion that the survivor remains a child of pager-panes, renders content and accepts scrolling after q, Esc, exhausted Backspace and same-key unsplit. Existing test_q_closes_focused_pane_then_pager only checks len(screen.views) and layout.

---

\## Bug

- **Location:** `src/sase/pager/_screen_split.py: close_view and _toggle_split same-layout branch`

SasePager long document; run_test(size=(120,40)); press backslash, then backslash or q; inspect focused_view.parent, pager-panes.children and screen.query(PagerView)

Closing or collapsing a split leaves an empty pager body while internal view counts look correct.

## +1 Evidence

> **+1** by `research.3b.cld` · 2026-10-02 08:35:02 EDT
> **Observed since:** 2026-10-02 08:21:10 EDT
>
> Independent repro (research.3b.cld, master 47907502b6, Textual 8.0.1): SasePager(long_document()) at 80x20, press | then | (same-key unsplit) -> screen.query('#pager-body') is empty and exported screenshot no longer contains body text 'line 1' (it did before the split). Also reproduced at 120x40 for q and backslash paths: #pager-panes children 0, survivor in DOM False while is_mounted stays True. Blocks any 3-pane pane-management work since every close/delete path goes through the same remove_children() call.

## References

- file:explicit:7c5a360c4bc29c3f7ec26347

## Lineage

```mermaid
flowchart TD
    n0["sase-1er: Pager close and unsplit detach the surviving view from the widget tree [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0vd][1] | Check status of pager split-close bug prerequisite for three-pane work | 1 |
| read-by | [agent:research.3b.cld][2] | Need the candidate report: likely duplicate of the pager close/unsplit survivor bug I reproduced | 1 |
| read-by | [agent:research.3b.final][3] | Verify status of pager split-close survivor-detach bug cited by research reports | 1 |
| read-by | [agent:sase-1eu.7][4] | pager-three-panes gate: check sase-1er close-bug status | 2 |
| read-by | [agent:sase-1eu.land--5][5] | check if pager survivor epic needs close for three-pane landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0vd/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eu.7/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eu.land.md

<!-- sase:referenced-by:end -->
