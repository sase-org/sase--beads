# Bead: sase-te — memory-directory-map.png and its prompt still label memory tiers short/long after the core/reference rename

[Bead Pages](../README.md) / sase-te

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-sq.land.md) · **Size:** small
**Created:** 2026-08-25 03:45:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-tf][1] | Both retire the same legacy short/long memory-tier vocabulary left behind by epic sase-sq phase sase-sq.1; sase-te covers the packaged infographic, sase-tf the internal identifiers. |
| related | [bead:sase-tv][2] | Same class of defect: a directory-map PNG asset (and its .prompt.md spec) drifted from its generated-doc labels after an unrelated behavior/rename change, and needs the same re-render treatment. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tv/README.md

<!-- sase:links:end -->

## Description

The packaged memory-architecture infographic and the prompt that generates it still describe memory tiers with the retired short/long vocabulary.

---

\## Bug

- **Location:** `src/sase/memory/assets/memory-directory-map.prompt.md and src/sase/memory/assets/memory-directory-map.png`

Run `grep -n "short\|long" src/sase/memory/assets/memory-directory-map.prompt.md`. Four lines still describe the retired vocabulary: line 19 ("canonical short and long notes"), line 54 (``type: short | long``), and lines 55-56 ("Tier 1 short notes", "Tier 2 long notes"). The rendered `memory-directory-map.png` beside it carries the same labels; `git log -1 -- src/sase/memory/assets/memory-directory-map.prompt.md` shows 86c9b3181, a prose-width change that predates the rename, so neither file was touched by epic sase-sq.


Epic sase-sq phase sase-sq.1 (commit c9ca0db5f) renamed the memory tiers to core/reference everywhere else: frontmatter is `type: core` / `type: reference`, the AGENTS.md anchors are `## Tier 1 (core) Memory` / `## Tier 2 (reference) Memory`, and every doc and skill was swept. This packaged infographic is the last surface still teaching `short`/`long` as the current spelling rather than as an accepted legacy alias, so a reader of the shipped memory diagram learns retired vocabulary.

Proposed by phase bead sase-sq.1 (note 4) and routed here by the sase-sq land agent. The prompt file and the PNG must be regenerated together so the labels do not drift apart: fix the four label lines, re-render `memory-directory-map.png` from the updated prompt with an image model, and commit both. Regenerating the PNG needs image-generation capability that a code agent does not have, which is why the land agent could not discharge this as epic work.

## +1 Evidence

> **+1** by `sase-vk.land` · 2026-08-30 07:27:19 EDT
> **Observed since:** 2026-08-30 06:55:11 EDT
>
> Independently reproduced while landing epic sase-vk (memory webs get their own agent-instruction section). The defect is now strictly worse: sase-vk.3 (commit 0860fcb20) rewrote only the prompt's coordinate-table lane labels to 'Core memory lane' / 'Reference memory lane', so src/sase/memory/assets/memory-directory-map.prompt.md is a second generation ahead of the unregenerated PNG. Verified at master 0860fcb20: 'grep -n -i "short|long|tier" src/sase/memory/assets/memory-directory-map.prompt.md' still shows lines 19 ('canonical short and long notes'), 54 ('type: short | long'), and 55-56 ('core (short) notes', 'reference (long) notes'), while lines 81-82 now say Core/Reference memory lane; 'git log -1 -- src/sase/memory/assets/memory-directory-map.png' is still e4ed0cbc8, predating both renames. Impact: the shipped infographic now teaches retired short/long vocabulary AND retired Tier 1/Tier 2 region labels that no longer exist anywhere else in the repo. The single re-render should discharge both renames at once. Recorded as a PROPOSED FOLLOW-UP on phase bead sase-vk.3 (note 2).

## Lineage

```mermaid
flowchart TD
    n0["sase-te: memory-directory-map.png and its prompt still label memory tiers short/long after the core/reference rename [ready]"]
```
