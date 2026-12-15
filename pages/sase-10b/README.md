# Bead: sase-10b — Keep the Plugins Updates list width stable when its banner toggles

[Bead Pages](../README.md) / sase-10b

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-100.land` · **Size:** small
**Created:** 2026-09-13 15:47:41 EDT · **Closed:** 2026-09-20 15:58:44 EDT

## Description

Proposed by phase bead sase-100.4 note #3 during Refresh-panel visual verification. The Plugins Updates list sits at a one-row overflow boundary when the not-uv-tool banner appears; CLI availability changes can make the 120x40 frame flap. Add a stable scrollbar gutter to the pane list and a regression that exercises the banner boundary.

---

\## Bug

- **Location:** `src/sase/ace/tui/styles.tcss: PluginsBrowserPane OptionList`

Open Config Center > Plugins at 120x40 with a one-row Updates list, then toggle the not-uv-tool banner by changing agent CLI availability. The OptionList crosses its scrollbar threshold and changes width because its rule has no stable scrollbar gutter.

The Plugins layout and its visual snapshot flap even though the list content is unchanged; users see a horizontal reflow when the banner appears or disappears.

## Lineage

```mermaid
flowchart TD
    n0["sase-10b: Keep the Plugins Updates list width stable when its banner toggles [closed]"]
```
