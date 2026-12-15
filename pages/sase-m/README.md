# Bead: sase-m — Speed Up the 20 Slowest Tests

[Bead Pages](../README.md) / sase-m

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-04-24 10:30:42 EDT · **Closed:** 2026-04-24 10:57:35 EDT
**Plan:** [202604/speed\_up\_slow\_tests.md](https://github.com/sase-org/sase--plans/blob/main/202604/speed_up_slow_tests.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202604/speed_up_slow_tests.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202604/speed_up_slow_tests.md

<!-- sase:links:end -->

## Description

Reduce wall-clock of just test by cutting the slowest-20 test durations by >=60% without losing coverage or introducing flakiness.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-m.1](sase-m.1.md) | Phase 1: Eliminate subprocess work in CommitWorkflow tests | ✓ closed | small | 2026-04-24 | 0 | 0 |
| [sase-m.2](sase-m.2.md) | Phase 2: Remove redundant polling sleep in Textual Pilot helpers | ✓ closed | small | 2026-04-24 | 0 | 1 |
| [sase-m.3](sase-m.3.md) | Phase 3: Gate PDF integration test + verification sweep | ✓ closed | small | 2026-04-24 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-m: Speed Up the 20 Slowest Tests [closed]"]
    n1["sase-m.1: Phase 1: Eliminate subprocess work in CommitWorkflow tests [closed]"]
    n2["sase-m.2: Phase 2: Remove redundant polling sleep in Textual Pilot helpers [closed]"]
    n3["sase-m.3: Phase 3: Gate PDF integration test + verification sweep [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3af8a17`](https://github.com/sase-org/sase/commit/3af8a17cceb3ad2d33f9240911033b4345438524) | ref: drop redundant polling sleep in Textual Pilot helpers (sase-m.2) | [sase-m.2](sase-m.2.md) | 2026-04-24 10:49:19 EDT |
| sase | [`4c78426`](https://github.com/sase-org/sase/commit/4c7842661642ae6e6bb0cca48ec1d21cd93d2810) | chore: gate PDF integration test behind a \`slow\` marker (sase-m.3) | [sase-m.3](sase-m.3.md) | 2026-04-24 10:54:26 EDT |
