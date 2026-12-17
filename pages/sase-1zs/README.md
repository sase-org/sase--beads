# Bead: sase-1zs — sase agent show labels dependency waiters RUNNING even when agent list reports WAITING

[Bead Pages](../README.md) / sase-1zs

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1nh](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nh/README.md) · **Size:** small
**Created:** 2026-12-17 07:24:34 EST

## Description

handle_agents_show unconditionally renders RUNNING for every nonterminal lookup. Use the existing live listing status for the same artifact identity, including the current blocker when available. Preserve the special terminal and hijack rendering. Test agreement for dependency waiters, capacity queueing, and a released runner. Avoid a separate status classifier in the CLI.

---

\## Bug

- **Location:** `src/sase/agents/cli_show.py, handle_agents_show, lines 41–56 at a83f10217f`

Pick a dependency waiter in sase agent list -j. Compare sase agent show NAME and repeat the list for the same PID before the wait releases. On 17 Dec 2026 at 07:20 EST on Athena, sase-1yx.10 (1621397) and sase-1yx.8 (1657591) both showed RUNNING in show and WAITING in list, with capacity_reason=not_started and a live waiting.json. Their metadata recorded lifecycle_phase=waiting.

The detail view makes a parked replacement look like an active provider call, obscuring the dependency that must clear first.

## References

- file:explicit:8684cd8eb55e2fa1e25620e2

## Lineage

```mermaid
flowchart TD
    n0["sase-1zs: sase agent show labels dependency waiters RUNNING even when agent list reports WAITING [open]"]
```
