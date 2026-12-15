# Bead: sase-1jl — test\_nested\_run\_has\_parent\_and\_no\_duplicate\_logs fails under the scoped check lane, passes in isolation

[Bead Pages](../README.md) / sase-1jl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1j6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.land.md) · **Size:** large
**Created:** 2026-10-09 23:15:59 EDT · **Closed:** 2026-10-26 13:59:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18t][1] | Neighboring tool-run test flaking under the full lane |
| related | [bead:sase-1l6][2] | Adjacent ToolRun recording flake with incomplete run identity; distinct contract, shared root unproved |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18t/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l6/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_executor.py::test_nested_run_has_parent_and_no_duplicate_logs`
- **Repro:** `sase tool run check (run 1cf7efd448d1a406baca9f3dc6a33bd4)`

2026-10-09 master 05bab368af: failed once in the scoped test lane of sase tool run check (54579 passed, 16 failed); passed 3/3 in isolation at HEAD and at pre-epic base 70c51adbdd. Parallel-only failure; fail rate unknown.

## Notes

[2026-10-26T17:59:42Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 4d8940d4b7 (2026-10-14T17:54Z) raises the nested-parent lookup busy timeout to 1s in src/sase/tool/ownership.py and scrubs ambient SASE_AGENT/monitor env in the test (the StopIteration root cause); last failure 10-14 16:37Z.

## +1 Evidence

> **+1** by `sase-1kj.land` · 2026-10-14 00:36:21 EDT
> **Observed since:** 2026-10-14 00:14:49 EDT
>
> Proposed by sase-1kj.2 (note #2, epic sase-1kj): tests/tool/test_executor.py::test_nested_run_has_parent_and_no_duplicate_logs raised StopIteration in the scoped check lane on 2026-10-13 (just check run 344ff26041c317293b9934407e16a7e8, host loadavg 16.7 on 64 CPUs) while sase-1kj.2 changed only src/sase/ace/tui/tool_runs/loader.py; it passed in isolation on both the dirty tree and the clean base.

> **+1** by `10f--3` · 2026-10-14 12:50:24 EDT
> **Observed since:** 2026-10-14 12:39:21 EDT
>
> Reproduced 2026-10-14 on just check tool run 5392a1717b10d3e83f89b57a01434291 (monitor epn8kz71a5p8): StopIteration at tests/tool/test_executor.py:209 because neither of two listed runs had parent_run_id. Full-suite xdist after a models.yml catalog change; isolation on the same tree passed (1 passed in 2.38s). Ambient SASE_AGENT is still present in executor _home, so a nested child can be recorded as a second root.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jl: test_nested_run_has_parent_and_no_duplicate_logs fails under the scoped check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kj.2][1] | Need flake status for nested tool-run test | 1 |
| read-by | [agent:sase-1ph.2][2] | flake-baseline owner verification for sase-1ph.2 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kj.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.2/README.md

<!-- sase:referenced-by:end -->
