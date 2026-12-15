# Bead: sase-1wv.5 — Recast artifact\_links around what works and rehome repos\_vs\_directories

[Bead Pages](../README.md) / [sase-1wv](README.md) / sase-1wv.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8p.plan` · **Assignee:** `sase-1wv.5` · **Size:** medium
**Created:** 2026-12-08 18:45:01 EST · **Closed:** 2026-12-08 19:43:14 EST
**Plan:** [202612/sase\_blog\_anchor\_fold\_cut.md](https://github.com/sase-org/sase--plans/blob/main/202612/sase_blog_anchor_fold_cut.md)

## Description

artifacts: recast artifact_links around what works, with a dated disclaimer, per artifact_links_anchor, and fold repos_vs_directories with a present-tense claim.

## Notes

[2026-12-09T00:42:54Z · sase-1wv.5] PROPOSED FOLLOW-UP: (docs) plan "## Referenced By" tables stopped 2026-09-10 but docs still promise them — the plans sidecar's last commit touching a "## Referenced By" heading is 356d2b9cf (2026-09-10) and 0 of the 671 plans from 2026-10..2026-12 carry one, yet docs/reference/artifact-links.md "Rendering" still says automatic prompt citations and audited reads render at the bottom in "## Referenced By". Either document that the link-v2 fence retired those tables or restore the renderer; related to bug sase-1qy (unconverted legacy Referenced By backlog), which does not cover the docs claim.

[2026-12-09T00:43:14Z · sase-1wv.5] Applied artifact_links_anchor = yes via bob records update only. artifact_links: seed -> anchor (section plan) with a verdict note citing Bryan's annotation, a dated what-works note (re-measured read-only from apollo's link aggregate, 52,364 rows: 13,642 commit-trailer projections, 13,232 agent->bead implements, 13,417 audited reads, 1,237 plan->bead implements with complete coverage since 2026-08, 1,140 manual related; sase artifact read 6,697 calls via footprint), a dated disclaimer note (launched 0 rows; prompt_prose 0 and cites 261->131->32->7->1 by plan month; research lineage keyed on __a/__b with 0 derived rows after 2026-09, sase-15r; plan Referenced By last touched 2026-09-10; 2,037 outbox + 25 parked; TUI follow-link 0/link-marked 0/relations-panel 1; doctor figures kept as labeled 2026-12-08 research numbers, not re-run; sase-yy/sase-w3 in progress, sase-17s ready), a PROPOSED CLAIM built around what works with a one-line disclaimer, and the worked-example demotion option. repos_vs_directories: seed -> fold -> Artifact Links (section plan) with a verdict note keeping Bryan's design-decision framing, a checked-facts note (sidecar repos shipped as <project>--<role>; custom document roles under repos.sidecar.custom; provider owns layout once per project; sdd.storage/sdd.version_controlled removed; attachments-private is the only private sidecar; answers his 2026-11-22 association question), and a present-tense PROPOSED CLAIM. All facts checked against docs/, src/sase/artifact_links/, sase/sase.yml, gh repo visibility, and the aggregate; no repair/migration/import/doctor commands run. bob-vault-sync committed and pushed 606925718; bob records check reports 0 errors, 0 warnings. One PROPOSED FOLLOW-UP recorded (docs still promise plan Referenced By tables).

## Dependencies

- **Depends on:** [sase-1wv.4](sase-1wv.4.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [sase-1wv.6](sase-1wv.6.md) ✓ · ⧖ 2026-12-08

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wv.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
