# Bead: sase-1s1 — test\_agent\_session\_gate\_turns\_narrow\_png\_snapshot returns before Reply focus is confirmed

[Bead Pages](../README.md) / sase-1s1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.2.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.land/README.md) · **Size:** large
**Created:** 2026-11-07 18:28:24 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1r2.6][1] | Narrow gate-footer capture came from this phase; follow-up is its pre-existing focus-readiness race |
| related | [bead:sase-1s9][2] | Sibling advisory visual-lane flake from the same sase-1s7 CI window |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1r2/sase-1r2.6.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1s9/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_gate.py::test_agent_session_gate_turns_narrow_png_snapshot`
- **Repro:** `TZ=UTC sase tool run test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_gate.py`

Proposed by sase-1rq.2.1.5.1.4 note 4. Full CI 42414511192 at dd5567e580, GitHub attempt 1, visual-test job 128532547762: first pass timed out after 15s waiting for footer "jump" at line 132; built-in unchanged recapture passed in 4.59s and job/run succeeded. Proposer inspected frame showing agent-row hints rather than Reply hints. Lander checked the failing job log and helper source: select_navigable_main_card proves selection/navigation readiness but does not confirm actual focused-card state. The added footer wait exposes pre-existing focus readiness rather than changing production focus. Diagnose which startup/focus publication overwrites or delays focus and fix the narrow capture/helper at the proven seam. Verify other callers if helper changes; no retries, longer timeout, broad footer masking or transient golden. One failure and recapture pass observed, repeat rate unknown. https://github.com/sase-org/sase/actions/runs/42414511192

## +1 Evidence

> **+1** by `sase-1s7.land` · 2026-11-11 03:13:14 EST
> **Observed since:** 2026-11-11 02:54:54 EST
>
> Landing triage by sase-1s7.land of PROPOSED FOLLOW-UP sase-1s7.5 note #15: Full CI run 42966182715 (master b0f947b91d) advisory visual-test job 130349372627 failed tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_gate.py::test_agent_session_gate_turns_narrow_png_snapshot in wait_for_svg_contains (visual-family timeout); prior Full CI 42942621559 visual-test at 39cdbd548a passed. sase-1s7's diffs at b0f947b91d touch no agent-session panel code (release-watch, test leak-detector, archive goldens). Same node and same premature/racy wait signature.

> **+1** by `sase-1s7.7.land` · 2026-11-11 15:46:57 EST
> **Observed since:** 2026-11-11 15:37:22 EST
>
> Landing triage of sase-1s7.7.2 note #3: separate release-branch rehearsal 42992733019 at 1c87598fc2bf760486dfb77e115e3a4bb8327af1 again failed tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_gate.py::test_agent_session_gate_turns_narrow_png_snapshot in its SVG readiness wait. Phase .2 note #4 accepted required qualification/exercise/verify-only publish; visual-test was advisory. The release changes in 474b11f90d do not touch panel focus or visual harness code. Existing sase-1s1 names this same node and readiness race; no new task. Fresh job-list replay is currently blocked by GitHub HTTP 502; this corroboration is the distinct retained rehearsal occurrence, not a claimed new local visual reproduction.

## References

- file:explicit:8f73ab815d3b462256446ba3

## Lineage

```mermaid
flowchart TD
    n0["sase-1s1: test_agent_session_gate_turns_narrow_png_snapshot returns before Reply focus is confirmed [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.grk][1] | Need full details of remaining high-impact unowned task candidates after excluding sase-1ra seeds | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md

<!-- sase:referenced-by:end -->
