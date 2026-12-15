# Bead: sase-f5 — Stabilize notification custom-gate tracked-executor test under full-suite load

[Bead Pages](../README.md) / sase-f5

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-f1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-f1.land.md) · **Size:** small
**Created:** 2026-08-03 17:08:17 EDT · **Closed:** 2026-08-05 14:59:54 EDT

## Description

Clean-tree landing verification for sase-f1 on 2026-08-03 reached the full pytest stage after lint/validation passed, then failed tests/ace/tui/test_notification_custom_gate.py::test_tracked_executor_reports_terminal_and_extra_commands_live in the 26-worker just check run. The exact node passed immediately afterward when rerun with the known lock-timeout node through just test, so this appears to be full-suite load/order sensitivity rather than a deterministic code regression. Scope: reproduce the full-suite or parallel-order dependence, identify the notification/custom-gate tracked executor state leak or timing issue, and make the test deterministic without weakening the terminal/extra-command assertions.

## Lineage

```mermaid
flowchart TD
    n0["sase-f5: Stabilize notification custom-gate tracked-executor test under full-suite load [closed]"]
```
