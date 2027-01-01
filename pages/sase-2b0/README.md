# Bead: sase-2b0 — A standing run whose agent crashes inside SASE before its first reply counts as a miss

[Bead Pages](../README.md) / sase-2b0

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ax.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.cld/README.md) · **Size:** small
**Created:** 2027-01-01 14:16:09 EST

## Description

`_endings` in `src/sase/axe/standing_agents.py` treats every agent with outcome `failed` and a `run_started_at` as one that "had its chance". A runner that crashes inside SASE before the provider's first reply matches that too. So the crash counts as a miss, two of them set the item aside for seven days, and three in a row pause the task, although no agent ever tried.

Root cause: the rule asks whether the runner started, not whether the agent replied. In all three cases below the agent's directory has an `error_report.md` and no `live_reply.md`.

Possible fix: count an agent that failed before its first reply as interrupted. The repeated-interruption rule in sase-core still stops endless retries.

The crashes themselves are `sase-26p`.

---

\## Bug

- **Location:** `src/sase/axe/standing_agents.py:_endings`

Read the runs bob-cli-1bb, bob-cli-1bk and sase-29x. Each says missed. The error_report.md of each run's first agent shows an ImportError raised by SASE 18 to 35 seconds after the runner got its slot, and no agent reply exists.

Three of the first four misses were SASE crashes. Two of them set bob-cli's docs aside until about 2027-01-08.

## Lineage

```mermaid
flowchart TD
    n0["sase-2b0: A standing run whose agent crashes inside SASE before its first reply counts as a miss [open]"]
```
