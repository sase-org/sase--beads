# Bead: sase-22j — sase-bob: test\_a\_stale\_refusal\_posts\_once fails on stale route

[Bead Pages](../README.md) / sase-22j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-22a--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22a.md) · **Size:** large
**Created:** 2026-12-21 17:20:58 EST

## Description

The Bob check failed this pytest node, and rerunning the node independently failed again. The test sets a retired routes list, runs intake twice, then expects a REFUSED observation; the ledger contains none. Observed with source SASE and Core installed in Bob at checkout HEAD 10f461a611d6bd085e4b43fbf8231b12854d917b. The recovery changes in this turn do not touch route intake.

---

\## CI failure

- **Node:** `tests/test_harvest.py::test_a_stale_refusal_posts_once`

The same node failed in the full Bob check and again in an isolated run on the unchanged working tree with the same missing REFUSED observation.,

## Lineage

```mermaid
flowchart TD
    n0["sase-22j: sase-bob: test_a_stale_refusal_posts_once fails on stale route [open]"]
```
