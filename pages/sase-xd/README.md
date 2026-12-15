# Bead: sase-xd — mac AXE keeps live lumberjacks stale and runner capacity at zero after long uptime

[Bead Pages](../README.md) / sase-xd

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-x7.2.1.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-x7.2.1.5.land.md) · **Size:** large
**Created:** 2026-09-06 08:15:50 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-wd][1] | Both concern incomplete recovery of long-lived lumberjacks after hours of uptime; sase-wd is stale child stdio, while sase-xd is live stale-heartbeat children plus zero runner capacity |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wd/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-x7.2.1.5.1 note #5. During the read-only mac G3 probe on 2026-09-06, sase axe status reported the orchestrator running with a coherent held lock and live PID 94796, but overall state DEGRADED / health UNHEALTHY, runners hooks 0/3 and agents 0/3, and two live lumberjacks (checks PID 94821 and comments PID 94823) in stale_heartbeat for 15m27s after roughly 12h uptime. Other lumberjacks were still ticking, so this is not a stopped orchestrator. Evidence: file:explicit:e3bb4b2a1e2da5cbc7fe3f99. Root cause is unknown; investigate macOS sleep/wake and long-lived supervisor heartbeat/runner-capacity recovery. Distinct from sase-wd, which is a child stdio bad-file-descriptor failure, but plausibly related through long-lived macOS lumberjack recovery.

---

\## Bug

- **Location:** `AXE orchestrator/lumberjack heartbeat and runner supervision on macOS; evidence file:explicit:e3bb4b2a1e2da5cbc7fe3f99`

On mac after a long-lived AXE run spanning normal laptop sleep/wake, run sase axe status. Observed 2026-09-06: coherent live orchestrator PID 94796, checks/comments child PIDs still live but stale_heartbeat for 15m27s, and hook/agent runner capacity both 0/3.

Checks and comment lumberjacks stop making progress while AXE remains nominally running; all hook and agent runner capacity is unavailable, so background automation silently degrades until operator recovery.

## References

- file:explicit:e3bb4b2a1e2da5cbc7fe3f99

## Lineage

```mermaid
flowchart TD
    n0["sase-xd: mac AXE keeps live lumberjacks stale and runner capacity at zero after long uptime [closed]"]
```
