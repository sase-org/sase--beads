# Bead: sase-25v — test\_timeout\_kills\_term\_ignoring\_descendant\_after\_leader\_exits reads its readiness file before the PID is written

[Bead Pages](../README.md) / sase-25v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 12:22:26 EST

## Description

Seen by the `sase-252.1.5.1` land agent while reading Master Gate results. The commit that failed (99426f979a, run 52134567624, shard 5) does not touch this area, and the next push passed.

Root cause: a race in the test's helper. The leader process calls `leader_ready.write_text(str(child.pid))`, which creates the file and then fills it. `_wait_for_file` in `tests/test_fix_tui_screenshots_exec_timeout.py` returns as soon as the file exists, so it can read an empty string, and `int('')` raises.

Fix direction: let `_wait_for_file` go on polling while the file is empty, or let the child write a temporary file and rename it.

---

\## Flake report

- **Test:** `tests/test_fix_tui_screenshots_exec_timeout.py::test_timeout_kills_term_ignoring_descendant_after_leader_exits`
- **Repro:** ``

One failure seen: Master Gate run 52134567624 (99426f979a, shard 5, 2026-12-27) with ValueError: invalid literal for int() with base 10: ''. Runs 52131048125 before it and 52140337419 after it passed. The file did not change in between. No fail rate was measured, and it was not reproduced locally.

## Lineage

```mermaid
flowchart TD
    n0["sase-25v: test_timeout_kills_term_ignoring_descendant_after_leader_exits reads its readiness file before the PID is written [open]"]
```
