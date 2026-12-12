# Bead: sase-1x4.7 — Agents tab escalation chip and withheld-boundary routes

[Bead Pages](../README.md) / [sase-1x4](README.md) / sase-1x4.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6f.plan.md) · **Assignee:** `sase-1x4.7` · **Size:** medium
**Created:** 2026-12-11 20:38:05 EST · **Closed:** 2026-12-12 01:38:16 EST
**Plan:** [202612/escalation\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

## Description

agents-tab-surfaces: show escalated successors and their withheld questions or plans in the TUI with Stop and Ask-now routes; viewing never launches.

## Notes

[2026-12-12T06:38:16Z · sase-1x4.7] Agents-tab escalation chip, withheld-boundary panel (Stop/Ask now), and fail-open banners landed. Verified: lineage/launched successor chip keeps RUNNING; reserved predecessor unlabeled; Enter opens view-only panel; Stop kills successor without cancelling; Ask now cancels, publishes original questions/plan gate, then stops successor; question/plan titles show escalation_unavailable; visual golden agent_escalation_panel_80x24; sase tool run check 64ec8d350959cca8543feedea4603638 passed; epic-symbols clean.

## Dependencies

- **Depends on:** [sase-1x4.5](sase-1x4.5.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.7/README.md) | [sase-1x4.7](sase-1x4.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0bb2abe`](https://github.com/sase-org/sase/commit/0bb2abeb3903f29a20828f363a8ccd99d8d44d8a) | feat(tui): surface escalation chip and withheld-boundary routes | [sase-1x4.7](sase-1x4.7.md) | 2026-12-12 01:40:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.7][1] | Need the phase scope, design file, notes, and DECISIONS | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.7/README.md

<!-- sase:referenced-by:end -->
