# Bead: sase-9 — Unified VCS Commit Prompts

[Bead Pages](../README.md) / sase-9

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-03-24 00:26:40 EDT · **Closed:** 2026-03-24 12:31:00 EDT
**Plan:** [202603/unified\_vcs\_commit.md](https://github.com/sase-org/sase--plans/blob/main/202603/unified_vcs_commit.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202603/unified_vcs_commit.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202603/unified_vcs_commit.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-9.1](sase-9.1.md) | Phase 1: xprompt environment field | ✓ closed | small | 2026-03-24 | 0 | 1 |
| [sase-9.2](sase-9.2.md) | Phase 2: VCS-specific append tags + built-in commit xprompts | ✓ closed | small | 2026-03-24 | 0 | 1 |
| [sase-9.3](sase-9.3.md) | Phase 3: sase commit rewrite + new hookspecs + remove sase amend | ✓ closed | small | 2026-03-24 | 0 | 1 |
| [sase-9.4](sase-9.4.md) | Phase 4: Stop hooks + commit skills (chezmoi) | ✓ closed | small | 2026-03-24 | 0 | 1 |
| [sase-9.5](sase-9.5.md) | Phase 5: Cleanup + migration | ✓ closed | small | 2026-03-24 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-9: Unified VCS Commit Prompts [closed]"]
    n1["sase-9.1: Phase 1: xprompt environment field [closed]"]
    n2["sase-9.2: Phase 2: VCS-specific append tags + built-in commit xprompts [closed]"]
    n3["sase-9.3: Phase 3: sase commit rewrite + new hookspecs + remove sase amend [closed]"]
    n4["sase-9.4: Phase 4: Stop hooks + commit skills (chezmoi) [closed]"]
    n5["sase-9.5: Phase 5: Cleanup + migration [closed]"]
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
| sase | [`7d1ca2d`](https://github.com/sase-org/sase/commit/7d1ca2dd7e0b63496b4bd136ac2911dba1f51f8a) | feat: Add workflow-level environment field for xprompt workflows (sase-9.1) | [sase-9.1](sase-9.1.md) | 2026-03-24 00:35:01 EDT |
| sase | [`4db645f`](https://github.com/sase-org/sase/commit/4db645f25779824b4e1b85d7e1fd5b5391957925) | feat: Add VCS-specific append tags and built-in commit xprompts (sase-9.2) | [sase-9.2](sase-9.2.md) | 2026-03-24 00:52:42 EDT |
| sase | [`84f0c41`](https://github.com/sase-org/sase/commit/84f0c4149e7e6c323b5ce153a1d33e5985abe835) | feat: Rewrite sase commit to VCS-agnostic JSON dispatch + remove sase amend (sase-9.3) | [sase-9.3](sase-9.3.md) | 2026-03-24 02:33:14 EDT |
| sase | [`b203fa2`](https://github.com/sase-org/sase/commit/b203fa2a8cd0c77528d012d55e72fced61c6142d) | feat: Split stop hook into quality checks + commit orchestration and add VCS commit skills (sase-9.4) | [sase-9.4](sase-9.4.md) | 2026-03-24 02:46:58 EDT |
| sase | [`a13e27a`](https://github.com/sase-org/sase/commit/a13e27a146a7befa14d0a22c047d84559cb1950a) | chore: Remove old VCS-specific xprompts and sase\_commit\_workflow script (sase-9.5) | [sase-9.5](sase-9.5.md) | 2026-03-24 02:58:22 EDT |
