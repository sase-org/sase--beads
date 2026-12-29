# Bead: sase-279 — sase-bob: make a dispatch\_tick with nothing to do cheap

[Bead Pages](../README.md) / sase-279

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:13:02 EST

## Description

Proposed by phase bead sase-26s.1.7 (note 5). Numbers come from the 30-minute idle sample on the Mac, 2026-12-28 23:43 to 2026-12-29 00:13 EST, in docs/contribute/perf-runbook.md. SASE used 71.80% of a core there; the target of sase-26s.1 was 60%.

routine:bob_dispatch used 12.44% of a core. dispatch_tick started 0.87 times a minute, took about 7 s each time, and was a no-op every time.

---

\## Feature proposal

Decide cheaply whether Bob has any work before the full tick runs. One option is an fs trigger with a max_quiet backstop, as bob_dispatch_lane already has. Tags in the vault must still be picked up as fast as now.

The code is in sase-bob, and sase-26s.1 planned these numbers as input for a later round and was told not to turn off more jobs to reach its target.

## References

- [plan:202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-279: sase-bob: make a dispatch_tick with nothing to do cheap [ready]"]
```
