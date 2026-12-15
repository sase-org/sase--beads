# Bead: sase-e5 — Stabilize prompt-catalog event-loop heartbeat test under xdist load

[Bead Pages](../README.md) / sase-e5

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.rn.f1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.rn.f1.md) · **Size:** small
**Created:** 2026-08-02 09:20:00 EDT · **Closed:** 2026-08-05 14:59:54 EDT

## Description

During the required just check for runner occupancy history, tests/ace/tui/test_prompt_catalog.py::test_catalog_loading_worker_does_not_block_event_loop failed in the four-worker full suite after 25,378 other tests passed, then passed immediately in isolation and passed in the repeat full just check. The test gives the call_soon heartbeat only 50 ms while all xdist workers are CPU-saturated, so the failure is load-sensitive rather than a deterministic prompt-catalog regression. Reproduce under contention, determine whether the implementation or timing assertion owns the issue, and make the test deterministic without weakening its guarantee that catalog construction stays off the Textual event loop.

## Lineage

```mermaid
flowchart TD
    n0["sase-e5: Stabilize prompt-catalog event-loop heartbeat test under xdist load [closed]"]
```
