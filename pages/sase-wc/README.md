# Bead: sase-wc — Retire v1\_import\_retired

[Bead Pages](../README.md) / sase-wc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `v1_import_retired`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-w2.5` · **Size:** small
**Created:** 2026-09-03 17:35:49 EDT · **Closed:** 2026-09-05 12:30:50 EDT

## Flag

- **Key:** `v1_import_retired`
- **Remove by date:** `2026-12-02`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

The legacy v1 agents-sync import leg is sunset: v1 payloads stay readable as evidence but are never imported.

---

\## Feature flag `v1_import_retired` · sunset

- **On:** The v1 import leg (integrate_foreign_bundles, reached via incoming_integration.py from both the cached and full-sync passes) is skipped: legacy v1 hoods are still captured as cache evidence for the v2-adoption matcher but are never materialized as imported artifacts.
- **Off:** The v1 import leg still materializes legacy v1 bundles as imported artifacts through integrate_foreign_bundles, for a straggler machine mid-migration to v2.

**Remove when:** No project reports any origin: import_v1 registry entries or pending legacy-v1 hoods left to migrate, so no machine still depends on the v1 import leg.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-05T16:30:50Z · sase-ws.4] Removed the v1_import_retired flag definition/schema path and made the retired v1 import behavior unconditional by deleting the import leg.

## Lineage

```mermaid
flowchart TD
    n0["sase-wc: Retire v1_import_retired [closed]"]
```
