# Bead: sase-21o — Index bead touches and memory and artifact reads in sase-core for cold ACE lookups

[Bead Pages](../README.md) / sase-21o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21n.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21n.land/README.md) · **Size:** large
**Created:** 2026-12-19 19:53:30 EST

## Description

The December ACE study measured 1,809–3,626 ms for Batch 2 cold versus about 27 ms warm. Its per-store observations were 1.6 s for agent_bead_touches.json (14 MB), 557 ms for memory_reads.jsonl (25 MB), and 526 ms for artifact_reads.jsonl (18 MB). At sase-core c971c17c the member queries already run in Rust. audit_query.rs::query_audit_rows streams each JSONL file and bead/touch_member_query.rs::query_bead_touches_for_members deserializes the JSON document. Benchmark fresh per-agent queries after a store change. Preserve member attribution, sorting, deduplication, invalidation and recovery on replacement or truncation. Coordinate the separate index.jsonl work with sase-ls.

---

\## Feature proposal

Add indexed member lookup in sase-core behind the existing targeted audit APIs. Verify parity and cold latency on production-sized fixtures, aiming for under 100 ms across Batch 2. Keep Python adapters thin and update bindings and the revision pin if required.

The parent Main deck work isolates review data from these pre-existing scans using separate workers. This follow-up changes storage and query costs shared by frontends, outside the approved presentation scope.

## References

- [research:202612/main\_deck\_fast\_plans\_and\_decisions/main\_deck\_fast\_plans\_and\_decisions\_\_final.md](https://github.com/sase-org/sase--research/blob/HEAD/202612/main_deck_fast_plans_and_decisions/main_deck_fast_plans_and_decisions__final.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-21o: Index bead touches and memory and artifact reads in sase-core for cold ACE lookups [open]"]
```
