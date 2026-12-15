# Bead: sase-1jb — Retire agent\_auto\_restart

[Bead Pages](../README.md) / sase-1jb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agent_auto_restart`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1j6.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.5.md) · **Size:** small
**Created:** 2026-10-09 18:47:31 EDT · **Closed:** 2026-10-09 21:00:24 EDT

## Flag

- **Key:** `agent_auto_restart`
- **Remove by date:** `2027-01-07`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Automatic one-time relaunch of agents broken by a live sase update

---

\## Feature flag `agent_auto_restart` · beta

- **On:** sase agent auto-restart run may claim the ledger and relaunch pre-provider update-skew failures once per lineage
- **Off:** no automatic path acts; pending failures are re-surfaced loudly and the ledger is never written

**Remove when:** the land phase deletes the Off branches and makes the On branches unconditional

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T01:00:24Z · sase-1j6.9] land phase sase-1j6.9 removed the registry entry and made every On branch unconditional; config agent_auto_restart.enabled remains the kill switch

## Lineage

```mermaid
flowchart TD
    n0["sase-1jb: Retire agent_auto_restart [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-7k.test_run_agent_runner_refresh.0][1] | Confirming closed status of flag bead named by failing check_feature_flags rule 7 during conflict-repair verification | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-7k.test_run_agent_runner_refresh.0/README.md

<!-- sase:referenced-by:end -->
