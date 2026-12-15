# Bead: sase-1bz — First Ctrl+S after a fold plus programmatic refreshes is intermittently swallowed in the node-rail golden harness (masked by a retry loop)

[Bead Pages](../README.md) / sase-1bz

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1bn.land` · **Size:** large
**Created:** 2026-09-28 00:11:48 EDT · **Closed:** 2026-10-30 04:43:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1bn][1] | The retry loop lives in sase-1bn.5's node-rail golden harness; the epic introduced the rail goldens |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1bn/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_node_rail.py::test_agents_node_rail_by_project_png_snapshot`
- **Repro:** `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_agents_node_rail.py (after removing the _enter_rail retry)`

Proposed by phase bead sase-1bn.5 (PROPOSED FOLLOW-UP #1): while generating the node-rail goldens, the first `ctrl+s` after a group fold (`H`) plus programmatic `_refresh_agents_display` calls was intermittently swallowed before any deck state changed (focus, screen, and tab all correct, no modal). The phase worked around it with a bounded 3-try retry in `_enter_rail` (tests/ace/tui/visual/test_ace_png_snapshots_agents_node_rail.py:180-198) instead of finding the root cause.

sase-1bn land agent attempt to reproduce at master 52f7351ae (single press, no retry, `action_toggle_node_panel` instrumented): the by-project scenario (fold + refreshes) 6/6 passes serial, and plain + by-status scenarios 10/10 passes under `-n 4`, so 0 failures in 22 runs; every press reached `action_toggle_node_panel` and railed. Fail rate is therefore low or harness/host-load dependent. Not shown to be caused by the rail epic: `action_toggle_node_panel` dispatch predates it.

Asks: (1) find what can drop the first `ctrl+s` (a pending key chord from `H`/`o s`, `check_action` availability during a programmatic refresh, or the `except Exception: return` in `action_toggle_node_panel` hiding a raise), (2) fix it in product code if real, and (3) then delete the retry loop so the golden asserts a single press.

## Notes

[2026-10-30T08:43:28Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 802 gate-eligible full-lane records (30 days, at most five failures) plus all 4328 primary ToolRun failure-signature groups; current and historical node aliases/sibling scope searched. Recent scheduled Full CI 40976564464/41011050293, Master Gate 41023260975, and Full CI 40400940314 reviewed. Both scheduled visual manifests and complete capture logs were inspected; no matching failure, and applicable named snapshot records are byte-equal unchanged. Visual nodes are not assumed covered by the ordinary full-run store. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen. The golden helper still has the documented retry workaround; no new unmasked first-press recurrence was recorded. That limitation is retained rather than claiming the mechanism repaired.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bz: First Ctrl+S after a fold plus programmatic refreshes is intermittently swallowed in the node-rail golden harness (masked by a retry loop) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
