# Bead: sase-1ba — test\_agents\_bead\_created\_by\_agent\_narrow PNG test fails: narrow card shows BEAD fold section instead of the Beads lane

[Bead Pages](../README.md) / sase-1ba

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ab.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.land.md) · **Size:** large
**Created:** 2026-09-27 08:33:46 EDT · **Closed:** 2026-10-26 13:54:08 EDT

## Description

`tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py::test_agents_bead_created_by_agent_narrow_png_snapshot`
(visual lane) fails: the narrow agent card never renders the `Beads:` lane for created
bead touches and shows the fold-style BEAD section instead. No bead_created goldens are
committed, and sase-1ab.4 left one created golden (`bead_created` 120x40) untracked.

Proposed by sase-1ab.4 note #3 item 1, reproduced there on untouched code paths. The
sase-1ap.4 landing (bead creation reason visuals) touched the same area; check whether
the narrow layout should show the Beads lane, then fix the rendering or the test and
commit the missing goldens through `just fix-tui-screenshots` (via `/sase_monitor`).
Not caused by the turn rename.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py::test_agents_bead_created_by_agent_narrow_png_snapshot`

The render deterministically lacks the Beads lane at the narrow size and no golden for it has ever been committed.

## Notes

[2026-10-26T17:54:08Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The narrow bead goldens are now committed (agents_bead_created_by_agent_90x32.png, last touched by 62c5934eb6), and test_agents_bead_created_by_agent_narrow_png_snapshot (now in test_ace_png_snapshots_agents_sase_context_beads.py:356) passes on HEAD (TZ=UTC -m visual, 1 passed).

## Lineage

```mermaid
flowchart TD
    n0["sase-1ba: test_agents_bead_created_by_agent_narrow PNG test fails: narrow card shows BEAD fold section instead of the Beads lane [closed]"]
```
