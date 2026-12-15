# Bead: sase-9x — Make bead event-stream merges stable under rebase replay

[Bead Pages](../README.md) / sase-9x

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-9x.land`
**Created:** 2026-07-27 06:37:04 EDT · **Closed:** 2026-07-27 09:44:35 EDT
**Plan:** [202607/bead\_merge\_replay\_stability.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_merge_replay_stability.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/bead_merge_replay_stability.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/bead_merge_replay_stability.md

<!-- sase:links:end -->

## Description

Concurrent bead writers in every plans-sidecar clone converge without human intervention: a multi-commit rebase replays to completion, derived bead files stay byte-stable across the Rust and Python writers, unpushed bead commits are never discarded, and recurring sync failure is surfaced as a health signal instead of surfacing as a hand-resolved merge conflict.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-9x.1](sase-9x.1.md) | Position-independent event identity and replay-stable stream merge | ✓ closed | large | 2026-07-27 | 1 | 1 |
| [sase-9x.2](sase-9x.2.md) | Byte-identical JSONL encoding across both store writers | ✓ closed | small | 2026-07-27 | 1 | 1 |
| [sase-9x.3](sase-9x.3.md) | Never discard unpushed bead commits during workspace preparation | ✓ closed | small | 2026-07-27 | 1 | 1 |
| [sase-9x.4](sase-9x.4.md) | Eliminate the sticky failure loop that deepens divergence | ✓ closed | medium | 2026-07-27 | 1 | 1 |
| [sase-9x.5](sase-9x.5.md) | End-to-end multi-commit replay regression coverage | ✓ closed | medium | 2026-07-27 | 1 | 1 |
| [sase-9x.6](sase-9x.6.md) | Surface recurring bead sync failure as a health signal | ✓ closed | small | 2026-07-27 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-9x: Make bead event-stream merges stable under rebase replay [closed]"]
    n1["sase-9x.1: Position-independent event identity and replay-stable stream merge [closed]"]
    n2["sase-9x.2: Byte-identical JSONL encoding across both store writers [closed]"]
    n3["sase-9x.3: Never discard unpushed bead commits during workspace preparation [closed]"]
    n4["sase-9x.4: Eliminate the sticky failure loop that deepens divergence [closed]"]
    n5["sase-9x.5: End-to-end multi-commit replay regression coverage [closed]"]
    n6["sase-9x.6: Surface recurring bead sync failure as a health signal [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n5
    n2 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-9x.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-9x.1.md) | [sase-9x.1](sase-9x.1.md) | 1 |
| [bbugyi200.athena.sase-9x.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9x.2/README.md) | [sase-9x.2](sase-9x.2.md) | 1 |
| [bbugyi200.athena.sase-9x.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9x.3/README.md) | [sase-9x.3](sase-9x.3.md) | 1 |
| [bbugyi200.athena.sase-9x.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9x.4/README.md) | [sase-9x.4](sase-9x.4.md) | 1 |
| [bbugyi200.athena.sase-9x.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9x.5/README.md) | [sase-9x.5](sase-9x.5.md) | 1 |
| [bbugyi200.athena.sase-9x.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9x.6/README.md) | [sase-9x.6](sase-9x.6.md) | 1 |
| [bbugyi200.athena.sase-9x.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-9x.land.md) | [sase-9x](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@4376ec2`](https://github.com/sase-org/sase-core/commit/4376ec2d0adc16f5d6883010991d43b6fc05c372) | fix(beads): make event merges replay-stable (sase-9x.1) | [sase-9x.1](sase-9x.1.md) | 2026-07-27 07:08:20 EDT |
| sase | [`5993058`](https://github.com/sase-org/sase/commit/59930584cdf8a46d651d246cdaa763c88ada407e) | fix(beads): recover from transient sync divergence (sase-9x.4) | [sase-9x.4](sase-9x.4.md) | 2026-07-27 07:11:19 EDT |
| sase | [`19bb1ad`](https://github.com/sase-org/sase/commit/19bb1adc74f8194b0d451936f07e7291bb473723) | fix(bead): emit byte-identical JSONL from both store writers (sase-9x.2) | [sase-9x.2](sase-9x.2.md) | 2026-07-27 07:16:46 EDT |
| sase | [`0b51af9`](https://github.com/sase-org/sase/commit/0b51af99549e2a3cfbb1fc7201cb0faf9ba4a19a) | fix: preserve bead commits before sidecar workspace reset (sase-9x.3) | [sase-9x.3](sase-9x.3.md) | 2026-07-27 07:22:18 EDT |
| sase | [`87dd076`](https://github.com/sase-org/sase/commit/87dd076f28defadf254154e7c6dcb1bc23ac8d3f) | test(beads): cover deep managed sync replay (sase-9x.5) | [sase-9x.5](sase-9x.5.md) | 2026-07-27 08:03:53 EDT |
| sase | [`7538b93`](https://github.com/sase-org/sase/commit/7538b9395489ffc74de8c58525bd9cee2d870889) | feat(bead): report recurring managed-sync failures (sase-9x.6) | [sase-9x.6](sase-9x.6.md) | 2026-07-27 08:42:25 EDT |
| sase | [`fa07151`](https://github.com/sase-org/sase/commit/fa07151cf1414f652b836ac1511f302e8dafac2d) | test: track sase-core-rs 0.11.2 minimum (sase-9x) | [sase-9x](README.md) | 2026-07-27 09:51:05 EDT |
| sase--plans | [`sase--plans@edc9912`](https://github.com/sase-org/sase--plans/commit/edc9912df277e160a56e8f11bf88027da4f89e93) | docs: mark bead merge replay stability plan done (sase-9x) | [sase-9x](README.md) | 2026-07-27 09:51:48 EDT |
