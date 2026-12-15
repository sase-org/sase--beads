# Bead: sase-9y — Fix red CI - bead-store test isolation and visual snapshot convergence flakes

[Bead Pages](../README.md) / sase-9y

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-9y.land`
**Created:** 2026-07-27 06:57:28 EDT · **Closed:** 2026-07-27 12:22:08 EDT
**Plan:** [202607/fix\_ci\_bead\_isolation\_and\_visual\_flakes.md](https://github.com/sase-org/sase--plans/blob/main/202607/fix_ci_bead_isolation_and_visual_flakes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/fix_ci_bead_isolation_and_visual_flakes.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/fix_ci_bead_isolation_and_visual_flakes.md

<!-- sase:links:end -->

## Description

Every job in the sase CI workflow passes on master again, and stays passing across repeated runs: the bead-backend and test-matrix jobs stop tripping the pytest state write guard, and the visual-test job stops failing on timing-dependent PNG snapshot captures. Both fixes address the underlying causes; neither is worked around by regenerating goldens or by loosening the exact-equality PNG comparison.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-9y.1](sase-9y.1.md) | Restore bead-store isolation for the epic-work CLI tests | ✓ closed | small | 2026-07-27 | 1 | 1 |
| [sase-9y.2](sase-9y.2.md) | Contention repro harness and load-robust visual convergence | ✓ closed | medium | 2026-07-27 | 1 | 1 |
| [sase-9y.3](sase-9y.3.md) | Guarantee the compared PNG frame is the converged frame | ✓ closed | medium | 2026-07-27 | 1 | 1 |
| [sase-9y.4](sase-9y.4.md) | Confirm CI is green and durable | ✓ closed | small | 2026-07-27 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-9y: Fix red CI - bead-store test isolation and visual snapshot convergence flakes [closed]"]
    n1["sase-9y.1: Restore bead-store isolation for the epic-work CLI tests [closed]"]
    n2["sase-9y.2: Contention repro harness and load-robust visual convergence [closed]"]
    n3["sase-9y.3: Guarantee the compared PNG frame is the converged frame [closed]"]
    n4["sase-9y.4: Confirm CI is green and durable [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n4
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-9y.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9y.1/README.md) | [sase-9y.1](sase-9y.1.md) | 1 |
| [bbugyi200.athena.sase-9y.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9y.2/README.md) | [sase-9y.2](sase-9y.2.md) | 1 |
| [bbugyi200.athena.sase-9y.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9y.3/README.md) | [sase-9y.3](sase-9y.3.md) | 1 |
| [bbugyi200.athena.sase-9y.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-9y.land.md) | [sase-9y](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3e0dbc7`](https://github.com/sase-org/sase/commit/3e0dbc7234ac8f6f07fe60eab5638bf3bf3dc90b) | test(bead): isolate epic-work CLI tests from the real bead store (sase-9y.1) | [sase-9y.1](sase-9y.1.md) | 2026-07-27 07:50:51 EDT |
| sase | [`a0636fc`](https://github.com/sase-org/sase/commit/a0636fcbbaf268c80434ef429b0caba6ccd19281) | fix: make visual convergence robust under CPU contention (sase-9y.2) | [sase-9y.2](sase-9y.2.md) | 2026-07-27 08:39:57 EDT |
| sase | [`57e3acb`](https://github.com/sase-org/sase/commit/57e3acb3a9ebf7fc777c1db799f09facbce5fd07) | test: harden ACE PNG snapshot convergence (sase-9y.3) | [sase-9y.3](sase-9y.3.md) | 2026-07-27 10:12:37 EDT |
| sase | [`a947469`](https://github.com/sase-org/sase/commit/a947469eece2988bdfff48bd6ee40b5a9701172f) | docs: record final visual contention baseline (sase-9y) | [sase-9y](README.md) | 2026-07-27 12:24:46 EDT |
| sase--plans | [`sase--plans@1a6acd3`](https://github.com/sase-org/sase--plans/commit/1a6acd3e83aec05cfed715e3918182c1eeebcc74) | docs: mark CI stabilization epic complete (sase-9y) | [sase-9y](README.md) | 2026-07-27 12:29:20 EDT |
