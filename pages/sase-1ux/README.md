# Bead: sase-1ux — Make failed agent sessions and clans unmistakable

[Bead Pages](../README.md) / sase-1ux

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1f4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1f4.md) · **Assignee:** `sase-1ux.land`
**Created:** 2026-11-22 08:33:06 EST · **Closed:** 2026-11-22 16:19:32 EST
**Plan:** [202611/failed\_clan\_visibility.md](https://github.com/sase-org/sase--plans/blob/main/202611/failed_clan_visibility.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/failed_clan_visibility.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202611/failed_clan_visibility.md

<!-- sase:links:end -->

## Description

When an agent session or clan stops on a failure, every Agents-tab surface says so: the row, the BY_STATUS section, the count chips, the waves and jump strips, and the detail panels all read FAILED and agree with each other. The cause and the next step are one glance away. A staged handoff the host refused to adopt shows as NOT ADOPTED, never as a phantom RUNNING with a ticking clock.

## Notes

[2026-11-22T20:42:30Z · sase-1ux.land] LAND TRIAGE (sase-1ux.land): PROPOSED FOLLOW-UP outcomes. (1) sase-1ux.2 #1 dead-pid gate audit -> new task sase-1v0 (bug, large; related sase-1so). (2) sase-1ux.3 #1 six clean-base check failures -> declined as a new task: at HEAD 1d4f456f41 the system-clock display audit, monitor-settlement replay, and both artifact-marker mutation audits pass (fixed by later commits); the terminology audit is sase-1uy and the project-display audit is sase-1uz. (3) sase-1ux.4 #1 / sase-1ux.5 #2 terminology guard (sase-1uy) -> CAUSED BY THIS EPIC: 1c4c89f6b4's notification-gates.md trim introduced the literal guarded phrases; fixed by the land agent's doc rewording (terminology tests 3 passed) and sase-1uy closed. sase-1uw (6,158-word cap) also closed as fixed by 1c4c89f6b4 (page now 5,662 words, check_docs clean). (4) sase-1ux.4 #2 / sase-1ux.5 #1 project metadata audit -> duplicate of sase-1uz, corroborated with a +1 (reproduced at HEAD). (5) sase-1ux.4 #3 cause-chip drop not recomputed on first paint/resize -> CAUSED BY THIS EPIC, kept as epic work in the landing tale (also normalizes the per-row render-key width so only chip-capable rows key on viewport width). (6) sase-1ux.4 #4 FinalizerInventoryWorkerResult GC leftover -> new task sase-1v2 (flake; 3/3 serial reruns passed). Plan out-of-scope list: owner-index leaks -> new task sase-1v1 (bug, medium; 4 orphaned entries on athena, related sase-1ra.8); sase-core rollup port -> new task sase-1v3 (feature, large); WAITING-blocked row marker -> declined, the clan callout's 'blocks' line covers the clan view and no surface showed a need; bulk-dismissed failure notifications -> declined, the epic made the Agents tab itself carry FAILED state so a dismissed notification no longer hides the failure, and no concrete remedy was proposed.

[2026-11-22T21:19:32Z · sase-1ux.land--1] The land agent verified all five phases against source and commits (sase-core 1fb9701f contained in the sase-core-revision.txt pin, plus sase 1c4c89f6b4, 3dc72ddd4c, 623c826812, 1d4f456f41); reviewed 15 concurrent commits, no conflicts; fixed the epic-caused terminology regression (sase-1uy) and recorded follow-up triage in the LAND TRIAGE note; this landing tale added row_has_droppable_cause_chip, normalized the render-cache width key to chip-capable rows only, added a coalesced resize repatch of stale chip rows, plus 5 widget tests (all 13 pass in tests/ace/tui/widgets/test_agent_list_clan_cause_chip.py); sase tool run check run cd46068ea86e003d6c1915a2f38ef72a passed with only that KNOWN item outstanding; just symvision clean; pre-existing incident-golden drift (2x 120x40 NEEDS ATTENTION panel) filed as sase-1v4, reproduces on the clean tree, goldens left untouched.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1ux.1](sase-1ux.1.md) | Project held staged monitors as a first-class state in sase-core | ✓ closed | medium | 2026-11-22 | 1 | 1 |
| [sase-1ux.2](sase-1ux.2.md) | Consume the held state in sase and keep the held flag truthful | ✓ closed | medium | 2026-11-22 | 1 | 1 |
| [sase-1ux.3](sase-1ux.3.md) | One failure-aware session rollup that every surface consumes | ✓ closed | medium | 2026-11-22 | 1 | 1 |
| [sase-1ux.4](sase-1ux.4.md) | Failure signals on Agents-tab rows, waves, and jump strips | ✓ closed | medium | 2026-11-22 | 1 | 1 |
| [sase-1ux.5](sase-1ux.5.md) | NEEDS ATTENTION callout in session and clan detail panels, plus docs | ✓ closed | medium | 2026-11-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1ux: Make failed agent sessions and clans unmistakable [closed]"]
    n1["sase-1ux.1: Project held staged monitors as a first-class state in sase-core [closed]"]
    n2["sase-1ux.2: Consume the held state in sase and keep the held flag truthful [closed]"]
    n3["sase-1ux.3: One failure-aware session rollup that every surface consumes [closed]"]
    n4["sase-1ux.4: Failure signals on Agents-tab rows, waves, and jump strips [closed]"]
    n5["sase-1ux.5: NEEDS ATTENTION callout in session and clan detail panels, plus docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1ux.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ux.1/README.md) | [sase-1ux.1](sase-1ux.1.md) | 1 |
| [bbugyi200.athena.sase-1ux.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.2.md) | [sase-1ux.2](sase-1ux.2.md) | 1 |
| [bbugyi200.athena.sase-1ux.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ux.3/README.md) | [sase-1ux.3](sase-1ux.3.md) | 1 |
| [bbugyi200.athena.sase-1ux.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ux.4/README.md) | [sase-1ux.4](sase-1ux.4.md) | 1 |
| [bbugyi200.athena.sase-1ux.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ux.5/README.md) | [sase-1ux.5](sase-1ux.5.md) | 1 |
| [bbugyi200.athena.sase-1ux.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md) | [sase-1ux](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1fb9701`](https://github.com/sase-org/sase-core/commit/1fb9701f40b6609ec810326c0e78ee07722de26d) | feat(staged-handoff): project held staged monitors as first-class state | [sase-1ux.1](sase-1ux.1.md) | 2026-11-22 09:21:03 EST |
| sase | [`1c4c89f`](https://github.com/sase-org/sase/commit/1c4c89f6b41b981ad615a797cb0f49d393c82ab9) | feat(monitor): consume held staged-monitor state in sase | [sase-1ux.2](sase-1ux.2.md) | 2026-11-22 11:20:19 EST |
| sase | [`3dc72dd`](https://github.com/sase-org/sase/commit/3dc72ddd4c3fe4e6b1f16746151dbaf639083ecb) | feat(tui): unify failure-aware session rollups | [sase-1ux.3](sase-1ux.3.md) | 2026-11-22 12:51:38 EST |
| sase | [`623c826`](https://github.com/sase-org/sase/commit/623c826812eef397bd0912d1d1002682a7570d22) | feat(tui): show failure cause chips, times, and glyphs on Agents rows | [sase-1ux.4](sase-1ux.4.md) | 2026-11-22 14:14:48 EST |
| sase | [`1d4f456`](https://github.com/sase-org/sase/commit/1d4f456f41a3a4b20c237bbdcb322d8b8a01f03f) | feat(tui): add NEEDS ATTENTION callout to session and clan detail panels | [sase-1ux.5](sase-1ux.5.md) | 2026-11-22 15:23:57 EST |
| sase | [`4a058c8`](https://github.com/sase-org/sase/commit/4a058c8e98d2ae2fc8668581123d55877554a831) | docs(gates): reword retired shell spellings past the terminology guard | [sase-1ux](README.md) | 2026-11-22 15:53:09 EST |
| sase | [`fc397c4`](https://github.com/sase-org/sase/commit/fc397c469c9806db05fc396a5ab640bd8d69e16a) | feat(tui): recompute failed-clan cause-chip drop on resize | [sase-1ux](README.md) | 2026-11-22 16:16:16 EST |
| sase--plans | [`sase--plans@4189319`](https://github.com/sase-org/sase--plans/commit/4189319a6cca0cfa595c07eb8cc71317ee1ced29) | docs(plans): mark failed-clan-visibility epic plan done on sase-1ux close | [sase-1ux](README.md) | 2026-11-22 16:21:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ux.1][1] | Need epic scope and plan context | 1 |
| read-by | [agent:sase-1ux.5][2] | Need epic scope and plan | 1 |
| read-by | [agent:sase-1ux.land][3] | Need the parent link | 2 |
| read-by | [agent:sase-1ux.land--1][3] | Verify epic state before closing after landing tale | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ux.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ux.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md

<!-- sase:referenced-by:end -->
