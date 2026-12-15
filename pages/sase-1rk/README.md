# Bead: sase-1rk — Show a read-only 'quiet for N min' stall hint on running agent rows

[Bead Pages](../README.md) / sase-1rk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1qz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md) · **Size:** large
**Created:** 2026-11-07 05:10:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1qz][1] | Agent Hijack epic whose land triage filed this follow-up; its plan plan:202611/agent_hijack.md defines the hijack and recovery contract |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qz/README.md

<!-- sase:links:end -->

## Description

Proposed by land phase sase-1qz.11 (note #2) of epic sase-1qz (Agent Hijack, plan:202611/agent_hijack.md), which deferred a stall hint.

Agent Hijack gives the user a way to stop a stalled agent and keep its work, but nothing tells them an agent has stalled. Shape: a read-only, dim "quiet for N min" hint on RUNNING rows whose last tool call or transcript write is older than a threshold, derived from data the TUI already loads off the event loop (tool-call ledger, last activity). It must never change lifecycle state, buckets, or trigger a hijack automatically.

---

\## Feature proposal

Render a dim, read-only 'quiet for N min' hint on RUNNING rows whose last tool or transcript activity is older than a threshold, without changing status, buckets, or triggering any action.

The hijack epic covered stopping and recovering, not detecting stalls; the plan explicitly excluded stall_detection_seconds and deferred the hint.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rk: Show a read-only 'quiet for N min' stall hint on running agent rows [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qz.land][1] | Check related links on follow-up task | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md

<!-- sase:referenced-by:end -->
