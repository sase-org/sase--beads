# Bead: sase-1ta — Add a Resume suppressed hand-off recovery action for latched hijacks

[Bead Pages](../README.md) / sase-1ta

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.land/README.md) · **Size:** large
**Created:** 2026-11-17 05:39:16 EST

## Description

\## Feature proposal

When a latched hijack applies at a hand-off boundary (staged pipe/plan/questions hand-off, gate follow-up, or monitor follow-up), the ledger records `suppressed_followup = {kind, ref}` and the continuation brief names the suppressed hand-off and its payload path as untrusted context. Recovery offers Continue/Escalate/Restart/Dismiss (and Re-run for monitors), but there is no action that simply resumes the suppressed hand-off as it was staged.

Proposal: add a "Resume suppressed hand-off" recovery action that adopts the recorded staged payload (or launches the recorded gate/monitor follow-up) in the held workspace exactly once, CAS-pinned on hijack id and revision like the other recovery actions, with the decision in sase-core's recovery-preview rows.


Epic sase-1t2 (plan:202611/agent_hijack_dependability.md) listed this recovery action as a deferred follow-up for its land phase; the epic delivered suppression and recording of the hand-off, not a dedicated resume path. Proposed by the plan's land phase sase-1t2.14 (not recorded there); filed by the sase-1t2 land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ta: Add a Resume suppressed hand-off recovery action for latched hijacks [ready]"]
```
