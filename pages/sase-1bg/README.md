# Bead: sase-1bg — Add a Deck View glossary strand and link it from the card, card-block, and deck-panel strands

[Bead Pages](../README.md) / sase-1bg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b1.land.md) · **Size:** small
**Created:** 2026-09-27 14:47:55 EDT

## Description

\## Memory update

- **Path:** `glossary/deck-view.md`

Proposed by sase-1b1.7 note #2 (epic sase-1b1, deck views; plan:202609/deck_views.md). Deck views shipped on master in 9c4d104aff..5cafbcb53f, and docs/ace.md "Deck Views" describes them, but the glossary web has no term for them.

1. Add a new strand `glossary/deck-view.md` ("Deck View"; aliases: view policy, deck view badge). Define the three layouts: `spread` (every card on one page), `page cards` (one whole card per page), and `page blocks` (one card block per page). Cover automatic vs fixed policy: automatic resolves via `ace.agent_decks.spread_max_screens` / `block_spread_max_screens`, and fixed bypasses those thresholds. Describe the title badge (`page blocks · auto`, `spread · fixed`), the `P` widening cycle (page blocks -> page cards -> spread, wrapping, skipping equivalent layouts), and the palette "Deck view: automatic" reset. Views are stored per panel and per deck in `~/.sase/ace_agents_deck_state.json`.
2. Scope statement (shared rule R9 between epics sase-1b1 and sase-1b2): deck views apply to the Main and Files decks only. Tools, and FINAL when `ace_final_deck` is on, always page automatically, show no badge, and `P` does not apply there. Keep this consistent with sase-1b2.20's proposed glossary:agent-data-deck edit, which lists FINAL among the decks.
3. Mention the view with a [[deck-view]] link in `glossary/agent-data-card.md`, `glossary/agent-data-card-block.md` (page blocks is the block-paged layout), and `glossary/deck-panel.md` (views are per panel).

## Notes

[2026-09-27T22:28:13Z · sase-1b2.land] Scope update from sase-1b2.20 note #2, recorded by sase-1b2.land: ace_final_deck was removed in 2d8f2f056 (flag bead sase-1b5 closed), so FINAL is always on. Step 2's scope statement should read 'Tools and FINAL always page automatically, show no badge, and P does not apply there' with no flag qualifier, matching docs/ace.md Deck Views. glossary:agent-data-deck now lists FINAL (Overview plus per-instance cards; picker letter n), so the new strand should stay consistent with it.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bg: Add a Deck View glossary strand and link it from the card, card-block, and deck-panel strands [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2u.cld][1] | Evidence of glossary updates filed as post-epic memory follow-ups, for Goals memory-planning research | 1 |
| read-by | [agent:research.2u.final][2] | Verify cld's claim that a shipped epic left glossary work as a memory follow-up bead (precedent for per-epic memory steps) | 1 |
| read-by | [agent:sase-1b2.land][3] | Deck View strand task; sase-1b2.20 proposed its scope stay Main/Files-only | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2u.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2u.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md

<!-- sase:referenced-by:end -->
