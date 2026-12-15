# Bead: sase-pu — test\_agents\_phase\_family\_bead\_and\_plan\_context\_png\_snapshot captures mid-stream SASE CONTEXT resolving lanes

[Bead Pages](../README.md) / sase-pu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.05z.f0.f0--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.05z.f0.f0.md) · **Size:** small
**Created:** 2026-08-18 11:24:17 EDT · **Closed:** 2026-08-24 13:30:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired ACE TUI flake umbrella; do not +1. This is a node-specific visual-idle capture of streamed SASE CONTEXT lanes, not the old process-global leak class. |
| related | [bead:sase-ol][2] | same class (PNG snapshot accepted before async pane content settles under contention) but a different node and wait (AXE status block vs ARTIFACTS/MEMORY resolving…). |
| related | [bead:sase-r5][3] | two more node-specific PNG beads with diagnosed non-staleness root causes (host launch-default model badge leaking into the frame; mid-stream SASE CONTEXT lanes captured). Neither node is in this bead's 36 today, but the same 'is it stal... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ol/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r5/README.md

<!-- sase:links:end -->

## Description

`just test-visual` failed this existing golden under the full suite (`agents_phase_bead_and_plan_context_120x40.png`, 8539/1520532 pixels, 8511 material). The actual zoom-metadata frame is a mid-stream SASE CONTEXT paint: PLAN and BEAD are complete, then `ARTIFACTS · resolving…` and `MEMORY · resolving…` appear and push `AGENT PROMPT` off the snapshot. Isolated `just test-visual --` of the same node on the same tree passed in 12.58s. Do not rebaseline the golden.

The test waits for `"Phase plan"` then `wait_for_visual_idle`, which can accept a stable pending-lane frame before artifacts/memory finish. Fix the wait (require those lanes to leave `resolving…`, or wait on a complete detail-header summary) rather than accepting the transient.

Not caused by the in-flight monitor-phase rendering tale: that tree does not change context-lane enrichment, the fixture has no monitor member, and isolation matches the committed golden.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py::test_agents_phase_family_bead_and_plan_context_png_snapshot`
- **Repro:** `just test-visual`

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py::test_agents_phase_family_bead_and_plan_context_png_snapshot`
- **Repro:** `just test-visual`

Failed once under the full visual suite (monitor `just test-visual && just test`, 1 failed / 712 passed / 1 skipped in 380.54s). Isolated rerun on the same tree passed immediately:

\```text
just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py::test_agents_phase_family_bead_and_plan_context_png_snapshot
\# 1 passed in 12.58s
\```

Observed fail rate: 1/2 (full suite red, isolation green). Does not reproduce serially.

The captured actual is a mid-stream SASE CONTEXT frame: PLAN and BEAD are fully rendered, then `ARTIFACTS · resolving…` and `MEMORY · resolving…` replace the golden's `AGENT PROMPT` heading. Pixel signature: 8539/1520532 changed (0.561580%), 8511 material at threshold 8. Same size 1482x1026.

The test waits only for `"Phase plan"` (the cheap plan-bead lane) then `wait_for_visual_idle`. Streaming lanes (sase-l6.4) publish cheapest-first; `wait_for_visual_idle` can accept five stable frames of that pending state if the remaining enrichment worker is not visible as pending app work (or has a gap between `call_from_thread` publishes). Sibling `test_agents_partially_streamed_context_lanes_png_snapshot` intentionally freezes that transient; this node should wait until those lanes leave `resolving…`, the way `test_ace_png_snapshots_agents_slow_tools.py` waits on `get_cached_detail_header_summary`.

Not golden drift and not monitor-phase rendering: the fixture is a plan+code family with no monitor, the monitor-phase tree does not touch context-lane enrichment, and isolation on that same tree matches the committed golden.

## Notes

[2026-08-18T15:24:47Z · 05z.f0.f0--1] RELATED: sase-ct — retired ACE TUI flake umbrella; do not +1. This is a node-specific visual-idle capture of streamed SASE CONTEXT lanes, not the old process-global leak class.

[2026-08-18T15:25:04Z · 05z.f0.f0--1] RELATED: sase-ol — same class (PNG snapshot accepted before async pane content settles under contention) but a different node and wait (AXE status block vs ARTIFACTS/MEMORY resolving…).

[2026-08-25T22:04:01Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:04:03Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ol

## References

- file:explicit:91bc2c069a6715276f86054f
- file:explicit:09a9982698d47eb02a694204
- file:explicit:3185fe36039c20676c06b8f9
- file:explicit:8c116b24256f000e06d732bc

## Lineage

```mermaid
flowchart TD
    n0["sase-pu: test_agents_phase_family_bead_and_plan_context_png_snapshot captures mid-stream SASE CONTEXT resolving lanes [closed]"]
```
