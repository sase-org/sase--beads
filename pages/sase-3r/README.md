# Bead: sase-3r — Agent Families Implementation Plan

[Bead Pages](../README.md) / sase-3r

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-16 20:18:22 EDT · **Closed:** 2026-05-16 21:43:56 EDT
**Plan:** [202605/agent\_families\_2.md](https://github.com/sase-org/sase--plans/blob/main/202605/agent_families_2.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/agent_families_2.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/agent_families_2.md

<!-- sase:links:end -->

## Notes

[2026-05-17T01:48:22Z · bryanbugyi34@gmail.com] COMMIT: b96995a50

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-3r.1](sase-3r.1.md) | Phase 1: Naming Contract and Validation | ✓ closed | small | 2026-05-16 | 0 | 2 |
| [sase-3r.2](sase-3r.2.md) | Phase 2: Runner Metadata and Handoff Semantics | ✓ closed | small | 2026-05-16 | 0 | 4 |
| [sase-3r.3](sase-3r.3.md) | Phase 3: Loader, Tree, and Root Status Behavior | ✓ closed | small | 2026-05-16 | 0 | 2 |
| [sase-3r.4](sase-3r.4.md) | Phase 4: Wait and Resume Backend Resolution | ✓ closed | small | 2026-05-16 | 0 | 2 |
| [sase-3r.5](sase-3r.5.md) | Phase 5: Compatibility, Migration, and Full Verification | ✓ closed | small | 2026-05-16 | 0 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["sase-3r: Agent Families Implementation Plan [closed]"]
    n1["sase-3r.1: Phase 1: Naming Contract and Validation [closed]"]
    n2["sase-3r.2: Phase 2: Runner Metadata and Handoff Semantics [closed]"]
    n3["sase-3r.3: Phase 3: Loader, Tree, and Root Status Behavior [closed]"]
    n4["sase-3r.4: Phase 4: Wait and Resume Backend Resolution [closed]"]
    n5["sase-3r.5: Phase 5: Compatibility, Migration, and Full Verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0f61ca5`](https://github.com/sase-org/sase/commit/0f61ca5e7ae65e449a81bdf24962065cdb70fb36) | feat: instrument tiered agent loader with phase-1 measurement contract (sase-3r.1) | [sase-3r.1](sase-3r.1.md) | 2026-05-16 10:13:47 EDT |
| sase | [`c0195b2`](https://github.com/sase-org/sase/commit/c0195b2002db0c1e9c96e489d6b438f6f5992b78) | feat: wire visibility-aware artifact index query through Python facade (sase-3r.2) | [sase-3r.2](sase-3r.2.md) | 2026-05-16 10:34:33 EDT |
| sase-core | [`sase-core@57ef728`](https://github.com/sase-org/sase-core/commit/57ef72869eaadd66c967c0cbbc1fcfe7b42ad989) | feat: add visibility-aware index query and dismissed-agent sidecar (sase-3r.2) | [sase-3r.2](sase-3r.2.md) | 2026-05-16 10:34:58 EDT |
| sase | [`f7b157e`](https://github.com/sase-org/sase/commit/f7b157e79574a36c90b2d64af6c08d99b6f47909) | feat: wire visibility-aware inbox query into TUI loader (sase-3r.3) | [sase-3r.3](sase-3r.3.md) | 2026-05-16 10:55:33 EDT |
| sase | [`e99a379`](https://github.com/sase-org/sase/commit/e99a3792c67f7378f0519af571db864bfb856baf) | feat: keep agent artifact index fresh incrementally (sase-3r.4) | [sase-3r.4](sase-3r.4.md) | 2026-05-16 11:18:56 EDT |
| sase | [`49307f9`](https://github.com/sase-org/sase/commit/49307f914cf64025b53bc2c620f680e8b1a2de8d) | feat: lazy attempt history + inbox/archive search split (sase-3r.5) | [sase-3r.5](sase-3r.5.md) | 2026-05-16 11:33:09 EDT |
| sase | [`a6af84e`](https://github.com/sase-org/sase/commit/a6af84ef521cec01e2fd5f57df799a87b8b143ee) | feat: reserve hyphenated agent family suffixes (sase-3r.1) | [sase-3r.1](sase-3r.1.md) | 2026-05-16 20:46:20 EDT |
| sase | [`56fbf1c`](https://github.com/sase-org/sase/commit/56fbf1ced8a5578081edea7bbd83a93ac040f1e8) | feat: preserve agent family metadata in runner handoffs (sase-3r.2) | [sase-3r.2](sase-3r.2.md) | 2026-05-16 20:57:50 EDT |
| sase-core | [`sase-core@d6bc1af`](https://github.com/sase-org/sase-core/commit/d6bc1afb7e6dbf5064f03e8195afbd68f1acdd07) | feat: expose agent family fields in scan metadata (sase-3r.2) | [sase-3r.2](sase-3r.2.md) | 2026-05-16 20:58:04 EDT |
| sase | [`39fe1af`](https://github.com/sase-org/sase/commit/39fe1afe9724d1bc000e327346d2f08ded5f7b4d) | feat: mirror agent family root status in TUI (sase-3r.3) | [sase-3r.3](sase-3r.3.md) | 2026-05-16 21:14:57 EDT |
| sase | [`c1ee456`](https://github.com/sase-org/sase/commit/c1ee456abb5d4b156a0812d9ec4a593b323f0201) | fix: resolve wait and resume through agent families (sase-3r.4) | [sase-3r.4](sase-3r.4.md) | 2026-05-16 21:25:46 EDT |
| sase | [`1dbb56e`](https://github.com/sase-org/sase/commit/1dbb56e0fd6d6cf3883b84ec15d876aa1b438fbd) | fix: allow bead-work hyphenated launch names (sase-3r.5) | [sase-3r.5](sase-3r.5.md) | 2026-05-16 21:38:59 EDT |
| sase-core | [`sase-core@f1d5c2d`](https://github.com/sase-org/sase-core/commit/f1d5c2d377e4e79c9aff5f555237af69aea11579) | chore: cover agent family scan metadata (sase-3r.5) | [sase-3r.5](sase-3r.5.md) | 2026-05-16 21:39:19 EDT |
