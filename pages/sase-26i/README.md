# Bead: sase-26i — sase agent list -j says a dependency waiter's capacity was not set by its author

[Bead Pages](../README.md) / sase-26i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26a](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26a/README.md) · **Size:** small
**Created:** 2026-12-28 03:09:48 EST

## Description

`sase agent list -j` reports `queue_capacity_explicit: false` (and `wait_runners_explicit: false`) for an agent that still waits on a dependency, even though its capacity was set with `%queue(capacity=5)`. The TUI reads the same files correctly and shows `c5`.

Found while planning sase-26a. The value and the flag come from different files. When `waiting.json` exists but has no capacity keys, the value falls back to `agent_meta.json`, while the flag is still read from `waiting.json`, where it defaults to false.

Fix direction: take the value and its flag from the same source, as `_meta_enrichment_wire.py` does for the TUI. Do the same for the older `wait_runners` pair a few lines below. No test in `tests/` covers this field for a dependency waiter.

---

\## Bug

- **Location:** `src/sase/integrations/_agent_list_entry_wait.py (queue_capacity_explicit)`

On athena, `sase-260.1.5` (WAITING on a dependency) has `queue_capacity: 5, queue_capacity_explicit: true` in `agent_meta.json` and no capacity keys in `waiting.json`. `sase agent list -j` prints `queue_capacity: 5, queue_capacity_explicit: false` for it. Its queued sibling `sase-260.1.2`, whose `waiting.json` carries both keys, prints `true`.


Scripts and integrations that read sase agent list -j treat a chosen capacity as a default one.

## Lineage

```mermaid
flowchart TD
    n0["sase-26i: sase agent list -j says a dependency waiter's capacity was not set by its author [open]"]
```
