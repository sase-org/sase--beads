# Bead: sase-1fo — agents\_tribe\_panel\_prompts glance/inspect PNG goldens drift: (no Patch) clan row gains a 'sase' project-tag prefix

[Bead Pages](../README.md) / sase-1fo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ex.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ex.land.md) · **Size:** large
**Created:** 2026-10-03 12:16:54 EDT · **Closed:** 2026-10-26 13:54:58 EDT

## Description

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_tribe_prompts.py::test_tribe_panel_prompts_png_snapshots`

Deterministic drift, not a flake: `just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_tribe_prompts.py` at master 9f8c4c529e (2026-10-03, sase-1ex.land) reports check drift with updated=2 for agents_tribe_panel_prompts_glance_120x40.png and agents_tribe_panel_prompts_inspect_120x40.png. sase-1ex.6 (note #4, 2026-10-02) saw the same two goldens drift on its clean base tree.

What changed: the `(no Patch)` clan row now renders a leading project tag. The golden has `(RUNNING) ×2 [R2] visual-prompts-clan`; the current capture has `sase (RUNNING) ×2 [R2] visual-prompts-clan`. Nothing else in the bounding box (x 120-630, y 336-359) differs. The goldens were last updated in f379c64179 (sase-1bc.12, 2026-09-28), so a later Agents/clan row change added the prefix without refreshing these goldens.

Fix: decide whether the project-tag prefix on that row is intended. If it is, refresh the two goldens with `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_agents_tribe_prompts.py`, after inspecting the report. If it is not, fix the row renderer. Not caused by sase-1ex: the drift predates sase-1ex.6's change and no sase-1ex phase touches clan rows.

## Notes

[2026-10-26T17:54:58Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/ace/tui/visual/test_ace_png_snapshots_agents_tribe_prompts.py::test_tribe_panel_prompts_png_snapshots passes on HEAD (TZ=UTC -m visual, 1 passed), so the glance/inspect goldens were refreshed; the full visual check was clean on 2026-10-24.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fo: agents_tribe_panel_prompts glance/inspect PNG goldens drift: (no Patch) clan row gains a 'sase' project-tag prefix [closed]"]
```
