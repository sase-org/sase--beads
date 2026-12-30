# Bead: sase-28o — test\_output\_option\_keeps\_e15 races with its own refused command

[Bead Pages](../README.md) / sase-28o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 22:53:04 EST

## Description

\## Flake report

- **Test:** `tests/monitor/test_monitor_tool_handoff.py::test_output_option_keeps_e15`
- **Repro:** `sase tool run check`

1 failure on a loaded host, then only passes on the same tree. Root cause: the inner 'sase tool run -q check' is refused and exits with code 2 by itself after about 0.5 s on an idle host. If that comes before stop_monitor, the monitor ends as failed and the test, which expects stopped, fails. A command that stays alive until it is stopped, or a test that accepts both ends, would fix it.

## Lineage

```mermaid
flowchart TD
    n0["sase-28o: test_output_option_keeps_e15 races with its own refused command [open]"]
```
