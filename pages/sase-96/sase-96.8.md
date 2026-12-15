# Bead: sase-96.8 — Close the remaining temp-scratch leaks sase-96 relocated but did not stop

[Bead Pages](../README.md) / [sase-96](README.md) / sase-96.8

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-96.8.land`
**Created:** 2026-07-25 14:15:05 EDT · **Closed:** 2026-07-26 06:57:36 EDT
**Plan:** [202607/managed\_tmp\_reaping.md](https://github.com/sase-org/sase--plans/blob/main/202607/managed_tmp_reaping.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/managed_tmp_reaping.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/managed_tmp_reaping.md

<!-- sase:links:end -->

## Description

Nothing sase runs leaves unbounded scratch behind: the agent-launch prompt file lands in a reapable managed subdirectory instead of the bare $SASE_TMPDIR root, both sase-owned temp roots are reaped on a bounded horizon, the test suite can no longer write into the developer's real managed root, the sase-github handoff diffs and sase-core Rust test directories clean up after themselves, the 94k stale entries stuck in the managed root are reclaimed, and epic sase-96 is closed out.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4n.final][1] | Verify who closed a bead while its launch was queued (closed-bead guard evidence) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4n.final/README.md

<!-- sase:referenced-by:end -->
