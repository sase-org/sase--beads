# Bead: sase-105 — Retire refresh\_panel

[Bead Pages](../README.md) / sase-105

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `refresh_panel`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-100.3` · **Size:** small
**Created:** 2026-09-13 05:56:32 EDT · **Closed:** 2026-10-10 08:56:05 EDT

## Flag

- **Key:** `refresh_panel`
- **Remove by date:** `2026-12-12`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

R opens the Refresh panel, whose single-key options run the current tab refresh, the Agents full-history rescan, a provider usage-window refresh, or all three, and ,y opens that panel with the cursor on Full history.

---

\## Feature flag `refresh_panel` · sunset

- **On:** R opens the Refresh panel, whose single-key options run the current tab refresh, the Agents full-history rescan, a provider usage-window refresh, or all three, and ,y opens that panel with the cursor on Full history.
- **Off:** R immediately refreshes the current tab and ,y immediately runs the Agents full-history refresh, exactly as they behaved before the panel landed.

**Remove when:** The Refresh panel has shipped as the default for a full release and no user has asked to restore the immediate-R gesture.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T12:56:05Z · sase-1jc.7] Epic sase-1jc authorizes retiring refresh_panel. Removed the registry definition and Off branches; R/,y always open the Refresh panel with full-history/usage/everything dispatch intact. Verified: refresh_panel dispatch/modal, leader dispatch, command catalog + guards, retry-refresh-keys, lazy-tier2 suites green.

## Lineage

```mermaid
flowchart TD
    n0["sase-105: Retire refresh_panel [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0ze--code][1] | Feature-flags lint reports these closed flag beads still have surviving registry definitions | 1 |
| read-by | [agent:sase-1j6.10.5--1][2] | Check whether existing beads already track the feature-flag lint failures | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ze.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.10.5.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
