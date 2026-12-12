# Bead: sase-1xa — Make Footprint's deletion list trustworthy before it opens on Dec 26

[Bead Pages](../README.md) / sase-1xa

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m6.md) · **Assignee:** `sase-1xa.land`
**Created:** 2026-12-12 09:54:52 EST · **Closed:** 2026-12-12 13:16:53 EST
**Plan:** [202612/footprint\_evidence\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/footprint_evidence_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md

<!-- sase:links:end -->

## Description

Before 2026-12-26, every catalogued TUI key is recorded under its own catalog ID, the Cold lens lists no feature whose use Footprint could not see, area cards show real usage, macros in generated prompts stop counting as yours, and an agent that invents a bead verb is told the right command.

## Notes

[2026-12-12T17:35:51Z · sase-1xa.land] LANDING REVIEW (land agent, master 4420f8a9ff, sase-core eb22ee7b): read every phase note and all four commits against the plan. The core rules, declared scopes, aliases, Copy-as and command-line seams, area cards, verb hints, dialog catalog, macro actor, and docs all match it; 181 tests in tests/footprint and the bead hint tests pass. The 2026-12-26 Cold dry run (everyone, 60d, copy of athena's ledger) gives 1500 rows, down from 2599: 0 scheduler jobs, 0 config leaves, 0 tui:copy.*, 0 IDs marked measured_from, and 0 mode keys in dead-paths. unchanged_settings = drop is honored. No later commit needs integration: 4420f8a9ff touches no Footprint code and its core pin contains cb4ddab1.

REMAINING EPIC WORK, going to a tale: (1) about two dozen Cold rows can be used by a click, a picker row, or a shared key that no seam records, so the goal 'lists no feature whose use Footprint could not see' is not met yet. Examples: tui:app.*_filters, tui:app.cycle_artifacts_split, tui:app.toggle_node_panel, tui:app.pick_agents_tab, tui:saved_query.*. (2) An area card whose rows are all not measured says 'No unused features in this area.'; sase footprint show config.ace does this with 618 rows not measured.

FOLLOW-UP TRIAGE: sase-1xa.1 #1 -> +1 on sase-1vv. sase-1xa.2 #1 custom-mode action keys -> new bug sase-1xf. sase-1xa.2 #2 dead Enter -> new bug sase-1xg, reproduced on Machines and also on Snippets, which the phase had not tested. sase-1xa.3 #1 -> +1 on sase-1v2. sase-1xa.3 #2 too_new sentence -> already fixed by sase-1xa.4, no bead. sase-1xa.4 #2 shard timings drift -> declined, 4420f8a9ff already refreshed the table and tests/test_test_shards.py passes. sase-1xa.4 #3 -> +1 on sase-1ht. Closed sase-1x7 and sase-1x9 as verified; sase-1x8 was already closed.

[2026-12-12T18:16:53Z · sase-1xa.land] Landing complete. The land agent's review (note #1, master 4420f8a9ff) checked all four phases against the code and left two gaps; plan:202612/footprint_unseen_clicks.md closes both. (1) Every path it listed now records the command it runs, once per gesture and only when it acted: clicks on the five Artifacts filter bars, the Agent pane bar, the Agents info-row query, the split badge, the rail/zoom chip, the tab overflow chip, the memory time strip, the capacity chip, the Archive shelf and Inbox pulse; Ctrl+J/Ctrl+K inside a filter; both saved-query pickers; the Show new project and gate Submit buttons plus gate form submit; and the retry, chat, accept and Enter keys that hand over to a remote command. Two more hand-overs of the same kind are covered: Enter or l on a focused Inbox pulse, and Enter on a filter that matches only Archive runs. overlay.yml restarts the clock at 2026-12-13 for each newly repaired ID. (2) An area card with no unused rows but some unmeasured ones now says 'No measured feature in this area is unused.'; confirmed with sase footprint show config.ace (618 not measured). Verification: sase tool run check succeeded, run 486ad79fc79619a4979466cd32afade9; Statistics Footprint goldens unchanged (6 captured, 0 updated); epic-symbols lists nothing. The 2026-12-26 Cold dry run gives 1476 rows (2599 before the epic, 1500 at review) with no auto, config, or marked row; counts are on sase-1p8.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1xa.1](sase-1xa.1.md) | Evidence rules and macro origin in sase-core | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [sase-1xa.2](sase-1xa.2.md) | Record every TUI key under its catalog ID | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [sase-1xa.3](sase-1xa.3.md) | Real area cards and bead verb hints | ✓ closed | small | 2026-12-12 | 1 | 1 |
| [sase-1xa.4](sase-1xa.4.md) | Re-baseline broken evidence, complete the catalog, and prove the Dec 26 list | ✓ closed | medium | 2026-12-12 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1xa: Make Footprint's deletion list trustworthy before it opens on Dec 26 [closed]"]
    n1["sase-1xa.1: Evidence rules and macro origin in sase-core [closed]"]
    n2["sase-1xa.2: Record every TUI key under its catalog ID [closed]"]
    n3["sase-1xa.3: Real area cards and bead verb hints [closed]"]
    n4["sase-1xa.4: Re-baseline broken evidence, complete the catalog, and prove the Dec 26 list [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xa.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.1/README.md) | [sase-1xa.1](sase-1xa.1.md) | 1 |
| [bbugyi200.athena.sase-1xa.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.2/README.md) | [sase-1xa.2](sase-1xa.2.md) | 1 |
| [bbugyi200.athena.sase-1xa.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md) | [sase-1xa.3](sase-1xa.3.md) | 1 |
| [bbugyi200.athena.sase-1xa.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md) | [sase-1xa.4](sase-1xa.4.md) | 1 |
| [bbugyi200.athena.sase-1xa.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xa.land.md) | [sase-1xa](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@cb4ddab`](https://github.com/sase-org/sase-core/commit/cb4ddab19916e895865d3478b0658b64ba3e64f2) | feat(footprint): report only features whose non-use is observable | [sase-1xa.1](sase-1xa.1.md) | 2026-12-12 10:43:10 EST |
| sase | [`eacf94d`](https://github.com/sase-org/sase/commit/eacf94d417a5937b89de9c39b9ce20f7c84307ce) | fix(footprint): render real area cards and hint invented bead verbs | [sase-1xa.3](sase-1xa.3.md) | 2026-12-12 10:48:06 EST |
| sase | [`79ade3e`](https://github.com/sase-org/sase/commit/79ade3e406550776fc9255977bcac64c5793c180) | fix(footprint): record every TUI key under its catalog ID | [sase-1xa.2](sase-1xa.2.md) | 2026-12-12 11:21:49 EST |
| sase | [`7216725`](https://github.com/sase-org/sase/commit/7216725c1a10ef8ed25cf5ae37d8f1e2754ae5a6) | fix(footprint): keep features with broken evidence off the deletion list | [sase-1xa.4](sase-1xa.4.md) | 2026-12-12 12:21:32 EST |
| sase | [`5362956`](https://github.com/sase-org/sase/commit/5362956b843682de440d085ec5bd848539d593b8) | fix(footprint): record clicks, picks, and shared keys that run a command | [sase-1xa](README.md) | 2026-12-12 13:19:32 EST |
| sase--plans | [`sase--plans@44cc17b`](https://github.com/sase-org/sase--plans/commit/44cc17b8dad96b656894877729a3c043307c2aef) | chore(plans): mark footprint\_evidence\_fixes done | [sase-1xa](README.md) | 2026-12-12 13:20:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xa.1][1] | Need epic context and notes | 1 |
| read-by | [agent:sase-1xa.2][2] | Phase recorder closes these; need details | 1 |
| read-by | [agent:sase-1xa.3][3] | Parent epic context and notes | 2 |
| read-by | [agent:sase-1xa.4][4] | Phase handoff notes for sase-1xa.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md

<!-- sase:referenced-by:end -->
