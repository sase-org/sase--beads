# Bead: sase-1jh — %auto parity: manual ,x and sase agent restart should follow the live autonomy record

[Bead Pages](../README.md) / sase-1jh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1j6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.land.md) · **Size:** medium
**Created:** 2026-10-09 23:15:23 EDT

## Description

\## Feature proposal

Make manual ,x (prepare_kill_and_edit_prompt) and sase agent restart apply the live autonomy record to the relaunched prompt the way plan_agent_restart(follow_live_autonomy=True) does for auto-restart, via the shared rewrite_prompt_from_live_record helper in src/sase/agent/_restart_live_autonomy.py (proposed by sase-1j6.9).

Epic sase-1j6 required that sase agent restart keep today's behavior; changing manual restart semantics is a separate user-facing decision.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jh: %auto parity: manual ,x and sase agent restart should follow the live autonomy record [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1l5][1] | Open %auto follow-ups for status report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1l5/README.md

<!-- sase:referenced-by:end -->
