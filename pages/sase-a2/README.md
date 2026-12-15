# Bead: sase-a2 — Add the ci\_watch lumberjack chop for SASE CI health and release merges

[Bead Pages](../README.md) / sase-a2

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-a2.land`
**Created:** 2026-07-27 12:51:08 EDT · **Closed:** 2026-07-27 13:41:00 EDT
**Plan:** [202607/ci\_watch\_chop.md](https://github.com/sase-org/sase--plans/blob/main/202607/ci_watch_chop.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/ci_watch_chop.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/ci_watch_chop.md

<!-- sase:links:end -->

## Description

A bugyi_chop_ci_watch script chop sweeps GitHub Actions health for all SASE repos every five minutes, proposes at most one CI-fix agent per tick and only when zero other agents are running, deterministically merges green release-please/release-plz PRs once explicitly enabled, and ships configured (merges off) as an athena lumberjack lane.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-a2.1](sase-a2.1.md) | Thread source and dry\_run into the chop script contract | ✓ closed | small | 2026-07-27 | 1 | 1 |
| [sase-a2.2](sase-a2.2.md) | Implement bugyi\_chop\_ci\_watch in bugyi-chops | ✓ closed | medium | 2026-07-27 | 0 | 0 |
| [sase-a2.3](sase-a2.3.md) | Configure the athena ci\_watch lane and deploy | ✓ closed | small | 2026-07-27 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-a2: Add the ci_watch lumberjack chop for SASE CI health and release merges [closed]"]
    n1["sase-a2.1: Thread source and dry_run into the chop script contract [closed]"]
    n2["sase-a2.2: Implement bugyi_chop_ci_watch in bugyi-chops [closed]"]
    n3["sase-a2.3: Configure the athena ci_watch lane and deploy [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-a2.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-a2.1/README.md) | [sase-a2.1](sase-a2.1.md) | 1 |
| [bbugyi200.athena.sase-a2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-a2.land/README.md) | [sase-a2](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f15c05d`](https://github.com/sase-org/sase/commit/f15c05dc6cb8b9c7a6b5564655a676a3d3257e6f) | feat(axe): expose chop run source and dry-run state (sase-a2.1) | [sase-a2.1](sase-a2.1.md) | 2026-07-27 13:31:36 EDT |
| sase--plans | [`sase--plans@4f9e67c`](https://github.com/sase-org/sase--plans/commit/4f9e67c122defd1e3bcbeb37a6a78ac2d3f94d3e) | chore(plans): mark ci watch epic done (sase-a2) | [sase-a2](README.md) | 2026-07-27 13:43:24 EDT |
