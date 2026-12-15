# Bead: sase-12c — Selection-health flake: feature flag toggle restart duplicate suppression

[Bead Pages](../README.md) / sase-12c

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:18:30 EDT · **Closed:** 2026-10-27 09:01:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15m][1] | Adjacent feature-flags pane restart flake in the same journeys file |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15m/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_feature_flags_pane.py::test_confirmed_toggle_restarts_axe_and_suppresses_duplicates`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260915T135558Z-b2a10778e6f8-3567417-full-run.json, last 20260915T181218Z-dcfb1c1db7b4-1485909-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Notes

[2026-09-21T15:44:04Z · sase-11y.11.land] Adjacent evidence (sase-11y.11 land agent, 2026-09-21, workspace sase_32 at master f330e2b94 plus landing edits): tests/ace/tui/test_feature_flags_pane_journeys.py::test_toggle_commits_saved_state_before_restart_runs failed once in a parallel just test-scoped lane (4 workers, 40 min, 16819 passed) and passed alone on the same tree. Same toggle-then-restart family as this node.

[2026-10-27T13:01:13Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_confirmed_toggle_restarts_axe_and_suppresses_duplicates has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-12c: Selection-health flake: feature flag toggle restart duplicate suppression [closed]"]
```
