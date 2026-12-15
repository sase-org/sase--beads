# Bead: sase-1ec — Add a decisions strand: memory history is git-derived and its index is a disposable cache

[Bead Pages](../README.md) / sase-1ec

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.land` · **Size:** small
**Created:** 2026-10-01 15:28:30 EDT

## Description

\## Memory update

- **Path:** `sase/memory/decisions/`

Add a decisions strand (e.g. memory-history-is-git-derived) recording that git is the only store for memory and instruction-file history, and that the sase-core memory_history per-scope snapshot under the cache dir is a disposable, incremental metadata index that can always be rebuilt from git. Cite plan:202609/memory_history.md (sections 2 and 5.3), the credible alternative (a separate history store or an append-only event log), its cost (a cold rebuild on cache loss, plus the honest-state labels for shallow and untracked files), and the condition that would reopen it (history that must outlive git, e.g. a squashed or rewritten history).

## Lineage

```mermaid
flowchart TD
    n0["sase-1ec: Add a decisions strand: memory history is git-derived and its index is a disposable cache [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3c.grk][1] | Need follow-up beads from memory-history epic that affect TUI design | 1 |
| read-by | [agent:research.3c.mus][2] | Need open follow-up scope for TUI history design to avoid duplicating planned work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.mus/README.md

<!-- sase:referenced-by:end -->
