# Bead: sase-dg — Stabilize parallel metadata-search commit-repeat test

[Bead Pages](../README.md) / sase-dg

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-da.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-da.land/README.md)
**Created:** 2026-08-01 10:56:22 EDT · **Closed:** 2026-08-05 14:59:54 EDT

## Previously Closed

> ↺ Closed 2026-08-01T15:00:09Z · canceled
>
> Let's let this flake slide.
>
> Reopened 2026-08-03T15:16:39Z by a +1 from @sase-en.land

## Description

Proposed by sase-da.4: tests/ace/tui/test_agent_metadata_search.py::test_inline_metadata_search_commit_repeat_q_and_passthrough failed during a parallel just test run but passes in isolation (independently reconfirmed by the sase-da land audit). Investigate shared TUI/task state or timing leakage under pytest-xdist, make the test deterministic without weakening its commit-repeat and passthrough assertions, and verify it repeatedly in parallel.

## +1 Evidence

> **+1** by `sase-en.land` · 2026-08-03 11:16:39 EDT
>
> Independent reproduction on 2026-08-03 during sase-en landing: after the dependency-floor and visual-helper fixes, full just check failed tests/ace/tui/test_agent_metadata_search.py::test_inline_metadata_search_reverse_key_override under xdist/full-suite load after 25,815 passed / 7 skipped, while the exact node passed immediately in isolation with -n 0 (1.92s call, 2.65s total). This appears to be the same metadata-search suite-load timing family as the original commit-repeat report, not a regression from the sase-core-rs floor.

## Lineage

```mermaid
flowchart TD
    n0["sase-dg: Stabilize parallel metadata-search commit-repeat test [closed]"]
```
