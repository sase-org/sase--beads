# Bead: sase-3p — Workspace Directory Layout Implementation Plan

[Bead Pages](../README.md) / sase-3p

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-15 12:48:12 EDT · **Closed:** 2026-05-15 14:38:53 EDT
**Plan:** [sdd/plans/202605/workspace\_directory\_layout.md](https://github.com/sase-org/sase--plans/blob/main/sdd/plans/202605/workspace_directory_layout.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/workspace_directory_layout.md][1] | derived from the plan's `bead_id:` frontmatter field |
| implemented-by | [plan:202605/workspace_directory_layout_1.md][2] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/workspace_directory_layout.md
[2]: https://github.com/sase-org/sase--plans/blob/main/202605/workspace_directory_layout_1.md

<!-- sase:links:end -->

## Notes

[2026-05-15T18:48:19Z · bryanbugyi34@gmail.com] COMMIT: eb25453e7

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-3p.1](sase-3p.1.md) | Phase 1: WorkspaceStore Core With Adjacent Parity | ✓ closed | small | 2026-05-15 | 0 | 1 |
| [sase-3p.2](sase-3p.2.md) | Phase 2: Provider Materialization Target Paths | ✓ closed | small | 2026-05-15 | 0 | 1 |
| [sase-3p.3](sase-3p.3.md) | Phase 3: Registry And Checkout Marker | ✓ closed | small | 2026-05-15 | 0 | 1 |
| [sase-3p.4](sase-3p.4.md) | Phase 4: Allocation Range Migration To Unified Pool | ✓ closed | small | 2026-05-15 | 0 | 1 |
| [sase-3p.5](sase-3p.5.md) | Phase 5: Runtime Integration For Managed Roots | ✓ closed | small | 2026-05-15 | 0 | 1 |
| [sase-3p.6](sase-3p.6.md) | Phase 6: CWD Project Inference Without Sibling Parsing | ✓ closed | small | 2026-05-15 | 0 | 1 |
| [sase-3p.7](sase-3p.7.md) | Phase 7: \`sase workspace\` CLI | ✓ closed | small | 2026-05-15 | 0 | 1 |
| [sase-3p.8](sase-3p.8.md) | Phase 8: Migration And Symlink Transition | ✓ closed | small | 2026-05-15 | 0 | 1 |
| [sase-3p.9](sase-3p.9.md) | Phase 9: Documentation And Default Flip Readiness | ✓ closed | small | 2026-05-15 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-3p: Workspace Directory Layout Implementation Plan [closed]"]
    n1["sase-3p.1: Phase 1: WorkspaceStore Core With Adjacent Parity [closed]"]
    n2["sase-3p.2: Phase 2: Provider Materialization Target Paths [closed]"]
    n3["sase-3p.3: Phase 3: Registry And Checkout Marker [closed]"]
    n4["sase-3p.4: Phase 4: Allocation Range Migration To Unified Pool [closed]"]
    n5["sase-3p.5: Phase 5: Runtime Integration For Managed Roots [closed]"]
    n6["sase-3p.6: Phase 6: CWD Project Inference Without Sibling Parsing [closed]"]
    n7["sase-3p.7: Phase 7: `sase workspace` CLI [closed]"]
    n8["sase-3p.8: Phase 8: Migration And Symlink Transition [closed]"]
    n9["sase-3p.9: Phase 9: Documentation And Default Flip Readiness [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`041e3bf`](https://github.com/sase-org/sase/commit/041e3bf35d48c264205f71e7df824e67629a9379) | feat: add WorkspaceStore core with adjacent parity (sase-3p.1) | [sase-3p.1](sase-3p.1.md) | 2026-05-15 13:12:33 EDT |
| sase | [`532a62d`](https://github.com/sase-org/sase/commit/532a62d9a8e0ba8e9ea61f41fca7629d62ef0c2a) | feat: add target-aware workspace materialization (sase-3p.2) | [sase-3p.2](sase-3p.2.md) | 2026-05-15 13:25:55 EDT |
| sase | [`9cceb10`](https://github.com/sase-org/sase/commit/9cceb103b1560c8bc6abc4141b99e18f300a50fe) | feat: add managed workspaces registry and checkout marker (sase-3p.3) | [sase-3p.3](sase-3p.3.md) | 2026-05-15 13:33:42 EDT |
| sase | [`c73bee6`](https://github.com/sase-org/sase/commit/c73bee66da97a47e1856021f7b799d9c9cdbb9c9) | feat: migrate workspace allocation to unified pool (sase-3p.4) | [sase-3p.4](sase-3p.4.md) | 2026-05-15 13:42:05 EDT |
| sase | [`18a5f49`](https://github.com/sase-org/sase/commit/18a5f494b13184e7da33c82b40d40c966c773b0f) | feat: route runtime workspace resolution through WorkspaceStore (sase-3p.5) | [sase-3p.5](sase-3p.5.md) | 2026-05-15 13:58:06 EDT |
| sase | [`3a75c73`](https://github.com/sase-org/sase/commit/3a75c7370e2adf8fca3e4c8cedcb3e9a8d809e88) | feat: infer project from checkout marker before sibling scan (sase-3p.6) | [sase-3p.6](sase-3p.6.md) | 2026-05-15 14:07:22 EDT |
| sase | [`8207346`](https://github.com/sase-org/sase/commit/8207346ce7d5644e9868820555a16ed3fff48e3d) | feat: add \`sase workspace\` CLI for managed checkouts (sase-3p.7) | [sase-3p.7](sase-3p.7.md) | 2026-05-15 14:18:31 EDT |
| sase | [`8145a68`](https://github.com/sase-org/sase/commit/8145a6843f14b64805095c7479b001e99c04b667) | feat: add \`sase workspace migrate\` for adjacent → xdg-state transition (sase-3p.8) | [sase-3p.8](sase-3p.8.md) | 2026-05-15 14:29:22 EDT |
| sase | [`2147ba8`](https://github.com/sase-org/sase/commit/2147ba8c70d0b5f0ad21cbc8c8c2b7add2560c29) | chore: document workspace directory layout and config (sase-3p.9) | [sase-3p.9](sase-3p.9.md) | 2026-05-15 14:36:50 EDT |
