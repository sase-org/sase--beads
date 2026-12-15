# Bead: sase-1ad — Retire card\_blocks

[Bead Pages](../README.md) / sase-1ad

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `card_blocks` · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-19x.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-19x.5.md) · **Size:** small
**Created:** 2026-09-26 05:54:11 EDT · **Closed:** 2026-09-26 14:22:06 EDT

## Flag

- **Key:** `card_blocks`
- **Remove by date:** `2026-12-25`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Previously Closed

> ↺ Closed 2026-09-26T15:43:04Z · done
>
> card_blocks flag removed from registry and all call sites in the cutover change
>
> Reopened 2026-09-26T16:54:00Z by a +1 from @sase-1af.5.land

## Description

Block-paged Reply cards: a card shown alone pages one shell block per page, every node lands on its newest block, the block rail shows the session timeline, and [ / ] step between blocks.

---

\## Feature flag `card_blocks` · beta

- **On:** Block-paged Reply cards: a card shown alone pages one shell block per page, every node lands on its newest block, the block rail shows the session timeline, and [ / ] step between blocks.
- **Off:** Cards with blocks render as one undivided card exactly as before: no block paging, no newest landing, no rail, and [ / ] unavailable.

**Remove when:** The card-blocks cutover phase has verified the block-state goldens, live screenshots, and the j/k bench with the flag on.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-26T15:43:04Z · sase-19x.9] card_blocks beta retired: decks/flag.py deleted, registry entry removed, schema resynced, on/off tests collapsed to single-state, benches single-state. Verified: check_feature_flags clean (rule-8 clears with this close), 49 deck/block unit tests pass.

[2026-09-26T18:22:06Z · sase-19x.land] Verified on master 7606e5d8c7 that the 39f8e4ea47 cutover removed FeatureFlag.card_blocks, decks/flag.py, all enabled call sites, and its schema entry; BD_COMMAND=tools/sase_bead .venv/bin/python tools/check_feature_flags exits 0. Reopened +1 observed an earlier master tree before the cutover commit landed.

## +1 Evidence

> **+1** by `sase-1af.5.land` · 2026-09-26 12:54:00 EDT
> **Observed since:** 2026-09-26 12:54:00 EDT
>
> Reproduced on master e922c424e after sase-1ad closed at 2026-09-26T15:43:04Z. tools/check_feature_flags with BD_COMMAND=tools/sase_bead exits 1: rule 7: closed flag bead 'sase-1ad' still has a surviving 'card_blocks' definition. src/sase/feature_flags/registry.py still registers FeatureFlag.card_blocks with bead sase-1ad, and src/sase/ace/tui/widgets/decks/flag.py still defines card_blocks_enabled. git log --all --grep=sase-1ad is empty; flag.py's last commit is 42e29d6cc, which added the flag. Proposed by sase-1af.5.1 note #1. This blocks just check at lint (feature flags). Same unfinished retirement.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ad: Retire card_blocks [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1af.5.land][1] | Need flag bead status for the proposed lint follow-up | 3 |
| read-by | [agent:sase-1ah.7][2] | Check flag bead state after flags lint cleared | 1 |
| read-by | [agent:sase-1ao.3.land][3] | Need whether the closed card_blocks flag task still explains the lint follow-up | 1 |
| read-by | [agent:sase-1ap.2--1][4] | diagnose flag lint failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1af.5.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.7/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ao.3.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ap.2.md

<!-- sase:referenced-by:end -->
