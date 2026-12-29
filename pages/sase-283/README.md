# Bead: sase-283 — The artifact index drops continuation\_checkpoint\_ref, so monitor panels never show Checkpoint

[Bead Pages](../README.md) / sase-283

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27e--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27e.md) · **Size:** small
**Created:** 2026-12-29 17:52:24 EST

## Description

Root cause: the core agent scan (`crates/sase_core/src/agent_scan/wire.rs` and `scanner.rs` in sase-core) projects `continuation_manifest_ref` and its siblings but has no `continuation_checkpoint_ref`. Python's `AgentMetaWire` and `DoneMarkerWire` both declare the field and `apply_monitor_meta` / `apply_monitor_done` map it, so it is always None for a row read through the index.

Fix: add the field to the core meta and done wires and the scanner, bump the index schema if stored JSON needs it, move `sase-core-revision.txt`, then delete `_NOT_INDEXED` from `tests/ace/tui/models/test_session_turn_detail.py`, which records this gap.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_scan/{wire,scanner}.rs`

Write a monitor agent_meta.json with continuation_checkpoint_ref, rebuild the index, load it with load_all_agents or load_agent_artifact_records_bounded: the field is None while continuation_manifest_ref is set.

The Checkpoint row under a monitor's Details stays absent in sase's TUI even when a checkpoint was recorded.

## Lineage

```mermaid
flowchart TD
    n0["sase-283: The artifact index drops continuation_checkpoint_ref, so monitor panels never show Checkpoint [open]"]
```
