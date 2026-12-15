# Bead: sase-1y8 — Completion menu titles and borders are nearly unreadable in textual-dark

[Bead Pages](../README.md) / sase-1y8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** small
**Created:** 2026-12-14 09:58:57 EST

## Description

Proposed by sase-1xx.8 note #4 (epic sase-1xx). `#prompt-completion` draws its border, title and subtitle in `$secondary`, which is navy on near-black in textual-dark. The epic fixed only the subtitle of menus that show the replace and add keys (`.accept-keys`). Use a readable title and subtitle color for every completion menu, and check `#frontmatter-panel`, which also uses `$secondary`.

---

\## Bug

- **Location:** `src/sase/ace/tui/styles.tcss `PromptInputBar #prompt-completion``

Set the theme to textual-dark, type `#` in the composer, and read the menu's border title.

Anyone using textual-dark.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y8: Completion menu titles and borders are nearly unreadable in textual-dark [ready]"]
```
