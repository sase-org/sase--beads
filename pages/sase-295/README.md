# Bead: sase-295 — Editing a queued agent from a number to a multiplier budget makes admission use the machine limit

[Bead Pages](../README.md) / sase-295

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 09:29:38 EST

## Description

Proposed by phase bead `sase-286.1.4` (note 2). The `sase-286.1` land agent reproduced it on master 8483548819. The epic did not cause it: `_record_queue_capacity` last changed in 4a64ff9a28, before the epic.

Edit a queued agent from a number (`%q:3`) to a multiplier (`0.6x`). `waiting.json` then has only `queue_capacity_multiplier`, but `_record_queue_capacity` falls back to the old number in `agent_meta.json`. `queue_capacity_explicit` comes from the marker alone, as false. The Rust core gets both forms, ignores the multiplier, and uses the machine limit.

Fix direction: when the marker carries any capacity form, take the capacity, the multiplier, and the explicit bit from the marker only. `_record_queue_capacity_multiplier` in the same file already prefers the marker that way. The neighboring bug sase-25u covers clearing a capacity, in another file.

---

\## Bug

- **Location:** `src/sase/core/runner_slots/_admission_capacity_records.py:_record_queue_capacity`

Call _record_queue_capacity and _record_queue_capacity_multiplier on a record whose waiting marker has only queue_capacity_multiplier=0.6 and whose agent_meta has queue_capacity=3. They return 3 and 0.6; the first should be None.

A queued agent shows as eligible under the machine limit instead of its own budget, and it can block the agent behind it as queue-order. Seen on apollo with bob-cli-1av and bob-cli-1aw.

## Lineage

```mermaid
flowchart TD
    n0["sase-295: Editing a queued agent from a number to a multiplier budget makes admission use the machine limit [open]"]
```
