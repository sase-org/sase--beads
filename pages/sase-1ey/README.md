# Bead: sase-1ey — Retire three\_pane\_splits

[Bead Pages](../README.md) / sase-1ey

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `three_pane_splits`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eu.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eu.5.md) · **Size:** small
**Created:** 2026-10-02 15:33:42 EDT · **Closed:** 2026-10-02 21:11:48 EDT

## Flag

- **Key:** `three_pane_splits`
- **Remove by date:** `2026-12-31`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

From a two-pane split, the other split key splits the focused pane into a three-pane T layout on the Agents deck and in the pager; with three panes the split keys erase or turn the layout.

---

\## Feature flag `three_pane_splits` · beta

- **On:** From a two-pane split, the other split key splits the focused pane into a three-pane T layout on the Agents deck and in the pager; with three panes the split keys erase or turn the layout.
- **Off:** The other split key rotates a two-pane split and no surface ever shows a third pane.

**Remove when:** Both the Agents and pager three-pane phases of this epic have landed with green transition tables, goldens and live look passes; the epic unflag-docs phase deletes the Off branch.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-03T01:11:48Z · sase-1eu.8] three_pane_splits Off branch deleted in unflag-docs: press_split nest parameter removed, deck/pager adapters nest unconditionally, flag-off persistence truncation removed, registry entry removed, both-states tests converted to single behavior; focused suites green (pane_grid goldens+properties, pager split model, deck layout/three-panels/pilot, pager app split/three-panes)

## Lineage

```mermaid
flowchart TD
    n0["sase-1ey: Retire three_pane_splits [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ev.5--1][1] | triage just check flag lint failure | 1 |
| read-by | [agent:sase-1ex.10--1][2] | triaging flag lint failure blocking sase-1ex.10 | 1 |
| read-by | [agent:sase-1ez.4--1][3] | conflict repair: verify whether feature-flags gate failure is pre-existing or caused by repair | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ev.5.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ex.10.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ez.4.md

<!-- sase:referenced-by:end -->
