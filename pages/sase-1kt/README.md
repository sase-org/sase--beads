# Bead: sase-1kt — Retire grok\_explicit\_instructions

[Bead Pages](../README.md) / sase-1kt

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `grok_explicit_instructions`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ko.9` · **Size:** small
**Created:** 2026-10-13 23:33:12 EDT

## Flag

- **Key:** `grok_explicit_instructions`
- **Remove by date:** `2027-01-11`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Deliver Grok instruction bundles through --rules

---

\## Feature flag `grok_explicit_instructions` · sunset

- **On:** Deliver the full root instruction bundle once through Grok --rules and disable memory v2 for SASE runs.
- **Off:** Keep the E1 directive-plus-project-AGENTS.md --rules payload and Grok memory v2 defaults.

**Remove when:** After at least seven days of explicit runs with zero non-declared fallbacks, healthy instruction conformance, and accepted readout results, remove the legacy branch.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-15T10:53:00Z · 10i--code] Corrected athena instruction readouts after host-evidence handoff classification (this checkout). Windows: 2026-09-10T00:00:00Z..2026-10-05T00:00:00Z; 2026-10-06T00:00:00Z..2026-10-14T10:35:06Z; since 2026-10-14T10:35:00Z. The sase-1ko baseline attachments (notes #5, #6, #12, #13) predate this fix and overcount misses for providers whose final handoff call is not recorded in tool_calls.jsonl.

🔒 readout-athena-20260910-20261005.json
🔒 readout-athena-20261006-20261014T103506Z.json
🔒 readout-athena-since-20261014T103500Z.json

[2026-10-15T10:53:41Z · 10i--code] Corrected athena readout after host-evidence handoff classification (checkout implementing plan:202610/e3_live_verification_defects.md). Host: athena. Generated 2026-10-15T10:50Z.

Grok miss rates (non-research):
- Pre-cutover 2026-09-10T00:00:00Z..2026-10-05T00:00:00Z, mode none: ≤22/463 (5%)
- Mid 2026-10-06T00:00:00Z..2026-10-14T10:35:06Z, mode legacy: ≤0/126 (0%)
- Post-cutover since 2026-10-14T10:35:00Z, mode explicit: ≤0/37 (0%)

The previous post-cutover Grok explicit miss rate was ≤7/36 (19%), past the soak disable trigger. All 7 were successful monitor handoffs whose tool_calls.jsonl never recorded `sase monitor start`; with host records they classify as monitor_plain or monitor_prepared. The sase-1ko baseline attachments (notes #5, #6, #12, #13) predate this fix and overcount misses for providers whose final handoff call is not recorded. Three JSON files of the corrected windows are attached to this bead. Flag state unchanged; do not disable grok_explicit_instructions from the old 19% figure.

## Attachments

- 🔒 readout-athena-20260910-20261005.json · application/json · 4.41797 KiB (private attachment)
- 🔒 readout-athena-20261006-20261014T103506Z.json · application/json · 8.96875 KiB (private attachment)
- 🔒 readout-athena-since-20261014T103500Z.json · application/json · 4.03613 KiB (private attachment)

## Lineage

```mermaid
flowchart TD
    n0["sase-1kt: Retire grok_explicit_instructions [open]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:10i--code][1] | Need flag bead context before appending corrected readout note | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.10i.md

<!-- sase:referenced-by:end -->
