# Bead: sase-1i7 — Extend the orphaned-scope reaper to sase-monitor and sase-proc scopes

[Bead Pages](../README.md) / sase-1i7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1i4.land` · **Size:** large
**Created:** 2026-10-08 10:17:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1i4][1] | Out of scope for the agent-scope reaper; owner signatures differ |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1i4/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Extend the orphaned-scope backstop beyond sase-agent-* scopes so a dead sase-monitor or sase-proc owner cannot leave its scope running. Each scope family needs its own owner-process signature, the same way the agent reaper recognizes run_agent_runner.py and systemd-run, and must keep spared shared daemons alive.


Epic sase-1i4 (plan:202610/agent_scope_leak_reaping.md) explicitly left this out of scope. The agent reaper's live-owner check is run_agent_runner.py, which does not identify monitor or proc owners. Proposed by that plan's out-of-scope list, not by a defect in the agent reaper.

## Lineage

```mermaid
flowchart TD
    n0["sase-1i7: Extend the orphaned-scope reaper to sase-monitor and sase-proc scopes [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1i4.land][1] | Confirm the feature follow-up fields before marking it ready | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i4.land/README.md

<!-- sase:referenced-by:end -->
