# Bead: sase-8x — Remove multiple beads atomically

[Bead Pages](../README.md) / sase-8x

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8x.land`
**Created:** 2026-07-24 14:32:59 EDT · **Closed:** 2026-07-24 15:27:01 EDT
**Plan:** [202607/multi\_bead\_rm.md](https://github.com/sase-org/sase--plans/blob/main/202607/multi_bead_rm.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/multi_bead_rm.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/multi_bead_rm.md

<!-- sase:links:end -->

## Description

`sase bead rm` accepts one or more bead IDs, removes the requested beads and their descendant cascades in one atomic operation, and behaves consistently through the Rust fast path and Python compatibility path.

## Notes

[2026-07-24T19:37:41Z · bryanbugyi34@gmail.com] COMMIT: b8fbc9b3

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-8x.1](sase-8x.1.md) | Atomic batch removal in sase-core | ✓ closed | medium | 2026-07-24 | 1 | 1 |
| [sase-8x.2](sase-8x.2.md) | Python CLI contract, documentation, and end-to-end coverage | ✓ closed | medium | 2026-07-24 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-8x: Remove multiple beads atomically [closed]"]
    n1["sase-8x.1: Atomic batch removal in sase-core [closed]"]
    n2["sase-8x.2: Python CLI contract, documentation, and end-to-end coverage [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8x.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8x.1/README.md) | [sase-8x.1](sase-8x.1.md) | 1 |
| [bbugyi200.athena.sase-8x.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8x.2/README.md) | [sase-8x.2](sase-8x.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@194d408`](https://github.com/sase-org/sase-core/commit/194d408d7f6a3078f6a91e1101f727ae15604b74) | feat(beads): add atomic batch removal (sase-8x.1) | [sase-8x.1](sase-8x.1.md) | 2026-07-24 14:42:49 EDT |
| sase | [`fed1886`](https://github.com/sase-org/sase/commit/fed18866e1738bee92fbdb9587ca261bfa895e26) | feat(beads): support atomic multi-bead removal (sase-8x.2) | [sase-8x.2](sase-8x.2.md) | 2026-07-24 15:06:33 EDT |
