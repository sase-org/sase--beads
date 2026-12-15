# Bead: sase-ul — Retire link\_pager

[Bead Pages](../README.md) / sase-ul

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `link_pager`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-uk.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-uk.1/README.md) · **Size:** small
**Created:** 2026-08-26 17:57:27 EDT · **Closed:** 2026-08-27 09:05:44 EDT

## Flag

- **Key:** `link_pager`
- **Remove by date:** `2026-11-24`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

Beta gate for the link-traversing SasePager surface, its jump-hint keys, and its navigation trail.

---

\## Feature flag `link_pager` · beta

- **On:** sase pager, the Agents-tab v keymap, and sase bead show render text through the new SasePager Textual surface, with scanned links painted as jump-hint keys and a navigation trail.
- **Off:** sase bead show, sase artifact read, and the Agents-tab v keymap keep paging through their existing per-caller backends (page_or_print's less back end, _print_or_page, _view_files_with_pager), with no painted jump hints and no trail.

**Remove when:** the cli, ace, parity, and land phases of the link-traversing-pager epic have shipped the new surface behind the flag and just check-full is green with it enabled by default.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-27T13:05:44Z · sase-uk.10] Removed the link_pager registry entry, made pager flows unconditional, synced the config schema, and verified focused pager and artifact-viewer tests.

## Lineage

```mermaid
flowchart TD
    n0["sase-ul: Retire link_pager [closed]"]
```
