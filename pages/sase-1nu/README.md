# Bead: sase-1nu — Retire artifacts\_files\_pane

[Bead Pages](../README.md) / sase-1nu

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `artifacts_files_pane`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.13k--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.13k.md) · **Size:** small
**Created:** 2026-10-24 06:16:12 EDT

## Flag

- **Key:** `artifacts_files_pane`
- **Remove by date:** `2027-01-22`
- **Remove by release:** `v0.20.0`
- **Due states:** `live`, `soon`, `due`

## Description

Show the Artifacts ▸ Files sub-tab, a beta pane hidden by default while it is redesigned.

---

\## Feature flag `artifacts_files_pane` · beta

- **On:** sase's TUI shows the Artifacts ▸ Files sub-tab as the last pane with the highest digit, and file: link follows land on it.
- **Off:** The Artifacts strip omits Files and numbers its panes positionally; file: link follows, the show-Files action, and sase artifact pane show files explain that Files is a disabled beta pane instead of opening it.

**Remove when:** A redesigned Files pane is ready to ship visible by default; delete the hidden-pane branch then. If the redesign replaces or drops the pane instead, delete this flag together with the old pane.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Lineage

```mermaid
flowchart TD
    n0["sase-1nu: Retire artifacts_files_pane [open]"]
```
