# Bead: sase-1z7 — Agent-name allocation reuses names of purged or archived runs (1mq and research.60 minted again after the dev--agents purge)

[Bead Pages](../README.md) / sase-1z7

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tailnet-34.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.tailnet-34.land/README.md) · **Size:** large
**Created:** 2026-12-15 22:56:27 EST

## Description

\## Bug

- **Location:** `agent name allocation (sase.agent.names) and its reserved-name sources after archive/purge`

Evidence from tailnet-34.1 (PROPOSED FOLLOW-UP note #2, 2026-12-15): the dev-1.2 purge rebuilt `bbugyi200/dev--agents` without some runs, archived their local sources, and rebuilt the agent index. Afterwards SASE minted names those purged runs had used:

- `1mq` again, for a new tailnet session. Its member `1mq--plan` (14:42 EST) planned tailnet-34, while the purged dev session was also named `1mq` (dev-1 is CREATED BY `1mq--1`).
- `research.60`, for a new sase research run (14:25 EST).

Both happened while the allocation counters were already past `1n4` and `research.9f`. To reproduce, archive or purge a run's local sources, rebuild the agent index, and watch the next allocations in that name space. Dismissed-agent identity rows for the purged runs still exist, so a reservation source is available.


Old `agent:1mq` and `agent:research.60` refs, bead `CREATED BY` links, and name-based chat or agent lookups can now resolve to the wrong run, in a different project. Any purge, retention prune, or archive that removes a run's sources reopens its name for reuse. Allocation should reserve names of archived, purged, or dismissed runs, or never allocate below the counter high-water mark.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z7: Agent-name allocation reuses names of purged or archived runs (1mq and research.60 minted again after the dev--agents purge) [open]"]
```
