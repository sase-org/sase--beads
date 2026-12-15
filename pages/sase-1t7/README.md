# Bead: sase-1t7 — Route remote-row hijacks to the owner host instead of copying the command

[Bead Pages](../README.md) / sase-1t7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.land/README.md) · **Size:** large
**Created:** 2026-11-17 05:38:56 EST

## Description

\## Feature proposal

Today `,k` on a remote fleet row redirects with `copy_remote_command`: the TUI copies `sase agent hijack NAME` and tracks a local referral (sase-1t2.12) so the mirror row shows "hijack requested on <alias>" until fleet facts report an outcome. The user still has to open a shell on the owner host and run the command.

Proposal: route the hijack request to the owner host (over the existing fleet/dispatch transport) and execute it there through the same v2 decision and stop/latch orchestrator, returning the hijack id, mode (immediate/latched/redirect/refused), and outcome to the requesting TUI. Recovery (Continue/Escalate/Dismiss) would follow the same route.


Epic sase-1t2 (Agent Hijack dependability, plan:202611/agent_hijack_dependability.md) explicitly deferred routed remote execution in its land phase; it needs an authenticated cross-host request path and owner-side admission design that the local custody epic did not cover. Proposed by the sase-1t2 plan's land phase (sase-1t2.14), which did not record it; filed by the sase-1t2 land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-1t7: Route remote-row hijacks to the owner host instead of copying the command [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.8p.cld][1] | fact check remote agent limitations for blog | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.8p.cld/README.md

<!-- sase:referenced-by:end -->
