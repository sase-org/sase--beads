# Bead: sase-22d — Keep remote fleet rows on the Agents tab fresh without rr or a Tier-1 load

[Bead Pages](../README.md) / sase-22d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.land/README.md) · **Size:** large
**Created:** 2026-12-21 16:25:11 EST

## Description

\## Feature proposal

Keep remote fleet rows on the Agents tab fresh without `rr` (research finding D15; sase-21z
plan "Follow-ups" item 2, requirement R6). Remote rows do not come from the local agent
artifact index, so the sase-21z change cursor, watcher, and terminal poll cannot see them.
They need their own change feed and latency budget, possibly a fleet check throttled to about
30 s that runs apart from local applies. Never meet this with a Tier-1 broad load (about
4.2 s live), and keep quiet local ticks at zero loads.


Requirement R6 of epic sase-21z puts remote fleet rows out of scope and asks for a follow-up:
the epic only covers visible local rows backed by the local artifact index.

## Lineage

```mermaid
flowchart TD
    n0["sase-22d: Keep remote fleet rows on the Agents tab fresh without rr or a Tier-1 load [open]"]
```
