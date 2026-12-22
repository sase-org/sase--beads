# Bead: sase-237 — sase-bob: dispatch tick slows about 15 s per in-flight request, delaying new #agent tags

[Bead Pages](../README.md) / sase-237

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1po](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1po/README.md) · **Size:** large
**Created:** 2026-12-22 11:53:13 EST

## Description

In sase-bob, the dispatch tick runs intake and harvest in one pass under one ledger lock (`src/bob_sase/tick.py:255`). Harvest does expensive work once per in-flight request, so a busy ledger delays the next intake. A tag needs two ticks to settle, so it pays this delay about twice.

Median spacing between ticks on athena since Dec 16, by `harvested` count: 0 = 61 s, 1 = 83 s, 5 = 137 s, 8 = 176 s, against a configured 60 s. Ticks also hit the 180 s job timeout twice on Dec 21 and once on Dec 22.

A 28 s py-spy sample of one live tick was entirely in harvest: 46% in `query_agent_artifact_index` through per-request `host_completion.lookup`, and about 25% in `refresh_bead_store`, including calls from `_duplicate_beads`.

Likely fix: share one agent-index snapshot and one bead-store refresh per project across a tick, and give harvest a time budget.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/harvest.py (_harvest_one, _duplicate_beads) and src/bob_sase/tick.py:255`

Group the gaps between dispatch_tick results in ~/.sase/axe/logs/lumberjack-bob_dispatch.log by their harvested= count; the median rises from 61 s at 0 to 176 s at 8.

Every new #agent tag needs two ticks, so tag-to-claim takes about 4 minutes while several Bob agents are running.

## References

- file:explicit:5088e2d9ac6a0fddc96e5902

## Lineage

```mermaid
flowchart TD
    n0["sase-237: sase-bob: dispatch tick slows about 15 s per in-flight request, delaying new #agent tags [open]"]
```
