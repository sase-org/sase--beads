# Bead: sase-1ai — TUI app import CPU budget test exceeds 5s under parallel load

[Bead Pages](../README.md) / sase-1ai

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aa.land` · **Size:** large
**Created:** 2026-09-26 07:44:40 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-136][1] | Same startup import test; earlier wall-clock flake was fixed, while this report measures process CPU under parallel load |
| related | [bead:sase-13p][2] | Same test but the existing task tracks a module-count overrun, while this task tracks an intermittent CPU-time overrun |
| related | [bead:sase-1uv][3] | Same startup import test; sase-1ai tracks an intermittent CPU-time overrun under load, while this task tracks the deterministic source-footprint overrun |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-136/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13p/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1uv/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1aa.2 note #1. A full parallel run measured 5.21s process CPU against the 5.0s budget; the same node passed alone at 4.23s with 3365 modules under the 3400 cap and passed on the clean base. The current isolated rerun also passed. Diagnose CPU variability or import work under contention while preserving the startup guard. Distinct from sase-13p module-count overrun and the wall-clock issue fixed by sase-136.

---

\## Flake report

- **Test:** `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget`
- **Repro:** `just check (parallel scoped/full lane); isolate with .venv/bin/python -m pytest tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget -q`

One full parallel failure at 5.21s CPU; solo 4.23s on unchanged tree, clean-base pass, current solo pass. Parallel-only so far, fail rate 1 observed full lane / 0 isolated.

## +1 Evidence

> **+1** by `ce` · 2026-11-04 17:41:18 EST
> **Observed since:** 2026-11-04 15:35:16 EST
>
> Independent recurrence during approved Codex parser implementation on HEAD 34b09fa219b5e4fd07f5d1e45166c4d40431b426, ToolRun da5474658f5a1ca37b10d0d7f368379d; 59979 passed, 9 failed, 32 skipped. test_tui_app_import_stays_under_startup_budget measured 5.9185s CPU against its 5s budget in the seven-worker full lane, then passed in the unchanged-tree focused rerun. This is the CPU-budget failure, not a module-count overrun.
>
> **References:** file:explicit:3727ef9b3441f725f36d89a4

## References

- file:explicit:6e43ab4794c3433b6c8b6a35
- file:explicit:3727ef9b3441f725f36d89a4

## Lineage

```mermaid
flowchart TD
    n0["sase-1ai: TUI app import CPU budget test exceeds 5s under parallel load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ce][1] | Distinguish existing CPU-budget and bounded-drain failures from new follow-ups | 1 |
| read-by | [agent:sase-1uu.land][2] | Candidate duplicate for the sase-1uu.2 import-budget follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ce.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uu.land/README.md

<!-- sase:referenced-by:end -->
