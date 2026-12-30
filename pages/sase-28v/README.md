# Bead: sase-28v — Measure whether agents read other projects' memory through the audited command, two weeks after release

[Bead Pages](../README.md) / sase-28v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.land/README.md) · **Size:** medium
**Created:** 2026-12-30 05:47:37 EST

## Description

Required by the Landing section of plan:202612/cross_project_memory_reads.md (epic sase-27k.1). Do it two weeks after a sase release that contains f943d8a048 is installed and the updated `sase_memory_read` and `sase_repo` skills are deployed.

Count direct opens only, not inherited ones.

| Measure | Before | Target |
| --- | ---: | ---: |
| Runs that commit in another project with an audited read of it | 80% | 95% |
| Runs that open its AGENTS.md by hand | 31% | under 10% |

The method behind the "before" numbers is in research:202612/cross_project_memory_reads/cross_project_memory_reads__final.md. Reads are now filed in the reader's log with `target_project`, `target_kind` and `target_root`. Prompted opens carry `memory_prompted` in the run's open markers.

If the first target is missed, the planned next step is a one-line reminder before the final turn.

---

\## Feature proposal

Recount cross-project memory reads two weeks after the release and compare them with the plan's two targets.

It needs two weeks of real use after the epic has closed.

## Lineage

```mermaid
flowchart TD
    n0["sase-28v: Measure whether agents read other projects' memory through the audited command, two weeks after release [open]"]
```
