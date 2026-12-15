# Bead: sase-1uo — test\_volume\_smoke\_12500\_projected\_rows\_rebuild\_inside\_budget misses its budget under a loaded full lane

[Bead Pages](../README.md) / sase-1uo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md) · **Size:** large
**Created:** 2026-11-21 07:34:03 EST

## Description

\## Flake report

- **Test:** `tests/sdd/test_artifact_link_store_projected.py::test_volume_smoke_12500_projected_rows_rebuild_inside_budget`
- **Repro:** `sase tool run check (escalated full lane, concurrent sase-core check, load1 ~25)`

Proposed by phase sase-1tz.4.1.3 note #5; filed by the sase-1tz.4.1 land agent.

Failed once in `sase tool run check` a982bc6eb2ad2cf702a0e411644fdf2d on 2026-11-20. That
run escalated to the full suite while a sase-core check ran in parallel (load1 ~25). The
same tree passed the test alone in 0.25s. Triage labeled it NEW, and no flake bead
tracked it. Fail rate: 1 observed failure under heavy parallel load, 0 failures serially.
This is a wall-clock budget assertion, so host load is the likely trigger. Unrelated to
epic sase-1tz.4.1.

## Lineage

```mermaid
flowchart TD
    n0["sase-1uo: test_volume_smoke_12500_projected_rows_rebuild_inside_budget misses its budget under a loaded full lane [ready]"]
```
