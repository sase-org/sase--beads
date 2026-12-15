# Bead: sase-ry — Release sase v0.17.0

[Bead Pages](../README.md) / sase-ry

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0a1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0a1.md) · **Assignee:** `sase-ry.land`
**Created:** 2026-08-21 14:56:03 EDT · **Closed:** 2026-08-22 07:14:27 EDT
**Plan:** [202608/release\_v0\_17\_0.md](https://github.com/sase-org/sase--plans/blob/main/202608/release_v0_17_0.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/release_v0_17_0.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/release_v0_17_0.md

<!-- sase:links:end -->

## Description

Release PR 284 is green, submitted by ci_watch, published as sase 0.17.0 on PyPI, and independently verified with a durable evidence trail

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ry.1](sase-ry.1.md) | Drive release PR 284 to green GitHub Actions | ✓ closed | medium | 2026-08-21 | 1 | 1 |
| [sase-ry.2](sase-ry.2.md) | Wait for ci\_watch to submit the green release PR | ✓ closed | small | 2026-08-21 | 1 | 2 |
| [sase-ry.3](sase-ry.3.md) | Wait for sase 0.17.0 to publish to PyPI | ✓ closed | small | 2026-08-21 | 0 | 0 |
| [sase-ry.4](sase-ry.4.md) | Verify the released artifacts and report completion | ✓ closed | small | 2026-08-21 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ry: Release sase v0.17.0 [closed]"]
    n1["sase-ry.1: Drive release PR 284 to green GitHub Actions [closed]"]
    n2["sase-ry.2: Wait for ci_watch to submit the green release PR [closed]"]
    n3["sase-ry.3: Wait for sase 0.17.0 to publish to PyPI [closed]"]
    n4["sase-ry.4: Verify the released artifacts and report completion [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ry.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ry.1/README.md) | [sase-ry.1](sase-ry.1.md) | 1 |
| [bbugyi200.athena.sase-ry.2--2--code](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ry.2--2--code/README.md) | [sase-ry.2](sase-ry.2.md) | 2 |
| [bbugyi200.athena.sase-ry.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ry.land/README.md) | [sase-ry](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c83926b`](https://github.com/sase-org/sase/commit/c83926b522afbcc305aee6f14503255fa61e192f) | ci: install just in release core floor smoke | [sase-ry.1](sase-ry.1.md) | 2026-08-21 15:10:53 EDT |
| sase | [`2647b71`](https://github.com/sase-org/sase/commit/2647b717a48d387d45092b3fe27172f598f76aa8) | fix(release): let Publish ratchet the 0.29.9 core floor | [sase-ry.2](sase-ry.2.md) | 2026-08-21 19:29:04 EDT |
| sase | [`959a547`](https://github.com/sase-org/sase/commit/959a547709e7ed6a400494ed57a2009749ad4cdb) | test(release): keep ledger invariants off the core-floor contract set | [sase-ry.2](sase-ry.2.md) | 2026-08-21 19:44:58 EDT |
