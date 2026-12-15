# Bead: sase-1jk — test\_watchdog\_reports\_ended\_join\_monitor fails under the scoped check lane, passes in isolation

[Bead Pages](../README.md) / sase-1jk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1j6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.land.md) · **Size:** large
**Created:** 2026-10-09 23:15:54 EDT · **Closed:** 2026-10-26 13:59:40 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18t][1] | Neighboring tool-run test flaking under the full lane |
| related | [bead:sase-1k0][2] | Sibling watchdog test in the same sase tool detach/join area that also fails only under the loaded check lane; likely shares load-sensitive timing. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18t/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1k0/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_detach.py::test_watchdog_reports_ended_join_monitor`
- **Repro:** `sase tool run check (run 1cf7efd448d1a406baca9f3dc6a33bd4)`

2026-10-09 master 05bab368af: failed once in the scoped test lane of sase tool run check (54579 passed, 16 failed); passed 3/3 in isolation at HEAD and at pre-epic base 70c51adbdd. Parallel-only failure; fail rate unknown.

## Notes

[2026-10-26T17:59:40Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 0a1bdf5279 (10-13) makes tests/tool/test_detach.py::_settle_run_id read with busy_timeout_ms=5000 and retry 'tool run store is busy', the first error in most retained failure logs; last failure 10-10.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jk: test_watchdog_reports_ended_join_monitor fails under the scoped check lane, passes in isolation [closed]"]
```
