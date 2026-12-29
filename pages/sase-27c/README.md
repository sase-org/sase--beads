# Bead: sase-27c — Lower the TUI's own idle CPU on macOS

[Bead Pages](../README.md) / sase-27c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:16:02 EST

## Description

Proposed by phase bead sase-26s.1.7 (note 7). Numbers come from the 30-minute idle sample on the Mac, 2026-12-28 23:43 to 2026-12-29 00:13 EST, in docs/contribute/perf-runbook.md. SASE used 71.80% of a core there; the target of sase-26s.1 was 60%.

The TUI process itself, without its children, used 12.35% of a core with nothing happening (13.38% before). Nobody has profiled where that goes. The git processes that it starts are a separate problem: sase-277.

---

\## Feature proposal

Profile the idle TUI on the Mac, then remove the largest repeated work. A file watcher in place of polling is one candidate, but measure first.

It needs its own profiling. sase-26s.1 left it as input for a later round.

## References

- [plan:202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-27c: Lower the TUI's own idle CPU on macOS [open]"]
```
