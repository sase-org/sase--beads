# Bead: sase-1kd — just symvision red: 11 unused public plan decision-card symbols in plan\_decision\_cards.py and plan\_decision\_rows.py

[Bead Pages](../README.md) / sase-1kd

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.land.md) · **Size:** small
**Created:** 2026-10-12 14:42:53 EDT · **Closed:** 2026-10-12 14:57:43 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hp][1] | Same symvision masking pattern: unused publics hidden behind an early private-symbol exit; different symbols and owners |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hp/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just symvision (lint (symvision) stage of just check)`

`just symvision` (the lint (symvision) stage of `just check`) is deterministic static
analysis: the same tree always gives the same result. On master 101c853939 it reports 11
unused public symbols in the Plan Review decision-card modules. Each has only an in-file
caller or only test references, and test references never count for Symvision.

- src/sase/ace/tui/modals/plan_decision_cards.py: OptionLineMap, DecisionCard,
  answer_chip_text, default_line_text, unverified_preview (648ef1a390, sase-1ka.1);
  is_unverified_row, memory_type_chips, unverified_warning_line (moved into this new
  file by 648ef1a390; they came from sase-1hi.6 edb0120aec, sase-1hi.5 124c4cffa8, and
  117f4cebbc)
- src/sase/ace/tui/modals/plan_decision_rows.py: DecisionDensity, DecisionSlot,
  decide_decision_density (e21669907c, sase-1ka.2); DecisionCard is also referenced here

These were hidden while symvision exited early on the _load_archive_bundle
private-import error. That is the same masking pattern as sase-1hp. b249bc5e69 removed
that private import, and sase-1ka's land check only ever saw the private item.
sase-1ka is closed.

Fix per the symvision policy: privatize symbols used only in their own file (update the
tests to use the public surface), delete truly dead ones along with their tests, and
re-run `just symvision`.

Repro: `just symvision`

## Notes

[2026-10-12T18:57:43Z · sase-1jx.12.1.land] Fixed in the sase-1jx.12.1 landing diff, which had to make just symvision exit 0. All 11 symbols are now private and tests import the private names: plan_decision_cards.py _OptionLineMap, _is_unverified_row, _memory_type_chips, _unverified_preview, _unverified_warning_line, _answer_chip_text, _default_line_text; plan_decision_rows.py _DecisionCard, _DecisionDensity, _DecisionSlot, _decide_decision_density. lint (symvision) passed inside sase tool run check 33a35cb4c27e1fe5082745a546ca50e2. No remaining public surface for these names.

## Lineage

```mermaid
flowchart TD
    n0["sase-1kd: just symvision red: 11 unused public plan decision-card symbols in plan_decision_cards.py and plan_decision_rows.py [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jx.12.1.land][1] | Need whether the unused-public task still covers symbols this landing privatized | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.12.1.land/README.md

<!-- sase:referenced-by:end -->
