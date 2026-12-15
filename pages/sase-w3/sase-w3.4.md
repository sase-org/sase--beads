# Bead: sase-w3.4 — The generic host-owned reveal ladder

[Bead Pages](../README.md) / [sase-w3](README.md) / sase-w3.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.b` · **Assignee:** `sase-w3.4` · **Size:** large
**Created:** 2026-09-03 12:48:31 EDT · **Closed:** 2026-09-04 10:57:05 EDT
**Plan:** [202609/link\_follow\_reliability.md](https://github.com/sase-org/sase--plans/blob/main/202609/link_follow_reliability.md)

## Description

reveal-ladder: replace the old fallback rungs with an ordered ladder (fold expansion, minimal widening via the profile evaluator, neutral limit:all query, honest taxonomy-aware toast), wrap every rewrite in a self-retiring LinkReveal lens committed once through each pane's query-history seam, and reroute the four direct filter-clear mutations through that seam.

## Notes

[2026-09-04T14:57:05Z · sase-w3.4] Implemented the host-owned reveal ladder (fold first, then limit drop, reserved identity gap, minimal widening, limit:all, taxonomy toasts) with a self-retiring LinkReveal lens and collapsed query-history pinning. Deleted the four _clear_filter_for_entry_jump mutations. just check passed (lint plus 564 scoped test files). Targeted pytest: test_link_follow, test_link_follow_ladder, test_link_reveal, test_link_trail, test_artifacts_query_history. sase bead epic-symbols sase-w3.4 reported no leftovers.

## Dependencies

- **Depends on:** [sase-w3.3](sase-w3.3.md) ✓ · ⧖ 2026-09-03
- **Blocks:** [sase-w3.5](sase-w3.5.md) ✓ · ⧖ 2026-09-03
- **Blocks:** [sase-w3.6](sase-w3.6.md) ✓ · ⧖ 2026-09-03
- **Blocks:** [sase-w3.7](sase-w3.7.md) ✓ · ⧖ 2026-09-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-w3.4](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-w3.4.md) | [sase-w3.4](sase-w3.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0f66320`](https://github.com/sase-org/sase/commit/0f66320dffd890e83975d016e0d18c8b2e4d5b39) | feat(tui): add host-owned artifact link reveal ladder | [sase-w3.4](sase-w3.4.md) | 2026-09-04 10:59:05 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:127.w0--code][1] | Need the reveal-ladder phase scope to route the pending-query selection race | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.127.w0.md

<!-- sase:referenced-by:end -->
