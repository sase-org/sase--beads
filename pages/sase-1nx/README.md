# Bead: sase-1nx — test\_agents\_final\_row\_states\_png\_snapshot intermittently drifts at widths 60 and 80

[Bead Pages](../README.md) / sase-1nx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nn.8.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.8.4.land.md) · **Size:** large
**Created:** 2026-10-24 08:53:41 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1jz][1] | Adjacent visual readiness work; final-row drift is not yet proven to share the deck-race cause |
| related | [bead:sase-1o4][2] | Adjacent TUI visual-golden work, but a different node, image, and repeated-failure pattern. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1jz/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1o4/README.md

<!-- sase:links:end -->

## Description

Discovered by sase-1nn.8.4.land while auditing the canceled release watch. Full CI 40077730487 at dc2cc11324 reports agents_final_rows_60x40 drift (8667/769500 pixels) and agents_final_rows_80x40 drift (11761/1019844) after strict recaptures, although all 1388 visual tests passed. Full CI 40085700689 at the unchanged SHA is check/clean (1123 unchanged), including both images. One failing and one passing full visual run; no isolated reproduction attempted. Both widths are cases of test_agents_final_row_states_png_snapshot in tests/ace/tui/visual/test_ace_png_snapshots_agents_final_rows.py. The test pins visual time, loads five FINAL-state fixtures, goes to Agents, asserts FINALIZING and the seal glyph, then captures. Root cause is not established: inspect the retained image reports and determine missing semantic readiness or an uncontrolled input before changing code/goldens. Do not weaken exact pixels, increase timeouts, retry assertions, or blindly regenerate. Large because causal diagnosis and bounded reproduction remain open. Same-type/all-type node searches and recent task sweep found no duplicate; active epic review found no demonstrated causal implementation owner. Related active sase-1jz handles deck readiness, but these two final-row cases are not yet proven to share its cause.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_final_rows.py::test_agents_final_row_states_png_snapshot`
- **Repro:** `TZ=UTC just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_agents_final_rows.py`

FAIL Full CI 40077730487 job 120827467399; PASS Full CI 40085700689 job 120851129789. Same SHA dc2cc11324f6cd3696603ec56e2458f113936ab1. One failure in two full visual runs. Exact deltas and logs retained in attached audit; no local serial reproduction yet.

## +1 Evidence

> **+1** by `sase-1q2.land` · 2026-10-31 05:09:07 EDT
> **Observed since:** 2026-10-31 04:52:27 EDT
>
> Corroborated by sase-1q2 landing (from sase-1q2.6 note 1): Full CI 41174188852 (dd72e6d78a) visual-test job 124461878869 lists agents_final_rows_80x40.png under 'unstable (passed on recapture)' (group-2, 1 member). sase-1q2.6's current-master targeted visual check could not reproduce it.

## References

- file:explicit:c12008cebe29a875c6afb8fe

## Lineage

```mermaid
flowchart TD
    n0["sase-1nx: test_agents_final_row_states_png_snapshot intermittently drifts at widths 60 and 80 [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1q2.6--1][1] | Check ownership and status for Full CI visual snapshot drift | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q2.6.md

<!-- sase:referenced-by:end -->
