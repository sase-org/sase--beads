# Bead: sase-28n — A plain sleep monitor can lose its follow-up when its proc is settled before the deadline after a reboot

[Bead Pages](../README.md) / sase-28n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 22:52:53 EST

## Description

\## Bug

- **Location:** `src/sase/monitor/reconcile.py (_should_wait_for_pure_sleep_deadline, sleep_deadline_utc) and Reason::PlainSleep in sase-core machine_restart/after.rs`

Start a monitor on a plain sleep with --next, restart the machine, and let something settle its proc after the boot but before the deadline of the sleep. The monitor becomes lost and no follow-up starts. The restart record says plain_sleep, unchanged, so nothing lists it under needs you. sase monitor resume still works by hand. Reported from reading and testing in sase-252.1.6; the land agent did not reproduce it again.

An agent that waits on a sleep can stop for good after a reboot, without a notice. All other waiting work comes back.

## Lineage

```mermaid
flowchart TD
    n0["sase-28n: A plain sleep monitor can lose its follow-up when its proc is settled before the deadline after a reboot [open]"]
```
