# Bead: sase-3b — Revert sase-37 Archive and Query Work

[Bead Pages](../README.md) / sase-3b

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-12 21:48:03 EDT · **Closed:** 2026-05-12 23:35:56 EDT
**Plan:** [202605/revert\_sase\_37\_archive.md](https://github.com/sase-org/sase--plans/blob/main/202605/revert_sase_37_archive.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/revert_sase_37_archive.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/revert_sase_37_archive.md

<!-- sase:links:end -->

## Notes

[2026-05-13T01:48:03Z · bryanbugyi34@gmail.com] COMMIT: b353446a0

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-3b.1](sase-3b.1.md) | Phase 1 - Rollback Manifest and Safety Baseline | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-3b.2](sase-3b.2.md) | Phase 2 - Restore Dismissed Bundle Storage and Index Semantics | ✓ closed | small | 2026-05-12 | 0 | 2 |
| [sase-3b.3](sase-3b.3.md) | Phase 3 - Remove Archive Query Planner and Query-Language Extensions | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-3b.4](sase-3b.4.md) | Phase 4 - Remove Archive CLI and Rust Archive Facade | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-3b.5](sase-3b.5.md) | Phase 5 - Restore Revive Modal and TUI Revive Flow | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-3b.6](sase-3b.6.md) | Phase 6 - Tests, SDD Records, and Bead Metadata Cleanup | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-3b.7](sase-3b.7.md) | Phase 7 - Integration Validation and Final Audit | ✓ closed | small | 2026-05-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-3b: Revert sase-37 Archive and Query Work [closed]"]
    n1["sase-3b.1: Phase 1 - Rollback Manifest and Safety Baseline [closed]"]
    n2["sase-3b.2: Phase 2 - Restore Dismissed Bundle Storage and Index Semantics [closed]"]
    n3["sase-3b.3: Phase 3 - Remove Archive Query Planner and Query-Language Extensions [closed]"]
    n4["sase-3b.4: Phase 4 - Remove Archive CLI and Rust Archive Facade [closed]"]
    n5["sase-3b.5: Phase 5 - Restore Revive Modal and TUI Revive Flow [closed]"]
    n6["sase-3b.6: Phase 6 - Tests, SDD Records, and Bead Metadata Cleanup [closed]"]
    n7["sase-3b.7: Phase 7 - Integration Validation and Final Audit [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`250a77b`](https://github.com/sase-org/sase/commit/250a77bf06e128f1345f2709b7085846f5f7fb8a) | chore: add sase-37 rollback manifest (sase-3b.1) | [sase-3b.1](sase-3b.1.md) | 2026-05-12 22:02:08 EDT |
| sase-core | [`sase-core@46d02af`](https://github.com/sase-org/sase-core/commit/46d02af3d18c684889dafc0772760e214520ede6) | feat: restore legacy dismissed bundle writer (sase-3b.2) | [sase-3b.2](sase-3b.2.md) | 2026-05-12 22:23:31 EDT |
| sase | [`f7b7220`](https://github.com/sase-org/sase/commit/f7b7220dccd86ba0ecdff58410f76fb76baa623b) | feat: restore dismissed bundle storage semantics (sase-3b.2) | [sase-3b.2](sase-3b.2.md) | 2026-05-12 22:25:12 EDT |
| sase | [`6dfb0cf`](https://github.com/sase-org/sase/commit/6dfb0cf56eba39bea823942352933a539ac7b141) | feat: remove archive query planner extensions (sase-3b.3) | [sase-3b.3](sase-3b.3.md) | 2026-05-12 22:35:41 EDT |
| sase | [`803e51a`](https://github.com/sase-org/sase/commit/803e51ae6be05b5ac29c3bb35b921209f347958d) | feat: remove archive query CLI surface (sase-3b.4) | [sase-3b.4](sase-3b.4.md) | 2026-05-12 22:44:36 EDT |
| sase | [`e8f7fd9`](https://github.com/sase-org/sase/commit/e8f7fd90ccdbde3b6e5a46260a1e75deb3c1b5e9) | fix: restore legacy TUI revive flow (sase-3b.5) | [sase-3b.5](sase-3b.5.md) | 2026-05-12 23:06:33 EDT |
| sase | [`a1616b1`](https://github.com/sase-org/sase/commit/a1616b1b2d292ece20ae1a5b89abeabc54e0b2b8) | feat: remove archive query cleanup leftovers (sase-3b.6) | [sase-3b.6](sase-3b.6.md) | 2026-05-12 23:18:47 EDT |
