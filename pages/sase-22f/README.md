# Bead: sase-22f — Profile exact-delta prep for notification bursts above the 16-row scoped fast-path cap

[Bead Pages](../README.md) / sase-22f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.land/README.md) · **Size:** large
**Created:** 2026-12-21 16:25:30 EST

## Description

\## Feature proposal

Profile and cut exact-delta prep for notification-delta bursts larger than the scalar
fast-path cap (sase-21z plan "Follow-ups" item 4). sase-21z.2 restored the delta-scaled fast
path under a large dismissed snapshot, but `try_scoped_worker_boundary`
(`src/sase/ace/tui/actions/agents/_loading_delta_scaled.py`) still only takes the scoped
path for at most `_SCALAR_ONLY_MAX_INCOMING = 16` incoming rows. Larger bursts, like the
23-row notification-delta storm in the research report, fall back to the full
`prepare_loaded_agents_worker_boundary` pipeline. Profile that function during a 23-row
storm with an 80k-identity dismissed snapshot (extend
`tests/perf/bench_agents_delta_prep_dismissed.py`). Then either raise the cap safely or make
the full path scale with changed rows, keeping exact-delta prep p95 under 150 ms (R3).


Epic sase-21z scoped its delta-prep work to the dismissed-bundle bailout (C12) for 1-16 row
deltas. Its plan lists broader prep profiling as a separate follow-up.

## Lineage

```mermaid
flowchart TD
    n0["sase-22f: Profile exact-delta prep for notification bursts above the 16-row scoped fast-path cap [open]"]
```
