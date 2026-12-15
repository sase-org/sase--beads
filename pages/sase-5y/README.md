# Bead: sase-5y — External Repos — sase repo open for Any Repo, Plus /sase\_repo + /sase\_project Skills

[Bead Pages](../README.md) / sase-5y

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-13 16:56:02 EDT · **Closed:** 2026-07-14 06:45:43 EDT
**Plan:** [202607/external\_repos.md](https://github.com/sase-org/sase--plans/blob/main/202607/external_repos.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/external_repos.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/external_repos.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-5y.1](sase-5y.1.md) | Phase 1 — External repo domain model + provider seam | ✓ closed | small | 2026-07-13 | 1 | 2 |
| [sase-5y.2](sase-5y.2.md) | Phase 2 — sase repo open opens external repos end to end | ✓ closed | small | 2026-07-13 | 1 | 1 |
| [sase-5y.3](sase-5y.3.md) | Phase 3 — Commit finalizer + commit attribution for externals | ✓ closed | small | 2026-07-13 | 1 | 1 |
| [sase-5y.4](sase-5y.4.md) | Phase 4 — ACE TUI: deltas, diffs, revert, inventory | ✓ closed | small | 2026-07-13 | 1 | 1 |
| [sase-5y.5](sase-5y.5.md) | Phase 5 — Skills, agent instructions, docs | ✓ closed | small | 2026-07-13 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-5y: External Repos — sase repo open for Any Repo, Plus /sase_repo + /sase_project Skills [closed]"]
    n1["sase-5y.1: Phase 1 — External repo domain model + provider seam [closed]"]
    n2["sase-5y.2: Phase 2 — sase repo open opens external repos end to end [closed]"]
    n3["sase-5y.3: Phase 3 — Commit finalizer + commit attribution for externals [closed]"]
    n4["sase-5y.4: Phase 4 — ACE TUI: deltas, diffs, revert, inventory [closed]"]
    n5["sase-5y.5: Phase 5 — Skills, agent instructions, docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5x.w0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-5x.w0.md) | [sase-5y](README.md) | 1 |
| [bbugyi200.athena.sase-5y.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5y.1/README.md) | [sase-5y.1](sase-5y.1.md) | 2 |
| [bbugyi200.athena.sase-5y.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5y.2/README.md) | [sase-5y.2](sase-5y.2.md) | 1 |
| [bbugyi200.athena.sase-5y.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5y.3/README.md) | [sase-5y.3](sase-5y.3.md) | 1 |
| [bbugyi200.athena.sase-5y.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5y.4/README.md) | [sase-5y.4](sase-5y.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@f4f4f40`](https://github.com/sase-org/sase--plans/commit/f4f4f409837601b498b3b70289142391e1354481) | docs(plans): link external repos epic bead (sase-5y) | [sase-5y](README.md) | 2026-07-13 16:58:15 EDT |
| sase | [`f324809`](https://github.com/sase-org/sase/commit/f324809f09d2e49852bd9430a3b57a0793a695aa) | feat(repo): add external repository domain model (sase-5y.1) | [sase-5y.1](sase-5y.1.md) | 2026-07-13 17:26:45 EDT |
| sase--plans | [`sase--plans@7ac36b4`](https://github.com/sase-org/sase--plans/commit/7ac36b436a541fdf3a767bab2d47769951a04310) | docs(sdd): refresh generated SDD overview (sase-5y.1) | [sase-5y.1](sase-5y.1.md) | 2026-07-13 17:30:45 EDT |
| sase | [`61b29ff`](https://github.com/sase-org/sase/commit/61b29fff98f68f058e981b584d1ae8d4f9acdea8) | feat(cli): open registered and external repositories (sase-5y.2) | [sase-5y.2](sase-5y.2.md) | 2026-07-13 18:06:23 EDT |
| sase | [`b644bab`](https://github.com/sase-org/sase/commit/b644bab27cef696e4c112b27dd791b7adc2f19f7) | feat: finalize commits in external repositories (sase-5y.3) | [sase-5y.3](sase-5y.3.md) | 2026-07-13 18:27:03 EDT |
| sase | [`69e8b84`](https://github.com/sase-org/sase/commit/69e8b847f178bc398c47d5e362711b928d4ead46) | feat(ace): support external repository workflows (sase-5y.4) | [sase-5y.4](sase-5y.4.md) | 2026-07-13 18:50:21 EDT |
