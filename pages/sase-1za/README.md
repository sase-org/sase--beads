# Bead: sase-1za — Scope epic re-arm owner lookup to candidate epics

[Bead Pages](../README.md) / sase-1za

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.1.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md) · **Size:** large
**Created:** 2026-12-16 07:36:29 EST

## Description

Proposed by phase sase-1yx.2.1.1.1.3 (PROPOSED FOLLOW-UP note #6) of epic sase-1yx.2.1.1.1; filed by the land agent.

`sase.bead.epic_rearm` fact collection calls `sase.bead.cli_work_cleanup_targets.load_agent_owner_view`, which read about 28.7K agent records and took about 24s of a 33s `epic_rearm` report pass at host load ~40. The landed job already loads that view only for open epics, persists after every project, and rotates a `next_project` cursor so a budget-cut pass resumes fairly. The first pass after a reboot on a busy host can still approach the 30s work budget and the 40s job timeout.

Give `sase.bead.epic_rearm` a name-scoped or artifact-index-backed owner lookup so a pass costs O(candidate epics), not O(all agent artifacts).

No existing feature bead tracks this. It is not a defect in the landed eligibility contract: cutoff, once-per-boot submission, notices, and report mode are in place.

---

\## Feature proposal

Give sase.bead.epic_rearm a name-scoped or artifact-index-backed owner lookup so a pass costs O(candidate epics), not O(all agent artifacts). Today collect calls load_agent_owner_view (~28.7K records, ~24s of a 33s report pass at host load ~40).


The rearm epic's exit is a once-per-boot relaunch with a 30s budget, a next_project cursor, and lazy owner-view loads. A faster lookup is an optimization beyond that contract, not a missing eligibility, notice, or guard behavior.

## Lineage

```mermaid
flowchart TD
    n0["sase-1za: Scope epic re-arm owner lookup to candidate epics [open]"]
```
