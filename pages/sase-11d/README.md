# Bead: sase-11d — Prevent stale comment snapshots from erasing concurrent suffix updates

[Bead Pages](../README.md) / sase-11d

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.research.8.final` · **Size:** medium
**Created:** 2026-09-15 13:05:26 EDT

## Description

Research at sase 21c18cc34bda871773519abfb14982dec2826e87 independently reproduced a lost update through the real parser and set_comment_suffix on an isolated temporary ProjectSpec. Root cause: set_comment_suffix constructs an entire COMMENTS replacement from caller-supplied stale comments; update_patch_comments_field locks only the write. Zombie and workflow callers pass snapshot lists. Transform current state under the owner lock and preserve disjoint updates; cover stale caller lists and the analogous remove_comment_entry fast path. Keep shared domain semantics in Rust core or its existing owner API as required. This is bounded correctness work independent of lumberjack removal, not a scheduler redesign.

---

\## Bug

- **Location:** `src/sase/ace/comments/operations.py:set_comment_suffix, update_patch_comments_field, remove_comment_entry; src/sase/ace/scheduler/comments_handler.py; workflows_runner/starter.py`

Create a temporary Mailed Patch with Alice and Bob comment entries without suffixes. Parse it twice before writing. Call set_comment_suffix using snapshot A to give Alice a running_agent suffix. Call set_comment_suffix using stale snapshot B to give Bob a ZOMBIE error suffix. Reparse: Bob is ZOMBIE and Alice has no suffix; both writes returned True. Expected both suffixes to survive. This deterministic interleaving reproduced on 2026-09-15.

Concurrent hook-lane reconcilers can erase a running CRS marker or another comment update despite taking the ProjectSpec write lock. Production frequency and downstream duplicate launches were not measured.

## References

- file:explicit:34fed502c91727b663ab25af

## Lineage

```mermaid
flowchart TD
    n0["sase-11d: Prevent stale comment snapshots from erasing concurrent suffix updates [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.mus][1] | top-10 prioritization research | 1 |
| read-by | [agent:research.6j.cdx][2] | Confirm the final ten ranked bug tasks remain unfinished before publication | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md

<!-- sase:referenced-by:end -->
