# Bead: sase-27d — Run the scheduler's routines in fewer processes to save memory

[Bead Pages](../README.md) / sase-27d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:16:20 EST

## Description

Proposed by phase bead sase-26s.1.7 (note 8). Numbers come from the 30-minute idle sample on the Mac, 2026-12-28 23:43 to 2026-12-29 00:13 EST, in docs/contribute/perf-runbook.md.

Each of the 14 routines is its own Python process of about 62 MiB. Together they hold 874.8 MiB of SASE's 2005.1 MiB. At 09:10 on 2026-12-29 the Mac had 4.1 GiB in swap.

---

\## Feature proposal

Host several routines in one process, or start them from a shared warm parent, and measure the memory saved. The plan has to say what happens to the others when one routine hangs, crashes or restarts, because today they cannot affect each other.

It changes how routines are isolated from each other, so it needs its own plan. sase-26s.1 only had to report memory before and after.

## References

- [plan:202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-27d: Run the scheduler's routines in fewer processes to save memory [open]"]
```
