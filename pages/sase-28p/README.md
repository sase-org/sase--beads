# Bead: sase-28p — The pytest temp-leak guard blames the suite for files that other agents write

[Bead Pages](../README.md) / sase-28p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 22:53:14 EST

## Description

\## Bug

- **Location:** `tests/_tmp_leak_guard.py:find_leaked_entries and FOREIGN_ENTRY_PATTERNS`

Run sase tool run check while another agent writes a file with a new name straight into ~/.cache/sase/tmp. In ToolRun fbd6827cd4e489ebc3f2562f884677b4 all 70897 tests passed and the stage exited 1, because agent sase-23j.1.3 wrote six scratch files (final_ctx.json, mkgate.py, testwatch.sh and others) there during the 23-minute run. The guard compares two listings and cannot tell who created an entry.

A long green check fails for a reason that no change to the tree can fix. Suggested direction: watch only roots that belong to this suite, or prove that a process of the suite created an entry.

## Lineage

```mermaid
flowchart TD
    n0["sase-28p: The pytest temp-leak guard blames the suite for files that other agents write [open]"]
```
