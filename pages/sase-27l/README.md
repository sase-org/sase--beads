# Bead: sase-27l — sase monitor list takes over 45 seconds because it re-checks every finished monitor's delivery

[Bead Pages](../README.md) / sase-27l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27e](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27e/README.md) · **Size:** large
**Created:** 2026-12-29 12:35:32 EST

## Description

`sase monitor list` does not finish in 45-50 seconds on athena, even though it shows only active monitors by default.

Seen three times on 2026-12-29 while researching sase-27e (load average 22-28 on 64 cores):

- `timeout 45 sase monitor list -j` was killed (exit 124) with no output.
- `timeout 50 sase monitor list --all --json` printed nothing before it was killed.
- A 50 second faulthandler dump of `sase monitor list -j` was inside
  `list_monitors` (store.py:259) -> `reconcile_terminal_deliveries` (store.py:286)
  -> `reconcile_terminal_delivery` (resume.py:241) -> `load_frozen_monitor_result`
  (followup_continuation.py:29), reading a file.

Likely cause: `list_monitors` loads every monitor in every project and then checks the
delivery state of every finished one, reading files for each, before the command filters
to active monitors. The work therefore grows with all monitor history. This rests on one
stack sample; how the time splits between this step and the earlier proc and
dead-supervisor sweeps was not measured.

Possible direction: check deliveries only for finished monitors that still owe one, or
move that repair out of the read path. Keep the guarantee that an old pending delivery is
eventually recovered.

---

\## Bug

- **Location:** `src/sase/monitor/store.py: list_monitors / reconcile_terminal_deliveries`

On athena, run: time timeout 50 sase monitor list -j. It is killed before it prints anything.

sase monitor list is unusable on a machine with a long monitor history, and any caller of list_monitors pays the same cost.

## Lineage

```mermaid
flowchart TD
    n0["sase-27l: sase monitor list takes over 45 seconds because it re-checks every finished monitor's delivery [open]"]
```
