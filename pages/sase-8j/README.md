# Bead: sase-8j — Runner concurrency statistics

[Bead Pages](../README.md) / sase-8j

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8j.land`
**Created:** 2026-07-21 16:28:12 EDT · **Closed:** 2026-07-21 18:28:46 EDT
**Plan:** [202607/runners\_statistics.md](https://github.com/sase-org/sase--plans/blob/main/202607/runners_statistics.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/runners_statistics.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/runners_statistics.md

<!-- sase:links:end -->

## Description

The SASE Admin Center Statistics tab gains a responsive Runners view that accurately and beautifully explains runner-slot occupancy throughout the selected time range with exact totals, time shares, and bounded trend slices.

## Notes

[2026-07-21T22:31:14Z · bryanbugyi34@gmail.com] COMMIT: 5abc8eaf

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-8j.1](sase-8j.1.md) | Core runner-occupancy analytics | ✓ closed | medium | 2026-07-21 | 1 | 1 |
| [sase-8j.2](sase-8j.2.md) | Python statistics model contract | ✓ closed | small | 2026-07-21 | 1 | 1 |
| [sase-8j.3](sase-8j.3.md) | Runners Statistics experience | ✓ closed | medium | 2026-07-21 | 1 | 1 |
| [sase-8j.4](sase-8j.4.md) | End-to-end verification and visual acceptance | ✓ closed | small | 2026-07-21 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-8j: Runner concurrency statistics [closed]"]
    n1["sase-8j.1: Core runner-occupancy analytics [closed]"]
    n2["sase-8j.2: Python statistics model contract [closed]"]
    n3["sase-8j.3: Runners Statistics experience [closed]"]
    n4["sase-8j.4: End-to-end verification and visual acceptance [closed]"]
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
| [bbugyi200.athena.sase-8j.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8j.1.md) | [sase-8j.1](sase-8j.1.md) | 1 |
| [bbugyi200.athena.sase-8j.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8j.2/README.md) | [sase-8j.2](sase-8j.2.md) | 1 |
| [bbugyi200.athena.sase-8j.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8j.3.md) | [sase-8j.3](sase-8j.3.md) | 1 |
| [bbugyi200.athena.sase-8j.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8j.land/README.md) | [sase-8j](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e6de07b`](https://github.com/sase-org/sase-core/commit/e6de07b283c6c28004e98bf9edda9c011388a40e) | feat(agent-stats): add runner occupancy analytics (sase-8j.1) | [sase-8j.1](sase-8j.1.md) | 2026-07-21 16:59:55 EDT |
| sase | [`624adb3`](https://github.com/sase-org/sase/commit/624adb3d843b107513ee4d150d3102abe8a9a9a5) | feat(stats): add Python runner-occupancy view model contract (sase-8j.2) | [sase-8j.2](sase-8j.2.md) | 2026-07-21 17:34:06 EDT |
| sase | [`6c052e8`](https://github.com/sase-org/sase/commit/6c052e8169789a0b4ffa1fd536cf642c9a9bd88f) | feat(tui): add runner statistics experience (sase-8j.3) | [sase-8j.3](sase-8j.3.md) | 2026-07-21 18:07:24 EDT |
| sase--plans | [`sase--plans@5abc8ea`](https://github.com/sase-org/sase--plans/commit/5abc8eafeaba2b5f54b2f2b9021f62a5e93801ac) | docs: mark runner statistics plan done (sase-8j) | [sase-8j](README.md) | 2026-07-21 18:31:14 EDT |
