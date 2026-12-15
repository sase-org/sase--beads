# Bead: sase-6q — Threshold-aware big epic lander routing

[Bead Pages](../README.md) / sase-6q

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-18 06:08:50 EDT · **Closed:** 2026-07-18 07:00:03 EDT
**Plan:** [202607/big\_epic\_lander.md](https://github.com/sase-org/sase--plans/blob/main/202607/big_epic_lander.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/big_epic_lander.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/big_epic_lander.md

<!-- sase:links:end -->

## Description

Epic land agents automatically use the configurable @big_epic_lander role alias for plans at or above a phase-count threshold, while smaller epics and explicit land models retain their existing behavior.

## Notes

[2026-07-18T11:24:05Z · bryanbugyi34@gmail.com] COMMIT: bb9a59e

[2026-07-30T22:03:25Z · bryanbugyi34@gmail.com] [2026-07-18T11:22:51Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: dea08e6ef

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6q.1](sase-6q.1.md) | Stable authored phase count contract | ✓ closed | small | 2026-07-18 | 1 | 2 |
| [sase-6q.2](sase-6q.2.md) | Big-epic alias and threshold configuration | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6q.3](sase-6q.3.md) | Threshold-aware lander routing and integration coverage | ✓ closed | small | 2026-07-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6q: Threshold-aware big epic lander routing [closed]"]
    n1["sase-6q.1: Stable authored phase count contract [closed]"]
    n2["sase-6q.2: Big-epic alias and threshold configuration [closed]"]
    n3["sase-6q.3: Threshold-aware lander routing and integration coverage [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6q.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6q.1/README.md) | [sase-6q.1](sase-6q.1.md) | 2 |
| [bbugyi200.athena.sase-6q.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6q.2/README.md) | [sase-6q.2](sase-6q.2.md) | 1 |
| [bbugyi200.athena.sase-6q.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6q.3/README.md) | [sase-6q.3](sase-6q.3.md) | 1 |
| [bbugyi200.athena.sase-6q.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6q.land/README.md) | [sase-6q](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@73784ca`](https://github.com/sase-org/sase-core/commit/73784caa6dabd830589fc9ef5c3579b2ea0d4c4a) | feat(bead): expose total authored phase count (sase-6q.1) | [sase-6q.1](sase-6q.1.md) | 2026-07-18 06:25:41 EDT |
| sase | [`be14464`](https://github.com/sase-org/sase/commit/be1446457e88914a3325d3db0201554a8d0475cb) | feat(bead): carry total authored phase count (sase-6q.1) | [sase-6q.1](sase-6q.1.md) | 2026-07-18 06:26:52 EDT |
| sase | [`02bb467`](https://github.com/sase-org/sase/commit/02bb4670b5feb48992717f1b59f7410a68a952d5) | feat: add big epic lander alias configuration (sase-6q.2) | [sase-6q.2](sase-6q.2.md) | 2026-07-18 06:34:25 EDT |
| sase | [`1497022`](https://github.com/sase-org/sase/commit/1497022522ede983e002f8bd358f4b7d131d4914) | feat(bead): route big epics to dedicated lander (sase-6q.3) | [sase-6q.3](sase-6q.3.md) | 2026-07-18 06:52:49 EDT |
| sase | [`dea08e6`](https://github.com/sase-org/sase/commit/dea08e6ef5d0f44ad0251c5ce7e40033b130448d) | style: compact plan approval docstring (sase-6q) | [sase-6q](README.md) | 2026-07-18 07:22:51 EDT |
| sase--plans | [`sase--plans@bb9a59e`](https://github.com/sase-org/sase--plans/commit/bb9a59e338f476040d7e6914d962c449e2a4e474) | docs: mark big epic lander plan done (sase-6q) | [sase-6q](README.md) | 2026-07-18 07:24:05 EDT |
