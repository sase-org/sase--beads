# Bead: sase-1qi — sase agent restart cannot find crash-killed agents without done marker

[Bead Pages](../README.md) / sase-1qi

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.16p--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.16p.md) · **Size:** medium
**Created:** 2026-11-01 10:29:22 EST · **Closed:** 2026-11-12 19:17:03 EST

## Description

\## Bug
- **Location:** find_named_agent (agent lookup skips non-done records whose PID is dead)
sase agent restart <name> cannot find agents that died without a done marker, even though the TUI lists them as FAILED with Runner exited without recording an error. Cause per recovery triage: find_named_agent skips non-done records whose PID is dead.
Repro: kill a waiter agent process without done.json, observe TUI FAILED, run sase agent restart <name>, observe not-found. Affects 27 waiters on 2026-11-01 (16 land + 11 phase waiters).
Impact: host-restart recovery cannot use restart; requires manual sase bead work per epic.

---

\## Bug

- **Location:** `find_named_agent`

Kill waiter without done.json; TUI shows FAILED; sase agent restart misses it

27 waiters on 2026-11-01 required manual bead work per epic

## Notes

[2026-11-13T00:17:03Z · sase-1sd.land] Fixed by epic sase-1sd phase .6, commit c77ff7e8f7: find_named_agent(include_dead=True) returns non-done dead-PID records for restart planning (_restart_planning) and cleanup (kill_named_agent in _restart_execute). The default lookup and wait resolution keep the liveness skip. Covered by tests/test_agent_names_lookup.py and tests/test_agent_restart_plan.py. The lander verified the diff and confirmed that the auto-restart healer callers need no change (healer targets require done.json).

## Lineage

```mermaid
flowchart TD
    n0["sase-1qi: sase agent restart cannot find crash-killed agents without done marker [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Check dependencies, active epic coverage, and alternatives to the leading task candidates | 1 |
| read-by | [agent:research.3a.grk][2] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:research.4a.cdx][3] | Separate fresh lifecycle defects from tasks already owned by active epics and investigate host safety candidates | 1 |
| read-by | [agent:research.4a.final][4] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.grk][5] | Need hijack/publication/TUI epic status and remaining small-CI candidate details | 1 |
| read-by | [agent:research.4a.mus][6] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1sd.6][7] | Need the assigned restart bug evidence and every note before implementing phase sase-1sd.6 | 1 |
| read-by | [agent:sase-1sd.land][8] | Need task bead status for epic landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.6/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
