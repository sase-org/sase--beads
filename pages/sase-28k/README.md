# Bead: sase-28k — sase monitor list --json can print launch\_scratch\_cleanup lines before its JSON

[Bead Pages](../README.md) / sase-28k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 22:52:20 EST

## Description

\## Bug

- **Location:** `src/sase/monitor/_proc_adapter_followup.py (cleanup_launch_scratch_key) and src/sase/axe/run_agent_runner_scratch.py (the launch_scratch_cleanup line)`

Let a monitor's supervisor die, then run sase monitor list --json so that the listing settles it. One {"event": "launch_scratch_cleanup", ...} line per settled monitor goes to stdout before the JSON document, and json.loads of the whole output fails. Seen in the reboot end-to-end test, which reads the metadata instead.

Scripts that parse the output fail exactly when a monitor was just lost, for example after a restart. Suggested fix: write that line to stderr or the log when the caller is a CLI read.

## Lineage

```mermaid
flowchart TD
    n0["sase-28k: sase monitor list --json can print launch_scratch_cleanup lines before its JSON [open]"]
```
