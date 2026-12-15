# Bead: sase-1af — Group scheduled routines by declaring source in Services navigation

[Bead Pages](../README.md) / sase-1af

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.1v` · **Assignee:** `sase-1af.land`
**Created:** 2026-09-26 07:23:38 EDT · **Closed:** 2026-09-26 12:59:29 EDT
**Plan:** [202609/routine\_source\_nav\_sections.md](https://github.com/sase-org/sase--plans/blob/main/202609/routine_source_nav_sections.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/routine_source_nav_sections.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/routine_source_nav_sections.md

<!-- sase:links:end -->

## Description

Make user, plugin, and builtin routines immediately findable in distinct, reliable Services nav sections while preserving fast navigation and visible health.

## Notes

[2026-09-26T15:30:29Z · sase-1af.land] LANDING INTERRUPTED: Core commit 3568b38 and sase commits 6f18d2829, 880f1f863, bd83d3e60 implement the declaration contract, Python projection, source panels, badges, folding, and docs. Drift audit since the first sase commit found only separate changes to core pin, schema, ace docs, styles, and default config; the current pin 9f86897 contains 3568b38, and no later commit changed Services source logic. Remaining epic work: phase .4 did not cover 100x30 or Builtin-only Services PNGs, the old Services visual fixture has no routine_origins so does not exercise source groups/folding/health, and phase notes provide no key-to-paint/idle trace comparison. A child epic plan, sase_plan_services_source_visual_completion.md, scopes only that visual/performance completion and will parent to sase-1af. FOLLOW-UP TRIAGE: .1 note #1 is existing ready task sase-1an; independently corroborated with +1 from core HEAD. .2 note #1, .3 note #1, and .4 note #1 are the same stale-whitelist instance: three closed sase-19x.4 entries already assigned in active sase-19x notes #2-#5 and task sase-o7; sase-19f entries have gone; two sase-18i entries are keyed to that still-open epic, so no new task or duplicate +1. .3 note #2 is one loaded-host full-lane timeout after intended selection escalation, with no failing node or repeat on unchanged tree; declined as insufficient evidence of a distinct reproducible defect, and this child will report its own just check outcome. .4 note #2 is remaining sase-1af work, not a separate task. Do not close sase-1af until the child epic lands, then rerun epic-symbols, close, symvision, and mark this plan done.

[2026-09-26T16:59:29Z · sase-1af.5.land] Rechecked after sase-1af.5 closed. All four phases and the child epic are closed. The linked plan's four phases match those beads, and the visual gap named in the interrupted landing note (100x30, Builtin-only, routine origins, key-to-paint) is the work sase-1af.5 verified in 8c9653df0. epic-symbols for sase-1af: none. No parent bead.

Post-child commits after bd83d3e60, excluding 8c9653df0: 4ef716648 (proc-rename test repair), 221d72a13 (agent node-finder; fold results unchanged), 9e8a65ad2 (verdict receipts), and e922c424e (prompt model-shortcut completion). None change Services source membership, panel order, health badges, or the new goldens, so no further integration.

Earlier child follow-ups stay as the interrupted landing note triaged them: sase-1an holds the sase-core clippy report; the old sase-19x.4 Justfile exemptions are gone; sase-18i exemptions stay keyed to that open epic; the full-lane timeout was declined for lack of a failing node. The new sase-1af.5.1 rule-7 card_blocks report was not caused by this epic. It was corroborated on sase-1ad (+1 --verified-after-close, bead reopened) and recorded on in-progress sase-19x, whose phase .9 claimed the flag removal that never landed. tools/check_feature_flags now exits 0, with only an in-flight rule 8 warning for sase-1ar.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1af.1](sase-1af.1.md) | Establish routine and job declaring-source contract | ✓ closed | medium | 2026-09-26 | 1 | 1 |
| [sase-1af.2](sase-1af.2.md) | Consume source metadata and expose it consistently | ✓ closed | medium | 2026-09-26 | 1 | 1 |
| [sase-1af.3](sase-1af.3.md) | Build source-based Services nav sections | ✓ closed | medium | 2026-09-26 | 1 | 1 |
| [sase-1af.4](sase-1af.4.md) | Make dense builtin navigation calm and observable | ✓ closed | medium | 2026-09-26 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1af: Group scheduled routines by declaring source in Services navigation [closed]"]
    n1["sase-1af.1: Establish routine and job declaring-source contract [closed]"]
    n2["sase-1af.2: Consume source metadata and expose it consistently [closed]"]
    n3["sase-1af.3: Build source-based Services nav sections [closed]"]
    n4["sase-1af.4: Make dense builtin navigation calm and observable [closed]"]
    n5["sase-1af.5: Complete Services source-panel visual and performance verification [closed]"]
    n6["sase-1af.5.1: Cover Services source panels and verify visual and navigation cost [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n5 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-1af.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1af.1/README.md) | [sase-1af.1](sase-1af.1.md) | 1 |
| [bbugyi200.apollo.sase-1af.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1af.2.md) | [sase-1af.2](sase-1af.2.md) | 1 |
| [bbugyi200.apollo.sase-1af.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1af.3.md) | [sase-1af.3](sase-1af.3.md) | 1 |
| [bbugyi200.apollo.sase-1af.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1af.4/README.md) | [sase-1af.4](sase-1af.4.md) | 1 |
| [bbugyi200.apollo.sase-1af.5.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1af.5.1/README.md) | [sase-1af.5.1](sase-1af.5.1.md) | 1 |
| [bbugyi200.apollo.sase-1af.5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1af.5.land/README.md) | [sase-1af.5](sase-1af.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@3568b38`](https://github.com/sase-org/sase-core/commit/3568b38d00ae0656ce92704d409612ba23357e84) | feat(axe): add declaring-source contract to AXE inventory entries | [sase-1af.1](sase-1af.1.md) | 2026-09-26 07:51:53 EDT |
| sase | [`6f18d28`](https://github.com/sase-org/sase/commit/6f18d282928335b49ab9000a7fa38c2a4f62a927) | feat(axe): expose routine declaring source through config, CLI, and Services | [sase-1af.2](sase-1af.2.md) | 2026-09-26 08:50:24 EDT |
| sase | [`880f1f8`](https://github.com/sase-org/sase/commit/880f1f863e824f1009217e782deef7ec4b58c5ab) | feat(axe): add source-based Services nav panels | [sase-1af.3](sase-1af.3.md) | 2026-09-26 10:28:59 EDT |
| sase | [`bd83d3e`](https://github.com/sase-org/sase/commit/bd83d3e6075770b58fd46d0c1e088fbde74bbced) | feat(axe): calm dense builtin navigation with health badges and first-sight folding | [sase-1af.4](sase-1af.4.md) | 2026-09-26 11:16:41 EDT |
| sase | [`8c9653d`](https://github.com/sase-org/sase/commit/8c9653df004cd3592cc81ef39d30e1410a1b7ff2) | test(ace): add services panels PNG snapshot coverage with explicit routine origins | [sase-1af.5.1](sase-1af.5.1.md) | 2026-09-26 12:33:05 EDT |
| sase--plans | [`sase--plans@d3e7e96`](https://github.com/sase-org/sase--plans/commit/d3e7e96f90eefb0525a233a776033e139b6ce0bc) | docs(plans): mark landed Services source epics done | [sase-1af.5](sase-1af.5.md) | 2026-09-26 13:07:04 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1af.4][1] | epic status | 1 |
| read-by | [agent:sase-1af.5.land][2] | Recheck parent descendants and notes after child epic close | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1af.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1af.5.land/README.md

<!-- sase:referenced-by:end -->
