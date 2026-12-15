# Bead: sase-rx — Retire admin\_center\_flags

[Bead Pages](../README.md) / sase-rx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `admin_center_flags`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-rs.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rs.5/README.md) · **Size:** small
**Created:** 2026-08-21 13:08:30 EDT · **Closed:** 2026-10-10 08:55:50 EDT

## Flag

- **Key:** `admin_center_flags`
- **Remove by date:** `2026-11-19`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

The Config catalog exposes the Flags pane for persistent feature-flag control.

---

\## Feature flag `admin_center_flags` · sunset

- **On:** The Config catalog exposes the Flags pane for persistent feature-flag control.
- **Off:** The Config catalog omits Flags; sase flag enable and disable remain available.

**Remove when:** The pane and CLI have soaked across both flag kinds, restart paths, and supported platforms without persistence or responsiveness regressions.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T12:55:50Z · sase-1jc.7] Epic sase-1jc authorizes retiring admin_center_flags. Removed the registry definition; Config Flags pane and catalog order are now unconditional and the self-disable recovery copy is deleted (generic disable confirmation retained). Verified: config_hub_catalog, config_center_tabs, config_hub_pane_launch_flags, feature-flags pane/rendering/journey suites green.

## Lineage

```mermaid
flowchart TD
    n0["sase-rx: Retire admin_center_flags [closed]"]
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
