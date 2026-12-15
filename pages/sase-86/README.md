# Bead: sase-86 — Fast test suite under multi-agent load

[Bead Pages](../README.md) / sase-86

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-20 10:59:52 EDT · **Closed:** 2026-07-20 14:35:22 EDT
**Plan:** [202607/fast\_test\_suite.md](https://github.com/sase-org/sase--plans/blob/main/202607/fast_test_suite.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/fast_test_suite.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/fast_test_suite.md

<!-- sase:links:end -->

## Description

A solo `just test` on athena completes at least 2x faster than today's ~4-minute wall time with an identical test selection and no weakened assertions, and any number of concurrent agent suite runs share one host-wide worker budget so every run starts promptly and total resource use stays bounded below the levels that caused the 2026-07-20 host meltdown.

## Notes

[2026-07-20T18:40:05Z · bryanbugyi34@gmail.com] COMMIT: d5b5ef49

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-86.1](sase-86.1.md) | Host worker-token budget | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-86.2](sase-86.2.md) | ACE pilot harness cost reduction | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-86.3](sase-86.3.md) | Top-offender test optimizations | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-86.4](sase-86.4.md) | Distribution scheduling and stragglers | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-86.5](sase-86.5.md) | Fixed recipe overhead trim | ✓ closed | small | 2026-07-20 | 1 | 1 |
| [sase-86.6](sase-86.6.md) | Verification under concurrent load | ✓ closed | small | 2026-07-20 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-86: Fast test suite under multi-agent load [closed]"]
    n1["sase-86.1: Host worker-token budget [closed]"]
    n2["sase-86.2: ACE pilot harness cost reduction [closed]"]
    n3["sase-86.3: Top-offender test optimizations [closed]"]
    n4["sase-86.4: Distribution scheduling and stragglers [closed]"]
    n5["sase-86.5: Fixed recipe overhead trim [closed]"]
    n6["sase-86.6: Verification under concurrent load [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-86.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-86.1.md) | [sase-86.1](sase-86.1.md) | 1 |
| [bbugyi200.athena.sase-86.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-86.2.md) | [sase-86.2](sase-86.2.md) | 1 |
| [bbugyi200.athena.sase-86.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-86.3.md) | [sase-86.3](sase-86.3.md) | 1 |
| [bbugyi200.athena.sase-86.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-86.4.md) | [sase-86.4](sase-86.4.md) | 1 |
| [bbugyi200.athena.sase-86.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-86.5/README.md) | [sase-86.5](sase-86.5.md) | 1 |
| [bbugyi200.athena.sase-86.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-86.6/README.md) | [sase-86.6](sase-86.6.md) | 1 |
| [bbugyi200.athena.sase-86.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-86.land/README.md) | [sase-86](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4c46711`](https://github.com/sase-org/sase/commit/4c46711115fa8de5c9098798f3c9f1b26e862b61) | perf(test): cache setup environment validation (sase-86.5) | [sase-86.5](sase-86.5.md) | 2026-07-20 11:33:11 EDT |
| sase | [`6903e78`](https://github.com/sase-org/sase/commit/6903e78ec41cea2b98ce28c12d1db85fa5214647) | perf(test): reduce ACE pilot harness startup cost (sase-86.2) | [sase-86.2](sase-86.2.md) | 2026-07-20 11:53:07 EDT |
| sase | [`8599baa`](https://github.com/sase-org/sase/commit/8599baa3a93e6c1c4a8c1f05b6f0c014b64aa322) | feat(test): add host-global pytest worker budget (sase-86.1) | [sase-86.1](sase-86.1.md) | 2026-07-20 12:07:28 EDT |
| sase | [`8e544a3`](https://github.com/sase-org/sase/commit/8e544a398f7f733dfe92245b1941aee7813e499e) | perf(tests): distribute parallel tests with work stealing (sase-86.4) | [sase-86.4](sase-86.4.md) | 2026-07-20 13:02:45 EDT |
| sase | [`a0a09b2`](https://github.com/sase-org/sase/commit/a0a09b22a176d4449acbead9b7b6051efc9c8f81) | perf(test): reduce top-offender suite runtime (sase-86.3) | [sase-86.3](sase-86.3.md) | 2026-07-20 13:20:55 EDT |
| sase | [`9f4b529`](https://github.com/sase-org/sase/commit/9f4b529fbb9c2ea63d461c3823ceff9d1db16034) | fix: harden suite verification under load (sase-86.6) | [sase-86.6](sase-86.6.md) | 2026-07-20 14:30:19 EDT |
| sase--plans | [`sase--plans@7309db0`](https://github.com/sase-org/sase--plans/commit/7309db090fb79dafd8e8015dcdd3d4cd03ba08dc) | chore(plans): mark fast\_test\_suite plan done (sase-86) | [sase-86](README.md) | 2026-07-20 14:40:09 EDT |
