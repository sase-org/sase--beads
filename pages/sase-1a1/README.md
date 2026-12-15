# Bead: sase-1a1 — test\_run\_ace\_app\_does\_not\_join\_default\_executor\_worker fails once under a loaded full lane, passes on rerun

[Bead Pages](../README.md) / sase-1a1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17x.13.10.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.13.10.land/README.md) · **Size:** large
**Created:** 2026-09-25 20:54:03 EDT · **Closed:** 2026-10-27 09:03:03 EDT

## Description

Proposed by phase sase-17x.13.10.4 (PROPOSED FOLLOW-UP note #2, 2026-09-25 ~18:59Z) and routed by the sase-17x.13.10 land agent. The test failed once in that phase's full scoped-escalated lane at host load ~20 and passed on rerun on the same tree; the phase touched only Command Line completion code. Likely load-sensitive timing; root cause not investigated. It passed in the land agent's own full lane (47647 passed) later the same day.

---

\## Flake report

- **Test:** `tests/main/test_ace_handler.py::test_run_ace_app_does_not_join_default_executor_worker`
- **Repro:** `sase tool run check (escalated full lane at host load ~20)`

1 fail then 1 pass on an unchanged tree (phase sase-17x.13.10.4), then passed again in a later full lane; failed only under parallel load, no serial failure observed.

## Notes

[2026-10-27T13:03:03Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_run_ace_app_does_not_join_default_executor_worker has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-1a1: test_run_ace_app_does_not_join_default_executor_worker fails once under a loaded full lane, passes on rerun [closed]"]
```
