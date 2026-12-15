# Bead: sase-un — Retire link\_rail

[Bead Pages](../README.md) / sase-un

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `link_rail`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ug.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ug.6/README.md) · **Size:** small
**Created:** 2026-08-26 21:32:18 EDT · **Closed:** 2026-08-27 07:33:32 EDT

## Flag

- **Key:** `link_rail`
- **Remove by date:** `2026-11-24`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

Beta gate for the ACE link rail, link-following keys, and links panel.

---

\## Feature flag `link_rail` · beta

- **On:** ACE renders the selected entity's artifact-link rail above the footer and enables the unfinished link-following keys and links panel behind the same gate.
- **Off:** ACE keeps the existing footer-only layout with no link rail, no link-following keys, and no links panel surface.

**Remove when:** The rail, follow keys, trail, and links panel have landed with visual and both-state coverage.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-27T11:33:32Z · sase-ug.land] Flag link_rail was removed by the epic's land phase (a7b702863, bead:sase-ug.10): the Off branch and src/sase/ace/tui/link_rail_flag.py are deleted, the registry entry and sase.schema.json member are gone, and the rail/follow-keys/trail/$0-panel are unconditional. Closing the flag bead per sase_flags 'the epic removes it before it lands ... and closing the flag bead'; tools/check_feature_flags rule 8 was warning that this live bead had no definition.

## Lineage

```mermaid
flowchart TD
    n0["sase-un: Retire link_rail [closed]"]
```
