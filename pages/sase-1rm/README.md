# Bead: sase-1rm — Warn before a hijacked agent's held workspace claim expires

[Bead Pages](../README.md) / sase-1rm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1qz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md) · **Size:** medium
**Created:** 2026-11-07 05:11:04 EST

## Description

Proposed by land phase sase-1qz.11 (note #4) of epic sase-1qz (Agent Hijack, plan:202611/agent_hijack.md), which deferred an expiry-warning notification.

A hijack hold expires `workspace.held_claim_ttl_days` (default 14) after `hijacked_at`. The stale-running cleanup sweep (src/sase/ace/scheduler/stale_running_sweep.py with src/sase/agent/hijack/custody.py) then snapshots, releases the claim, moves the ledger record to `expired`, and sets done.json `recovery.state: expired`. Keep-work recovery (Escalate/Continue/Instruct) is no longer offered after that. Nothing warns the user beforehand.

Shape: when an active `held` record is within a configurable window of expiry (for example 2 days), upsert one deduplicated notification naming the agent, workspace, and `sase agent recover NAME`. Retire it when the hijack resolves or expires.

---

\## Feature proposal

Upsert one deduplicated notification when an active held hijack is within a configurable window of held_claim_ttl_days measured from hijacked_at, naming the agent, workspace, and sase agent recover NAME, retired on resolution or expiry.

The hijack epic implemented TTL expiry with a snapshot gate but explicitly deferred any pre-expiry notification.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rm: Warn before a hijacked agent's held workspace claim expires [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qz.land][1] | Check related links on follow-up task | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md

<!-- sase:referenced-by:end -->
