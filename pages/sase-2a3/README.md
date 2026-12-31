# Bead: sase-2a3 — Don't count the wait for a check slot against a verify monitor's time budget

[Bead Pages](../README.md) / sase-2a3

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.land/README.md) · **Size:** medium
**Created:** 2026-12-31 11:24:16 EST

## Description

A verify monitor's total timeout starts when its command starts. `sase tool run check`
first waits for a check slot (`src/sase/tool/admission.py`), and that wait uses up the
same budget. On a busy host the check is then stopped although it was running normally.

Evidence: monitor `sase-26h.1.7--mon` had the usual 1h budget. Its `just check` waited
41m 13s for a slot, which left 19 minutes for a run that typically takes 35, and it ended
as "did not finish after 1h 0m 5s of a 1h 0m 0s budget". The phase then ran the suite by
hand in four shards. sase-29p reports the same shape: 19m 21s of a 1h budget spent
waiting for a slot. Phase sase-26h.1.5 (note 6) saw a wait of 39 minutes.

Suggested direction: let the ToolRun admission tell the monitor supervisor when the
command was admitted, and start the total budget there, with a separate upper limit for
the wait itself. The timeout message should name both times.

Proposed by phase sase-26h.1.7 (note 7).

---

\## Feature proposal

The total time budget of a verify monitor should start when the tool run is admitted, with a separate limit for the wait.

It concerns monitors and ToolRun admission, which epic sase-26h.1 does not touch.

## Lineage

```mermaid
flowchart TD
    n0["sase-2a3: Don't count the wait for a check slot against a verify monitor's time budget [open]"]
```
