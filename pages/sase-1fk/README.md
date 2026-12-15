# Bead: sase-1fk — Memory panel badges and relation chips are unreadable in the light theme: fixed #1a1a1a text on the dark navy light-theme accent

[Bead Pages](../README.md) / sase-1fk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ev.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ev.land/README.md) · **Size:** small
**Created:** 2026-10-03 06:41:53 EDT

## Description

In the light theme the Memory panel card's badge row (REFERENCE · read on demand, CORE · always loaded, MANAGED · RENDERED FROM MEMORY, GENERATED, ...) and the numbered PARENT/CHILDREN relation chips render near-black text on a dark navy background, so the labels are effectively invisible. Root cause: append_badge() in src/sase/ace/tui/modals/memory_panel_rendering.py styles every badge 'bold #1a1a1a on {accent}' with a fixed _BADGE_FOREGROUND = '#1a1a1a', while memory_card_accent(app.current_theme) returns a dark accent for textual-light; the numbered chip rows (build_numbered_chip_rows) use the same accent background. Fix: derive the badge foreground from the accent's luminance (or pick a theme-aware contrast color), then refresh the light-theme goldens with just fix-tui-screenshots and inspect them.

---

\## Bug

- **Location:** `src/sase/ace/tui/modals/memory_panel_rendering.py:append_badge (_BADGE_FOREGROUND) + memory_card_accent`

just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_memory_panel.py, then open tests/ace/tui/visual/snapshots/png/memory_panel_populated_light_120x40.png (also memory_pane_instructions_group_light_120x40.png): the REFERENCE badge and the .1/.2 relation chips are dark text on dark navy.

Light-theme users cannot read note type, generated/shadow/orphan/invalid warnings, or relation chip labels on the Memory card.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fk: Memory panel badges and relation chips are unreadable in the light theme: fixed #1a1a1a text on the dark navy light-theme accent [ready]"]
```
