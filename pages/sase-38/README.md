# Bead: sase-38 — Agents STARTING Status Plan

[Bead Pages](../README.md) / sase-38

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-12 17:19:25 EDT · **Closed:** 2026-05-12 18:54:55 EDT
**Plan:** [202605/agents\_starting\_status.md](https://github.com/sase-org/sase--plans/blob/main/202605/agents_starting_status.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/agents_starting_status.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/agents_starting_status.md

<!-- sase:links:end -->

## Notes

[2026-05-12T21:19:25Z · bryanbugyi34@gmail.com] COMMIT: 190687579

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-38.1](sase-38.1.md) | Phase 1: Define The Lifecycle Contract | ✓ closed | small | 2026-05-12 | 0 | 0 |
| [sase-38.2](sase-38.2.md) | Phase 2: Record RUN At The Correct Point | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-38.3](sase-38.3.md) | Phase 3: Update Agents Tab Presentation | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-38.4](sase-38.4.md) | Phase 4: Rename Timestamp Labels And Runtime Inputs | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-38.5](sase-38.5.md) | Phase 5: Update Scan, CLI, And Integration Mirrors | ✓ closed | small | 2026-05-12 | 0 | 2 |
| [sase-38.6](sase-38.6.md) | Phase 6: End-To-End And Visual Verification | ✓ closed | small | 2026-05-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-38: Agents STARTING Status Plan [closed]"]
    n1["sase-38.1: Phase 1: Define The Lifecycle Contract [closed]"]
    n2["sase-38.2: Phase 2: Record RUN At The Correct Point [closed]"]
    n3["sase-38.3: Phase 3: Update Agents Tab Presentation [closed]"]
    n4["sase-38.4: Phase 4: Rename Timestamp Labels And Runtime Inputs [closed]"]
    n5["sase-38.5: Phase 5: Update Scan, CLI, And Integration Mirrors [closed]"]
    n6["sase-38.6: Phase 6: End-To-End And Visual Verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`85305d5`](https://github.com/sase-org/sase/commit/85305d599a29f47e0134b408c8ef3ef7fc5ada1c) | fix: record agent run start at execution boundary (sase-38.2) | [sase-38.2](sase-38.2.md) | 2026-05-12 17:47:10 EDT |
| sase | [`3e5cf34`](https://github.com/sase-org/sase/commit/3e5cf34c94491a8fbecd42a7e14270d570e7c899) | feat: show starting agents in the Agents tab (sase-38.3) | [sase-38.3](sase-38.3.md) | 2026-05-12 18:11:47 EDT |
| sase | [`4757560`](https://github.com/sase-org/sase/commit/47575609b25e60d2c5bed8eb6bf098de2450d201) | feat: Use RUN timestamps for agent runtimes (sase-38.4) | [sase-38.4](sase-38.4.md) | 2026-05-12 18:30:24 EDT |
| sase-core | [`sase-core@9a4627f`](https://github.com/sase-org/sase-core/commit/9a4627f78a39f402a3b51a35ed67393e06bc8a3e) | fix: classify pre-run agent records as starting (sase-38.5) | [sase-38.5](sase-38.5.md) | 2026-05-12 18:40:38 EDT |
| sase | [`c76f6c6`](https://github.com/sase-org/sase/commit/c76f6c660ff67e3c6ed20efa0a7019bc756a8ba2) | fix: preserve starting agents in scan mirrors (sase-38.5) | [sase-38.5](sase-38.5.md) | 2026-05-12 18:42:13 EDT |
| sase | [`138742d`](https://github.com/sase-org/sase/commit/138742da19cf90232b25208b5afdd7c4401e8727) | chore: Add SDD prompt and plan for finish\_sase\_38 (sase-38) | [sase-38](README.md) | 2026-05-12 18:55:12 EDT |
