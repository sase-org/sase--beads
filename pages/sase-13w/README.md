# Bead: sase-13w — Retire bgcmd\_legacy\_slots

[Bead Pages](../README.md) / sase-13w

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `bgcmd_legacy_slots`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11y.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-11y.8/README.md) · **Size:** xsmall
**Created:** 2026-09-20 10:37:11 EDT · **Closed:** 2026-10-10 10:22:21 EDT

## Flag

- **Key:** `bgcmd_legacy_slots`
- **Remove by date:** `2026-12-19`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Keep legacy ~/.sase/axe/bgcmd slot directories readable in the Services tab oneshot section.

---

\## Feature flag `bgcmd_legacy_slots` · sunset

- **On:** Legacy background-command slot directories under ~/.sase/axe/bgcmd/ still appear in the Services tab oneshot section and their kill, dismiss, output, and rerun actions keep working; new commands never write slot directories.
- **Off:** Legacy slot directories are never read; the oneshot section lists only durable oneshot proc rows.

**Remove when:** Every legacy slot directory on athena and apollo has aged out (nothing under ~/.sase/axe/bgcmd/ has changed for two weeks) and the sunset phase of the service-host epic has landed.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T14:22:21Z · sase-1jc.8] Retired per approved epic sase-1jc (plan 202610/retire_all_feature_flags, user-authorized clean slate; sunset aged-out condition superseded by explicit retirement request). bgcmd_legacy_slots enum member + definition removed; read_bgcmd_slots always scans legacy slot dirs beside durable oneshot rows with kill/dismiss/output/rerun preserved and no new slot writes; test_bgcmd green.

## Lineage

```mermaid
flowchart TD
    n0["sase-13w: Retire bgcmd_legacy_slots [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jc.12][1] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
