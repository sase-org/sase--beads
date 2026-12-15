# Bead: sase-1b5 — Retire ace\_final\_deck

[Bead Pages](../README.md) / sase-1b5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `ace_final_deck`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b2.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.8/README.md) · **Size:** small
**Created:** 2026-09-27 07:03:11 EDT · **Closed:** 2026-09-27 15:55:13 EDT

## Flag

- **Key:** `ace_final_deck`
- **Remove by date:** `2026-12-26`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Rows show FINALIZING with ⊛ chips, the identity header shows the finalizer activity chip, Reply ends with a ⊛ FINAL receipt, and the FINAL deck is in the cycle/picker/subtitle.

---

\## Feature flag `ace_final_deck` · beta

- **On:** Rows show FINALIZING with ⊛ chips, the identity header shows the finalizer activity chip, Reply ends with a ⊛ FINAL receipt, and the FINAL deck is in the cycle/picker/subtitle.
- **Off:** Rows, headers and Reply render exactly as before and FINAL is absent from deck cycle, picker, subtitle, palette and help.

**Remove when:** The final-cutover phase of epic sase-1b2 has verified goldens, live captures and the j/k bench with the flag on.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-27T19:55:13Z · sase-1b2.19] ace_final_deck retired by the sase-1b2.19 cutover: Off branches deleted (cycle, glance, header chip, receipt, deck fallback), decks/final/flag.py removed, registry + schema entries removed via sync-feature-flags-schema; on/off tests collapsed; check_feature_flags clean

## Lineage

```mermaid
flowchart TD
    n0["sase-1b5: Retire ace_final_deck [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1b2.19][1] | flag bead for ace_final_deck removal in cutover | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.19/README.md

<!-- sase:referenced-by:end -->
