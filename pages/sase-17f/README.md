# Bead: sase-17f — Cheaper monitor hops: starter reply and tool-call digest in the successor prompt, slot-reservation lease, no wait on post-kill bookkeeping

[Bead Pages](../README.md) / sase-17f

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-177.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md) · **Size:** large
**Created:** 2026-09-23 19:21:21 EDT

## Description

Proposed by phase sase-177.4 (epic sase-177; plan "Follow-ups" item 2). With Muse now
limited to 10-minute synchronous commands, more work goes through monitor hops, so each
hop should be cheaper:

- The monitor successor's prompt gets the starter agent's last reply plus a tool-call
  digest, so the successor does not re-derive context.
- A bounded, visible slot-reservation lease covers the hop so another agent cannot take
  the family's slot between starter exit and successor start.
- Successor dispatch stops waiting on the starter runner's post-kill bookkeeping
  (median ~77 s measured on athena Sep 20-23).

---

\## Feature proposal

Proposed by phase sase-177.4 (epic sase-177; plan "Follow-ups" item 2). With Muse now
limited to 10-minute synchronous commands, more work goes through monitor hops, so each
hop should be cheaper:

- The monitor successor's prompt gets the starter agent's last reply plus a tool-call
  digest, so the successor does not re-derive context.
- A bounded, visible slot-reservation lease covers the hop so another agent cannot take
  the family's slot between starter exit and successor start.
- Successor dispatch stops waiting on the starter runner's post-kill bookkeeping
  (median ~77 s measured on athena Sep 20-23).


Epic sase-177 shipped the prompt-level and adapter-level fix; the plan explicitly lists this as a post-landing follow-up, not a phase.

## Lineage

```mermaid
flowchart TD
    n0["sase-17f: Cheaper monitor hops: starter reply and tool-call digest in the successor prompt, slot-reservation lease, no wait on post-kill bookkeeping [ready]"]
```
