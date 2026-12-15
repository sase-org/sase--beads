# Bead: sase-1qc — Renamed generic agent-session root PNG is unstable before matching recapture under parallel screenshot runs

[Bead Pages](../README.md) / sase-1qc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q2.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q2.land.md) · **Size:** large
**Created:** 2026-10-31 05:09:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1oa][1] | Same unstable-before-recapture symptom on a sibling Agents PNG node; may share a capture-readiness root cause |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oa/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_sessions.py::test_renamed_generic_agent_session_root_png_snapshot`
- **Repro:** `TZ=UTC just fix-tui-screenshots --check`

Proposed by sase-1q2.4 note 2 (tui-reds phase of epic sase-1q2). A full parallel screenshot run with 6 workers reported agents_renamed_generic_session_root_120x40 as unstable but passing on recapture. 20 of 20 serial -n 1 cycles of the same node were clean, the goldens were unchanged, and the harness status was clean with exit 0. Likely parallelism contention in capture readiness. Sibling per-node unstable-recapture tasks sase-1o7, sase-1o8, sase-1o9 and sase-1oa show the same symptom on other nodes and may share a root cause. Diagnose the missing semantic readiness under load. Do not raise timeouts or relax pixels.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qc: Renamed generic agent-session root PNG is unstable before matching recapture under parallel screenshot runs [ready]"]
```
