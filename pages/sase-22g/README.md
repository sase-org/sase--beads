# Bead: sase-22g — Route .sase RUNNING-claim changes to the Agents exact-delta queue

[Bead Pages](../README.md) / sase-22g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.land/README.md) · **Size:** medium
**Created:** 2026-12-21 16:25:40 EST

## Description

\## Feature proposal

Route `.sase` RUNNING-claim changes to the Agents surface (the `claim_routing = include`
branch that the sase-21z reviewer deferred; plan "Follow-ups" item 6). When an
already-watched `.sase` spec write changes RUNNING claims, enqueue the roster-known artifact
dirs for those claims into the existing exact-delta queue
(`_enqueue_agent_artifact_delta_dirs`, the same entry point the sase-21z self-heal sources
use in `src/sase/ace/tui/actions/event_refresh/_auto_refresh_self_heal.py`). Resolve the
claims off-thread, never rescan specs per tick, never use a Tier-1 load, and add a test that
a claim change becomes an exact delta.


The sase-21z reviewer chose `claim_routing = defer`: the research marked it optional (Phase
1.5) and secondary to the index change feed, so the epic recorded it as a follow-up.

## Lineage

```mermaid
flowchart TD
    n0["sase-22g: Route .sase RUNNING-claim changes to the Agents exact-delta queue [open]"]
```
