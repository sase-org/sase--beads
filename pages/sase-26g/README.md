# Bead: sase-26g — Hijack recovery canaries fail in the Master Gate with an expected hijack ID from another test

[Bead Pages](../README.md) / sase-26g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25r.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.land/README.md) · **Size:** large
**Created:** 2026-12-27 21:17:23 EST

## Description

Found by the `sase-25r.1` land agent while checking CI. The epic did not cause it.

Hijack recovery canaries in `tests/fakey/test_agent_hijack_canary.py` fail in the Master Gate on two commits in a row:

- `670db69a` (run 52199265239): `test_monitor_hijack_continue_same_workspace`, `test_monitor_hijack_rerun_same_workspace`, `test_anonymous_tmp_workflow_hijack_continue_same_workspace`, `test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace`
- `1d091733`: the same, except for the rerun case

They are not among the failures of `5e109df8` or `8759215d`.

`recover continue` is refused with `hijack_mismatch`, and the expected ID is `h-123`. No canary uses that value. It is a fixture value of the hijack recovery unit tests (`tests/_agent_hijack_recover_helpers.py` and others), and the rerun case even prints canned actions. So another test in the shard most likely leaves a fake in place. New test files change which tests share a worker, which would explain why it appeared with a commit about something else. This was not proven locally.

Next step: find the test that leaks. Run the canaries after the hijack recovery tests in one process.

---

\## CI failure

- **Node:** `tests/fakey/test_agent_hijack_canary.py::test_monitor_hijack_continue_same_workspace`

The same nodes fail on two commits in a row with the same foreign ID, h-123. That points to a leak between tests that depends on their order, not to timing.

## Lineage

```mermaid
flowchart TD
    n0["sase-26g: Hijack recovery canaries fail in the Master Gate with an expected hijack ID from another test [open]"]
```
