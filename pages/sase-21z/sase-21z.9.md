# Bead: sase-21z.9 — Turn index drift into exact deltas through the change cursor

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.9` · **Size:** medium
**Created:** 2026-12-21 08:52:09 EST · **Closed:** 2026-12-21 14:32:51 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

cursor-adapter: move the core revision pin, add a thin changes_since facade, and change the Agents token rule from "index drift means skip" to "index drift means a cursor query, then exact deltas"; overflow re-anchors with one Tier-1 load.

## Notes

[2026-12-21T19:11:47Z · sase-21z.9] PROPOSED FOLLOW-UP: Resolve the pre-existing Symvision gate failures — ToolRun 0f9500511de3970647e88b8c02bec484 reports five stale sase-bob URI pragma errors and the same invocation reproduces them on clean base def619b3eb; existing task sase-20b tracks the stale external-clone behavior. With the current linked sase-bob checkout, Symvision exposes a separate _row_needs_live_watch private cross-file import, also reproduced on clean base; no matching bead was found.

[2026-12-21T19:32:51Z · sase-21z.9] Implemented cursor-backed index drift routing, schema-checked facade, bounded exact deltas with overflow re-anchor, docs and core pin update. Verified ToolRun 4398ba08c2726b6e81fb0ab5888270b6 (69 affected tests including mounted index-only real-timer p95_3s case), mypy and other check gates pass, and git diff --check is clean.  remains blocked by the pre-existing Symvision _row_needs_live_watch private import, reproduced on clean base and recorded as a proposed follow-up; epic-symbol check reports no entries.

## Dependencies

- **Blocks:** [sase-21z.10](sase-21z.10.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-21z.4](sase-21z.4.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-21z.7](sase-21z.7.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-21z.8](sase-21z.8.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.9/README.md) | [sase-21z.9](sase-21z.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e5749d1`](https://github.com/sase-org/sase/commit/e5749d15ae01bc3abe136f24128b5abcffbefd2d) | feat(ace): route agent index drift through change cursor | [sase-21z.9](sase-21z.9.md) | 2026-12-21 14:35:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.9][1] | Verify phase scope, recorded follow-up, and close readiness | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.9/README.md

<!-- sase:referenced-by:end -->
