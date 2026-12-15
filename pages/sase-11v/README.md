# Bead: sase-11v — Mobile and fleet gate actions block the gateway request on full gate execution

[Bead Pages](../README.md) / sase-11v

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.07` · **Size:** large
**Created:** 2026-09-16 14:16:02 EDT

## Description

Found by the sase-zr landing audit (sase-zr note #2, gap 8) and detailed in phase mobile-submission of the rejected completion plan (plan:202609/sase_zr_completion.md). Deliberately deferred out of the narrowed sase-zr close-out epic by owner decision on 2026-09-16.

The sase-zr contract required every surface to use the shared durable gate submission, with a prompt accepted result exposed through an additive, versioned wire field in the sase-core gateway contract (contracts/api_v1/mobile_api_v1.json, contract.rs). Older clients must keep the synchronous response_json contract.

---

\## Bug

- **Location:** `src/sase/integrations/_mobile_notification_actions.py::execute_mobile_gate_action; sase-core sase_gateway routes.rs::execute_fleet_attention`

Answer a commit-bearing plan-approval gate through the mobile gateway (or the fleet-attention route in sase-core sase_gateway routes.rs, execute_fleet_attention): execute_mobile_gate_action runs execute_gate_selection synchronously, so the HTTP request blocks until option commands, archive publication and successor launch all finish.


Mobile and fleet gate presses hang for the full execution (tens of seconds or more for commit-bearing approvals); a gateway timeout loses the result even though execution continues, and the decision-lifecycle failed outcome is not exposed through mobile projections.

## Notes

[2026-09-16T18:19:39Z · 07] RELATED: bead:sase-zr — unmet sase-zr requirement (landing-audit gap 8) deferred out of the narrowed close-out epic by owner decision 2026-09-16. Typed artifact link refused by the sase-10y write-lane wedge; recording as prose.

## Lineage

```mermaid
flowchart TD
    n0["sase-11v: Mobile and fleet gate actions block the gateway request on full gate execution [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.final][1] | Check fleet reliability bead status for research.46 consolidation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md

<!-- sase:referenced-by:end -->
