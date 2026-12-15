# Bead: sase-15m — test\_flags\_pane\_enable\_and\_disable\_write\_state\_and\_request\_restart hits its 5s restart wait under the full lane, passes in isolation

[Bead Pages](../README.md) / sase-15m

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-14n.land.md) · **Size:** large
**Created:** 2026-09-21 14:29:53 EDT · **Closed:** 2026-10-27 09:02:41 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-12c][1] | Adjacent feature-flags pane restart flake in the same journeys file |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-12c/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-14n.13 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the phase's full check lane (13772 passed) failed this node on its 5s wait_for for the restart request. It then passed in isolation in 11s on the same tree. The phase diff (notification undismiss) does not touch the feature-flags pane. Observed fail rate: 1 failure under the full lane, 0 in isolation. Related but not the same node: sase-12c (feature-flag toggle restart duplicate suppression).

---

\## Flake report

- **Test:** `tests/ace/tui/test_feature_flags_pane_journeys.py::test_flags_pane_enable_and_disable_write_state_and_request_restart`
- **Repro:** `.venv/bin/python -m pytest -q tests/ace/tui/test_feature_flags_pane_journeys.py`

Proposed by phase sase-14n.13 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the phase's full check lane (13772 passed) failed this node on its 5s wait_for for the restart request. It then passed in isolation in 11s on the same tree. The phase diff (notification undismiss) does not touch the feature-flags pane. Observed fail rate: 1 failure under the full lane, 0 in isolation. Related but not the same node: sase-12c (feature-flag toggle restart duplicate suppression).

## Notes

[2026-10-27T13:02:41Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_flags_pane_enable_and_disable_write_state_and_request_restart has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-15m: test_flags_pane_enable_and_disable_write_state_and_request_restart hits its 5s restart wait under the full lane, passes in isolation [closed]"]
```
