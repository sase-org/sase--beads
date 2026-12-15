# Bead: sase-80 — Fix pytest leakage that bricks the real axe daemon and strands WAITING agents

[Bead Pages](../README.md) / sase-80

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 21:56:50 EDT · **Closed:** 2026-07-20 10:31:08 EDT
**Plan:** [202607/axe\_test\_isolation\_leak.md](https://github.com/sase-org/sase--plans/blob/main/202607/axe_test_isolation_leak.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/axe_test_isolation_leak.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/axe_test_isolation_leak.md

<!-- sase:links:end -->

## Description

The sase test suite can never start, stop, or take over the user's real axe daemon; axe self-heals from a wedged lifecycle lock; and waiting agents unblock when their dependencies complete even if the wait_checks chop is down.

## Notes

[2026-07-20T14:32:50Z · bryanbugyi34@gmail.com] COMMIT: 9254b09

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-80.1](sase-80.1.md) | Live axe state path resolution | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-80.2](sase-80.2.md) | Pytest lifecycle guard and daemon env hygiene | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-80.3](sase-80.3.md) | Wedged lifecycle-lock recovery in axe healing | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-80.4](sase-80.4.md) | Waiting-runner fallback dependency resolution | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-80.5](sase-80.5.md) | Cross-layer regression exercises | ✓ closed | small | 2026-07-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-80: Fix pytest leakage that bricks the real axe daemon and strands WAITING agents [closed]"]
    n1["sase-80.1: Live axe state path resolution [closed]"]
    n2["sase-80.2: Pytest lifecycle guard and daemon env hygiene [closed]"]
    n3["sase-80.3: Wedged lifecycle-lock recovery in axe healing [closed]"]
    n4["sase-80.4: Waiting-runner fallback dependency resolution [closed]"]
    n5["sase-80.5: Cross-layer regression exercises [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-80.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.1/README.md) | [sase-80.1](sase-80.1.md) | 1 |
| [bbugyi200.athena.sase-80.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.2/README.md) | [sase-80.2](sase-80.2.md) | 1 |
| [bbugyi200.athena.sase-80.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.3/README.md) | [sase-80.3](sase-80.3.md) | 1 |
| [bbugyi200.athena.sase-80.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.4/README.md) | [sase-80.4](sase-80.4.md) | 1 |
| [bbugyi200.athena.sase-80.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.5/README.md) | [sase-80.5](sase-80.5.md) | 1 |
| [bbugyi200.athena.sase-80.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.land/README.md) | [sase-80](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cc99b7a`](https://github.com/sase-org/sase/commit/cc99b7a3bbb13ab7273abe1d44e3aed9d6852bf3) | fix(axe): resolve state paths at call time (sase-80.1) | [sase-80.1](sase-80.1.md) | 2026-07-20 08:06:19 EDT |
| sase | [`70ed5fa`](https://github.com/sase-org/sase/commit/70ed5fa962ea3e3e69f94adeecbc643e8bd2098c) | fix(axe): re-resolve stranded wait dependencies (sase-80.4) | [sase-80.4](sase-80.4.md) | 2026-07-20 08:06:44 EDT |
| sase | [`969970b`](https://github.com/sase-org/sase/commit/969970bcb7a7cdd757cb78bcfe5eaf2bdef9e2e9) | fix(axe): guard daemon lifecycle under pytest (sase-80.2) | [sase-80.2](sase-80.2.md) | 2026-07-20 08:35:53 EDT |
| sase | [`c58324d`](https://github.com/sase-org/sase/commit/c58324d551049351648e0cfe2ba83c26e0e9418a) | fix(axe): recover wedged lifecycle locks (sase-80.3) | [sase-80.3](sase-80.3.md) | 2026-07-20 10:10:38 EDT |
| sase | [`dae1b3e`](https://github.com/sase-org/sase/commit/dae1b3ebe6e427684b416bf10a99fc8deb3df2e0) | test: cover axe outage recovery across layers (sase-80.5) | [sase-80.5](sase-80.5.md) | 2026-07-20 10:25:14 EDT |
| sase--plans | [`sase--plans@9254b09`](https://github.com/sase-org/sase--plans/commit/9254b0928c37f7b9d791d7e863a2b23e2101b30c) | Mark axe\_test\_isolation\_leak plan done (sase-80) | [sase-80](README.md) | 2026-07-20 10:32:49 EDT |
