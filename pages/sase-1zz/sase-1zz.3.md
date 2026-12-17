# Bead: sase-1zz.3 — Repair release.yml, steward draft/merge-commit handling, and bump sase-core pin

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.3` · **Size:** medium
**Created:** 2026-12-17 16:41:35 EST · **Closed:** 2026-12-17 18:21:10 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

train-and-steward-fixes: fix release.yml stash directory upload and missing contents:write permissions on exercise and confirm-install, fix _release_watch_actions.py draft lookup and _release_watch_facts.py merge_commit_sha handling, bump sase-core-revision.txt to include steward-core-fix, and add contract and end-to-end steward tests.

## Notes

[2026-12-17T23:21:10Z · sase-1zz.3] Fixed release artifact upload and stash gating, added release-token permissions, used paginated draft lookup and merge_commit_sha for train identity, and pinned sase-core at the steward-fix commit. Verified with sase tool run check (exit 0) and no remaining epic symbols.

## Dependencies

- **Depends on:** [sase-1zz.1](sase-1zz.1.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1zz.4](sase-1zz.4.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.3/README.md) | [sase-1zz.3](sase-1zz.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a5e4b81`](https://github.com/sase-org/sase/commit/a5e4b812ca32dfc1d65b22c5d850603850d22fd2) | fix(release): repair release workflow and steward train facts | [sase-1zz.3](sase-1zz.3.md) | 2026-12-17 18:22:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zz.3][1] | Need the phase scope, design file, prior notes, and governing decisions | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.3/README.md

<!-- sase:referenced-by:end -->
