# Bead: sase-1yb — Let a bare %wait after a fan-out wait for every agent, not just the last

[Bead Pages](../README.md) / sase-1yb

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** large
**Created:** 2026-12-14 09:59:19 EST

## Description

Listed in the sase-1xx plan as the most likely next request. Today the docs tell users to name the agents (`%wait:audit.bob_cli,audit.sase`).

---

\## Feature proposal

A bare `%wait` in the segment after a fan-out (`+a +b`, `%{a | b}`, several models) waits for every agent that segment started.

It changes existing behavior and the typed planner's single-predecessor contract in sase-core, so it needs its own design. The sase-1xx plan excluded it for that reason.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yb: Let a bare %wait after a fan-out wait for every agent, not just the last [ready]"]
```
