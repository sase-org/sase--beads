# Bead: sase-1rj — Answer unresolved hijack recoveries from Telegram and mobile

[Bead Pages](../README.md) / sase-1rj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1qz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md) · **Size:** large
**Created:** 2026-11-07 05:10:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1qz][1] | Agent Hijack epic whose land triage filed this follow-up; its plan plan:202611/agent_hijack.md defines the hijack and recovery contract |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qz/README.md

<!-- sase:links:end -->

## Description

Proposed by land phase sase-1qz.11 (note #1) of epic sase-1qz (Agent Hijack, plan:202611/agent_hijack.md), which listed remote answering as a deferred follow-up.

Today a HIJACKED agent can only be recovered from the ACE recovery panel (Enter on the row) or `sase agent recover NAME`. A user away from the terminal cannot see that an agent is held or choose what happens to its work.

Shape: surface unresolved hijacks (state held/expired) to an authorized Telegram or mobile user with the same preview facts the panel shows (`hijack_recovery_preview`: model, run duration, diff totals, escalation target), and let them pick Escalate, Continue, Restart, or Dismiss. Submit through `sase ops agent persist-recover` with the previewed `expected_hijack_id` and `expected_revision` so a stale choice fails closed exactly like the TUI path.

---

\## Feature proposal

Let an authorized Telegram or mobile user see a HIJACKED agent's recovery preview and choose Escalate, Continue, Restart, or Dismiss, submitted CAS-pinned through sase ops agent persist-recover.

Epic sase-1qz delivered only the TUI panel and CLI; remote answering needs sase-telegram plugin work and an authorization design, which the plan explicitly deferred.

## +1 Evidence

> **+1** by `sase-1t2.land` · 2026-11-17 05:39:41 EST
> **Observed since:** 2026-11-17 05:23:09 EST
>
> Independent demand from epic sase-1t2 (Agent Hijack dependability, plan:202611/agent_hijack_dependability.md): its land phase sase-1t2.14 was to record 'Telegram/mobile ingress' as a deferred follow-up and did not. Same remediation surface: a Telegram/mobile hijack path. Widen scope to also let an authorized remote user REQUEST a hijack through the v2 decision (immediate/latched/redirect/refused with code and next_action, plus cancel of a pending latch), not only answer held recoveries.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rj: Answer unresolved hijack recoveries from Telegram and mobile [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qz.land][1] | Check related links on follow-up task | 2 |
| read-by | [agent:sase-1t2.land][2] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.land/README.md

<!-- sase:referenced-by:end -->
