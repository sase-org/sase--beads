# Bead: sase-27b — Lower the idle cost of bead\_task\_triage and sidecar\_auto\_sync

[Bead Pages](../README.md) / sase-27b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:15:45 EST

## Description

Proposed by phase bead sase-26s.1.7 (note 6). Numbers come from the 30-minute idle sample on the Mac, 2026-12-28 23:43 to 2026-12-29 00:13 EST, in docs/contribute/perf-runbook.md. SASE used 71.80% of a core there; the target of sase-26s.1 was 60%.

- routine:checks used 6.12%. Its slowest job is bead_task_triage: 17.3 s a run on average over 9 runs, and up to 111.5 s.
- routine:sidecar_sync used 5.76%, against 5.34% before. 74% of its runs did nothing.

---

\## Feature proposal

Find out where the two jobs spend their time when nothing has changed, and skip that work. Both have to notice new gates and new commits as fast as they do now.

sase-26s.1 left both jobs as input for a later round and was told not to turn off more jobs to reach its target.

## References

- [plan:202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-27b: Lower the idle cost of bead_task_triage and sidecar_auto_sync [open]"]
```
