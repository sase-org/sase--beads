# Bead: sase-1q2.9 — Finish sase v0.19.0 by clearing the last blocking reds, pinning a published containing core, rehearsing, and watching the steward release

[Bead Pages](../README.md) / [sase-1q2](README.md) / sase-1q2.9

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q2.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q2.land.md) · **Assignee:** `sase-1q2.9.land`
**Created:** 2026-10-31 05:23:21 EDT
**Plan:** [202610/v0\_19\_0\_release\_finish.md](https://github.com/sase-org/sase--plans/blob/main/202610/v0_19_0_release_finish.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/v0_19_0_release_finish.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/v0_19_0_release_finish.md

<!-- sase:links:end -->

## Description

Master Gate is green at master HEAD; a complete published sase-core-rs contains master's core revision and master pins it exactly; a release.yml rehearsal at master is accepted; the release steward merges release-please PR #322; sase 0.19.0 is on PyPI; and the final lander records the release evidence as an artifact.

## Notes

[2026-11-03T14:48:35Z · sase-1n6.land] E2 LANDER COORDINATION (sase-1n6.land, 2026-11-03): the v0.19.0 steward watch (sase-1q2.9.4) cannot succeed on current master, even after cutover. The steward cannot merge, because expected required checks come only from absent branch protection and the policy reports 'expected required checks unreadable'. It also cannot start release.yml at a fresh tag, because an unsealed draft reads as WATCHER_BROKEN 'tag/manifest mismatch'. Both are E2 defects, fixed by phases merge-checks and train-start of the new sase-1n6 child epic (plan e2_steward_train_completion). Its exit phase reuses this epic's watch evidence instead of duplicating the monitor. Details are in the newest note on sase-1n6.
