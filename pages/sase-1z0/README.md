# Bead: sase-1z0 — test\_watchdog\_records\_pump\_stall\_stack\_and\_recovery flakes when its reader parses a half-written tui\_stalls.jsonl line

[Bead Pages](../README.md) / sase-1z0

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.land/README.md) · **Size:** small
**Created:** 2026-12-15 20:15:01 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/util/test_stall_watchdog_pump.py::test_watchdog_records_pump_stall_stack_and_recovery`
- **Repro:** `sase tool run check (escalated full lane)`

Seen by phase bead sase-1yu.4 (epic sase-1yu, note #1) in the escalated full lane of
`sase tool run check` run 2270017923b8a40451de0af13af57513: the test failed with
`JSONDecodeError: Unterminated string at char 4020` while
`_stall_watchdog_support._read_records` json-parsed a `tui_stalls.jsonl` line the
watchdog was still writing. The same test passed when rerun in isolation on the
unchanged tree. Fail rate observed: 1 of 1 loaded full-lane runs, 0 of the isolated
reruns. Serial: passes; parallel full-suite load: failed once.

Likely root cause: the reader does not tolerate a trailing partial line. The fix is to
skip (or wait for) an unterminated final line in `_read_records` rather than parse it.
The failing commit-expectation chip phase did not touch the stall watchdog.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z0: test_watchdog_records_pump_stall_stack_and_recovery flakes when its reader parses a half-written tui_stalls.jsonl line [open]"]
```
