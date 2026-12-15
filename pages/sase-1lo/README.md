# Bead: sase-1lo — test\_tool\_run\_survives\_observer\_stop\_and\_reconnect times out waiting for its proc under the loaded scoped check lane, passes in isolation

[Bead Pages](../README.md) / sase-1lo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** large
**Created:** 2026-10-16 16:31:22 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_update_restart_lifecycle.py::test_tool_run_survives_observer_stop_and_reconnect`
- **Repro:** `sase tool run check (escalated scoped lane under host load)`

Failed once with 'TimeoutError: timed out waiting for proc 29q1a6chea8r' in ToolRun ba2799f197dadd82605f4c5078f1f35b (2026-10-16, sase-1lh.3 visual-recapture diff that does not touch update/restart or proc code). Passed serially in isolation on master 97825eee1d (sase-1lh lander, 2026-10-16). 1 observed failure; fail rate unknown; root cause unproven, hence size large.

## Lineage

```mermaid
flowchart TD
    n0["sase-1lo: test_tool_run_survives_observer_stop_and_reconnect times out waiting for its proc under the loaded scoped check lane, passes in isolation [ready]"]
```
