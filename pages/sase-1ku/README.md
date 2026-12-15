# Bead: sase-1ku — Retire muse\_explicit\_instructions

[Bead Pages](../README.md) / sase-1ku

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `muse_explicit_instructions`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ko.9` · **Size:** small
**Created:** 2026-10-13 23:33:31 EDT

## Flag

- **Key:** `muse_explicit_instructions`
- **Remove by date:** `2027-01-11`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Deliver Muse instruction bundles as a prompt prefix

---

\## Feature flag `muse_explicit_instructions` · sunset

- **On:** Prefix the full root instruction bundle once, followed by the user prompt, and omit --trust-workspace.
- **Off:** Keep today's directive prompt prefix and --trust-workspace behavior.

**Remove when:** After at least seven days of explicit runs with zero non-declared fallbacks, healthy instruction conformance, and accepted readout results, remove the legacy branch.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-15T10:53:45Z · 10i--code] Corrected athena readout after host-evidence handoff classification (checkout implementing plan:202610/e3_live_verification_defects.md). Host: athena. Generated 2026-10-15T10:50Z.

Muse miss rates (non-research):
- Pre-cutover 2026-09-10T00:00:00Z..2026-10-05T00:00:00Z, mode none: ≤45/1438 (3%)
- Mid 2026-10-06T00:00:00Z..2026-10-14T10:35:06Z, mode legacy: ≤17/571 (3%)
- Post-cutover since 2026-10-14T10:35:00Z: no explicit Muse runs (quota until 2026-10-19)

The sase-1ko baseline attachments (notes #5, #6, #12, #13) predate this fix and overcount misses for providers whose final handoff call is not recorded in tool_calls.jsonl. Remaining legacy/none misses are runs with no lifecycle `handoff` phase and no recorded handoff tool-call text. Three JSON files of the corrected windows are attached to sase-1kt. Flag state unchanged.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ku: Retire muse_explicit_instructions [open]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:10i--code][1] | Need flag bead context before appending corrected readout note | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.10i.md

<!-- sase:referenced-by:end -->
