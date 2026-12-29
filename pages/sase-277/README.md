# Bead: sase-277 — Idle TUI keeps starting git because the MEMORY lane rechecks every note on a timer

[Bead Pages](../README.md) / sase-277

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 09:11:19 EST

## Description

Proposed by phase bead sase-26s.1.7 (note 4). The sase-26s.1 land agent read the code and agrees with the cause.

When an agent row is selected, the MEMORY lane asks for the history of each memory note that agent read. TimelineQueries.timeline() treats an answer older than two seconds (_TIMELINE_STALE_S) as stale and starts a thread that asks git again. The idle TUI refreshes the lane often enough that this never stops. One query takes about 9 git processes (tracked by sase-1ee).

Measured on the Mac on 2026-12-28 and 29, idle, with row sase-26y selected: about 10 to 25 git starts a second. The TUI's child processes used 9.05% of a core over 30 minutes, against 4.43% in the earlier baseline, whose selected row was not recorded.

Fix direction: recheck only when HEAD or the note file has changed, which a stat can tell without starting git. sase-1ee would make each query cheaper, but the timer would still run.

Check with the macOS recipe in docs/contribute/perf-runbook.md.

---

\## Bug

- **Location:** `src/sase/ace/tui/_memory_history_timelines.py (TimelineQueries.timeline, _spawn_timeline_revalidation, _TIMELINE_STALE_S)`

Open the TUI, select an agent that read several memory notes, and leave it alone. Watch the children of the TUI process: git starts continuously.

Up to 9% of a core on an idle MacBook, and it depends on which row happens to be selected.

## References

- [plan:202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-277: Idle TUI keeps starting git because the MEMORY lane rechecks every note on a timer [open]"]
```
