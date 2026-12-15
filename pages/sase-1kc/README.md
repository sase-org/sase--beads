# Bead: sase-1kc — Glossary lacks the Agents Archive: add agent-archive, update nav-section, nav-item, agent-data-deck, agent-relation-jump-target

[Bead Pages](../README.md) / sase-1kc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.land.md) · **Size:** small
**Created:** 2026-10-12 14:39:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1c9][1] | Both edit glossary:agent-data-deck (ToolRun surfaces vs the new RECORD deck); apply together to avoid conflicting rewrites |
| related | [bead:sase-1jm][2] | The epic whose glossary decisions were answered no; its plan file is the source of truth for the definitions |
| related | [bead:sase-1kn][3] | Both follow-ups edit glossary:nav-section; coordinate the rewrite to preserve the newly pluralized Artifacts labels while adding the Agents Archive sections. |
| related | [bead:sase-1lb][4] | Both update Agents-tab glossary strands; coordinate edits so the two glossary refreshes don't collide |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1c9/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1jm/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kn/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1lb/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `glossary/agent-archive.md, glossary/nav-section.md, glossary/nav-item.md, glossary/agent-data-deck.md, glossary/agent-relation-jump-target.md`

The Agents Archive epic sase-1jm shipped with its two memory decisions answered "no"
(glossary_archive_term=no, glossary_strand_updates=no), so five glossary strands are now
missing or wrong. Apply these through /sase_memory_write, then run `sase memory init`:

1. NEW glossary:agent-archive (keep the `agent-archive` slug). Define the Archive view (this
   machine's dismissed agents, one of the Agents tab's two views, toggled with `,a`; the
   other is the Inbox), the host-owned `in:archive` query scope (an amber chip; `in:inbox`
   is the other value; at most one top-level term), Archive rows (light rows, not agent
   nodes: day/project/outcome/model banners, container rows `name xN`, `⋮ N more` rows),
   read-only reading (selecting a row hydrates the real decks from the dismissed bundle and
   never writes or revives), and Restore to inbox (the ⏎ chooser's default; the row stays
   in place with a `⌂ restored` chip). Mention Record as the deck that shows archive
   lifecycle/outcome/time-basis facts.
2. glossary:nav-section: drop the Artifacts Agent pane from the Artifacts list (the pane is
   retired behind the artifacts_agent_pane_retired sunset flag; Stitch is now sub-tab 1);
   add the Archive view's nav sections: the one-line ⌂ Inbox pulse and the ◷ Archive list;
   add the Inbox's one-line ◷ Archive shelf docked under the node column.
3. glossary:nav-item: drop "an agent" from the Artifacts entry examples; add Archive rows,
   container rows, collapsed day banners, and `⋮ more` rows as nav items in the Archive.
4. glossary:agent-data-deck: add the fifth RECORD deck (glyph ≡, picker key `r`, slate
   accent) with Lifecycle, Provenance, Relations, and Links cards, for inbox and archived
   agents alike.
5. glossary:agent-relation-jump-target: a dismissed target now opens read-only in the
   Archive with the target selected (epic decision jump_opens_archive=yes); it is no
   longer revived. Restoring stays a deliberate ⏎.

Source of truth: plan:202610/agents_archive_view.md (UX, Record deck, and retire-pane
sections) and the shipped code (src/sase/ace/tui/actions/agents/_archive_*.py,
src/sase/ace/tui/widgets/decks/record/). Proposed by sase-1jm.2 (#1, #2), sase-1jm.3
(#1-#3), sase-1jm.4 (#1, #2), sase-1jm.5 (#1, #2), sase-1jm.7 (#1, #2), and sase-1jm.8
(#1, #2); triaged by the sase-1jm land agent.

## +1 Evidence

> **+1** by `research.4x.cld` · 2026-10-19 08:21:19 EDT
> **Observed since:** 2026-10-19 07:59:42 EDT
>
> Independent repro on master e5f2d768ea (2026-10-19): sase memory read glossary:deck still says the built-in decks are Main, Files, Tools, FINAL with picker letters (m, f, t, n); RECORD (r) is missing a week after it shipped. Impact: research.4x.cld, researching a new MEMORY deck, got a stale deck list from the glossary and had to recover the real cycle from decks/spec.py. A planned sixth MEMORY deck (research report linked) will need the same strand edit, so applying item 4 first avoids a double rewrite.
>
> **References:** research:202610/memory\_deck\_for\_agent\_instructions\_and\_memory\_\_cld.md

> **+1** by `sase-1wv.land` · 2026-12-08 20:35:40 EST
> **Observed since:** 2026-12-08 20:26:53 EST
>
> Independent repro proposed by sase-1wv.4 (PROPOSED FOLLOW-UP #1, 2026-12-08) and re-checked by sase-1wv.land on master 4cb2ec9d0c (2026-12-09): sase memory read glossary:agent-data-deck still lists four built-in decks (Main, Files, Tools, FINAL) and picker keys (m, f, t, n), while src/sase/ace/tui/widgets/decks/spec.py DECK_SPECS has a fifth RECORD deck (DeckId.RECORD, ≡, picker key r) and docs/reference/tui/agent-statuses.md documents it. Impact: sase-1wv.4 had to recover the real deck list from code while verifying the Agents-tab tour for the SASE blog zettel decks_cards_and_blocks.

## References

- research:202610/memory\_deck\_for\_agent\_instructions\_and\_memory\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1kc: Glossary lacks the Agents Archive: add agent-archive, update nav-section, nav-item, agent-data-deck, agent-relation-jump-target [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4x.cld][1] | check existing +1s | 3 |
| read-by | [agent:sase-1wv.land][2] | Need the candidate report: glossary agent-data-deck missing Record deck | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4x.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
