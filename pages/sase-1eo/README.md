# Bead: sase-1eo — Thin visual separation between adjacent deleted and inserted word runs in the pager word diff

[Bead Pages](../README.md) / sase-1eo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ef.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ef.land.md) · **Size:** medium
**Created:** 2026-10-01 20:56:04 EDT

## Description

\## Feature proposal

PROPOSED BY phase bead sase-1ef.5 (epic sase-1ef, plan plan:202610/pager_version_clarity.md §10). In the pager word-diff view (src/sase/pager/history/diff.py, INSERT_STYLE/DELETE_STYLE runs), adjacent deleted and inserted word runs render with no gap, so 'type: short → core' reads as 'shortcore'. Add a thin visual separation between them (for example a styled zero-content boundary or a thin-space glyph drawn only in the rendered layer) while keeping the search corpus and copy text character-aligned with the underlying content, so / search, y copy, and line/column marks are unaffected.

Epic sase-1ef listed this as a non-goal follow-up (§10 'Word diff spacing'); it is a diff-rendering refinement independent of version identity, and the search-corpus alignment constraint needs its own design and tests.

## Lineage

```mermaid
flowchart TD
    n0["sase-1eo: Thin visual separation between adjacent deleted and inserted word runs in the pager word diff [ready]"]
```
