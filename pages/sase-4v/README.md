# Bead: sase-4v — Vim-style Forward/Reverse Search in the Prompt Input Widget

[Bead Pages](../README.md) / sase-4v

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-06-17 18:23:07 EDT · **Closed:** 2026-06-17 19:45:04 EDT
**Plan:** [202606/prompt\_input\_search.md](https://github.com/sase-org/sase--plans/blob/main/202606/prompt_input_search.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202606/prompt_input_search.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202606/prompt_input_search.md

<!-- sase:links:end -->

## Notes

[2026-06-17T23:51:05Z · bryanbugyi34@gmail.com] COMMIT: 60beee8e5

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-4v.1](sase-4v.1.md) | Phase 1 — Match engine + highlight overlay (foundation, not yet wired to keys) | ✓ closed | small | 2026-06-17 | 1 | 1 |
| [sase-4v.2](sase-4v.2.md) | Phase 2 — Interactive incremental search (/ and ?, command line, confirm/cancel) | ✓ closed | small | 2026-06-17 | 1 | 1 |
| [sase-4v.3](sase-4v.3.md) | Phase 3 — Repeat (n/N), wrap/feedback, edge-cases, multi-pane, and visual polish | ✓ closed | small | 2026-06-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-4v: Vim-style Forward/Reverse Search in the Prompt Input Widget [closed]"]
    n1["sase-4v.1: Phase 1 — Match engine + highlight overlay (foundation, not yet wired to keys) [closed]"]
    n2["sase-4v.2: Phase 2 — Interactive incremental search (/ and ?, command line, confirm/cancel) [closed]"]
    n3["sase-4v.3: Phase 3 — Repeat (n/N), wrap/feedback, edge-cases, multi-pane, and visual polish [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-4v.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4v.1/README.md) | [sase-4v.1](sase-4v.1.md) | 1 |
| [bbugyi200.athena.sase-4v.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4v.2/README.md) | [sase-4v.2](sase-4v.2.md) | 1 |
| [bbugyi200.athena.sase-4v.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4v.3/README.md) | [sase-4v.3](sase-4v.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5e1a766`](https://github.com/sase-org/sase/commit/5e1a7667962fdd2554a329883c5d1fe439d3e83d) | feat(tui): add prompt search highlight foundation (sase-4v.1) | [sase-4v.1](sase-4v.1.md) | 2026-06-17 18:57:04 EDT |
| sase | [`97fc3cb`](https://github.com/sase-org/sase/commit/97fc3cb2894081abfd22dc19b57ba2b4d5da55cc) | feat(tui): add interactive prompt input search (sase-4v.2) | [sase-4v.2](sase-4v.2.md) | 2026-06-17 19:15:11 EDT |
| sase | [`f8d2ca3`](https://github.com/sase-org/sase/commit/f8d2ca347e22f6f2571f447ba29105ab39e0abad) | feat(tui): add repeat prompt search (sase-4v.3) | [sase-4v.3](sase-4v.3.md) | 2026-06-17 19:37:23 EDT |
