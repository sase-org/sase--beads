# Bead: sase-14k — agents\_selected\_panel\_clan\_collapse PNG golden fails on clean master: 'home' agent-row label is bold in the golden, regular weight in the render

[Bead Pages](../README.md) / sase-14k

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0o9--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0o9.md) · **Size:** large
**Created:** 2026-09-20 16:55:25 EDT · **Closed:** 2026-09-21 15:01:56 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ce][1] | Closed; refreshed this same golden among six earlier, so the drift is new since that refresh |
| related | [bead:sase-x5][2] | Older residual PNG golden drift on clean master (font/renderer-drift hypothesis, different node set); this node has a distinct identified cause: a label weight change |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ce/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x5/README.md

<!-- sase:links:end -->

## Description

`tests/ace/tui/visual/test_ace_png_snapshots_agents_panel_clan_collapse.py::test_selected_panel_clan_collapse_precedes_status_group_png_snapshot`
fails `just test-visual` on a clean master tree: the golden
`tests/ace/tui/visual/snapshots/png/agents_selected_panel_clan_collapse_120x40.png` no longer
matches what the app renders.

The difference is one word, not renderer noise. The agent row for the fixture agent named
`home` (a DONE agent with no tribe) is rendered **bold** in the golden but in **regular
weight** by current master. 354 pixels change, with the bounding box confined to that label
(x 181-228, y 167-184 of a 1482x1026 image); every other pixel matches. Side-by-side crop
attached as a ref (top = golden, bottom = actual).

Reproduction (2026-09-20, workspace sase_32, HEAD == origin/master ec7dbbfdf after
`just install`):

1. Full check-only run, `just test-visual`: 973 passed, 1 skipped, then
   `counts: created=0 updated=1 unchanged=709 stale=0`. The single updated record is this
   snapshot.
2. With every local change stashed (clean tree), the targeted run
   `just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_panel_clan_collapse.py`
   reports the same single drift (`updated=1`).

Lead, NOT bisected: the golden was last refreshed by 8c83b8f0e. 7442af7af ("insert arriving
agent rows in place and settle the column in one frame") touches agent-row rendering and
landed after it, so it is the first commit to check. Decide which side is wrong: either the
row-name weight regressed (fix the renderer) or the change was intended (refresh this golden
via `just fix-tui-screenshots` and inspect the report; generation is not approval).

Scope: this node only. Related but not duplicates: sase-x5 (older residual golden drift with
a font/renderer-drift hypothesis and a different, since-shrunk node set) and sase-ce (closed;
refreshed this same golden among six).

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_panel_clan_collapse.py::test_selected_panel_clan_collapse_precedes_status_group_png_snapshot`

Deterministic: the same single 354-pixel drift appeared in a full test-visual run and again in an isolated targeted run on a clean stashed tree, and it is confined to one label whose weight visibly differs (bold in the golden, regular in the render), so it is a content change, not pixel noise.

## Notes

[2026-09-21T19:01:56Z · sase-14n.land] Verified by the sase-14n land agent at master 87c604833. Phase sase-14n.6 (37574e854) bisected and found the golden was stale, not the renderer: the row-bake history is identical, and 'home' renders unselected under whole-panel focus. It refreshed the one PNG through just fix-tui-screenshots. A full just test-visual at 87c604833 passes this node (969 passed; the only failure is unrelated sase-151). The usage-refresh pill the refresh absorbed is now pinned out of the harness by 13467a570.

## +1 Evidence

> **+1** by `sase-11y.10.1.2` · 2026-09-20 17:27:12 EDT
> **Observed since:** 2026-09-20 14:38:49 EDT
>
> Independent repro 2026-09-20: the golden drifts on 4 of 4 'fix-tui-screenshots --check' runs (one full 710-golden run and three targeted), including a pristine export of origin/master ec7dbbfdf, so it is independent of sase-11y.10.1.2 (whose 21 Axe goldens were regenerated and are unaffected). I confirmed drift only; I did not inspect the pixel diff.

## References

- file:explicit:6b56b0dbd846b36e2ad39ae3

## Lineage

```mermaid
flowchart TD
    n0["sase-14k: agents_selected_panel_clan_collapse PNG golden fails on clean master: 'home' agent-row label is bold in the golden, regular weight in the render [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Parent epic readiness recheck | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->
