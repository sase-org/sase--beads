# Bead: sase-24u — bob-plugins: name the agent a cancel stops in the roll banner, successor picker and Alt+\[

[Bead Pages](../README.md) / sase-24u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.land/README.md) · **Size:** medium
**Created:** 2026-12-25 07:43:29 EST

## Description

Proposed by sase-249.1.6 (note 2) and checked by the sase-249.1 land agent at
bob-plugins a350707f.

Canceling a Bob task stops the agent that works on it. The Cancel step, the project
Cancel step and the merge and cancel-label strips name that agent first ("Also stops
🤖 sase-249 · running 12m"). Three other ways to cancel a task do not:

- the Task Card banner that recommends a cancel after the last decay level (Alt+P,
  Ctrl+Enter), `310-task-card-previews.js` and `390-picker-roll-write.js`
- the Cancelled verdict in the successor picker
- Alt+[ in Task Status Cycler, which has no preview at all

The `◌ stopping` chip appears after all three, so the stop is visible, but only once it
is under way.

`api.agentStops` v1 in Bob Ledger Tools already returns the agents, and
`formatAgentStops` in `241b-agent-stops-nav.js` words them. The first two routes only
have to render that text. The third needs a decision: a notice after the key, or
nothing, because the status keys pass through `[-]` on the way to other states.

---

\## Feature proposal

Show the agent that a cancel stops before the cancel, in the Task Card roll/decay banner and the successor picker's Cancelled verdict, and decide what Alt+[ should do.

Epic sase-249.1 planned the Cancel step, the merge preview and the project preview only. These routes work, and the stopping chip shows the stop afterwards.

## Lineage

```mermaid
flowchart TD
    n0["sase-24u: bob-plugins: name the agent a cancel stops in the roll banner, successor picker and Alt+[ [open]"]
```
