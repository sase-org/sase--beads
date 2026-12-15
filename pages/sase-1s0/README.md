# Bead: sase-1s0 — test\_time\_band\_png\_snapshot\[past-True-size1\] needs recapture in the full visual lane

[Bead Pages](../README.md) / sase-1s0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.2.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.land/README.md) · **Size:** large
**Created:** 2026-11-07 18:28:16 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1l5][1] | Both are time-band visual flakes, but past-True-size1 and cause-False-size1 have no proven shared root |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l5/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/pager/visual/test_time_band_png_snapshots.py::test_time_band_png_snapshot[past-True-size1]`
- **Repro:** `sase tool run test-visual`

Proposed by sase-1rq.2.1.5.1.4 note 3. ToolRun 23c36bb7de62054ea9523a65d7444ea2 on 5922991bcf plus the recovered golden patch lists this exact node unstable after 2 attempts; unchanged serial recapture passed in 0.36s. Lander independently read the retained log. No pager source or golden changed in the epic. Proposer suggested corroborating sase-1l5, but that task explicitly owns cause-False-size1 and forbids assuming a common root; shared cause is unproved. Diagnose this past/light/narrow capture, fix its readiness or input seam, and prove exact pixels without tolerance or rebaselining a transient frame. One observed failure then pass; serial repeat rate unknown.

## References

- file:explicit:75c033fca2a65c5156167bcb

## Lineage

```mermaid
flowchart TD
    n0["sase-1s0: test_time_band_png_snapshot[past-True-size1] needs recapture in the full visual lane [ready]"]
```
