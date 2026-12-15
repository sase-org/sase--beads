# Bead: sase-14w — Agents-tab PNG snapshots capture the '(p)' view hint before it settles: filter\_bar\_editing and view\_picker\_five\_layouts fail the determinism check under load

[Bead Pages](../README.md) / sase-14w

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.0s.f0.f0--code` · **Size:** large
**Created:** 2026-09-20 21:28:19 EDT · **Closed:** 2026-09-25 08:32:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15y][1] | Same host-load PNG determinism-verify race class in Agents-tab snapshots, different tests |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15y/README.md

<!-- sase:links:end -->

## Description

Under heavy host load, two Agents-tab PNG snapshots capture a frame that differs between two
runs of the same tree by a single `(p)` key hint, which makes `just fix-tui-screenshots` refuse
to apply goldens with
`determinism verification disagreed with the first capture: verify_hash_mismatch:<golden>`.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_filter_bar.py::test_agents_filter_bar_editing_png_snapshot`
- **Repro:** `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_agents_filter_bar.py tests/ace/tui/visual/test_ace_png_snapshots_agents_panel_layout.py (on a loaded host)`

Observed while regenerating goldens for an unrelated top-bar change, on a host at load average
28-40 (16 CPUs, other agents running).

- Full `just fix-tui-screenshots` run 2: `verify_hash_mismatch` on
  `agents_filter_bar_editing_120x40.png` and `agents_view_picker_five_layouts_120x40.png`.
- In both, the capture-vs-verify pixel diff is confined to one row of the sub-bar (y ~ 92-115,
  x 585-1092) and the SVG text diff is exactly one text run, `(p)` (the `view:` picker key hint),
  present in one capture and absent in the other, e.g. `-' (p)]'` / `+']'`.
- The same run's other tests were deterministic; the golden itself matched at clean HEAD in a
  later check-only run, so the golden is fine and the frame is captured before the hint settles.
- Fail rate: 2 of 2 full runs under load had at least one flake of this class (the first run also
  flaked in agents_fleet, tracked separately as sase-14b). Not reproduced serially at low load.

Likely cause: the `wait_for_visual_idle` convergence accepts a frame before the `(p)` view hint
has been painted, the same host-load race class as sase-14b. The fix belongs in the tests' wait
predicates (wait for the hint text semantically), not in tolerance settings.

## Notes

[2026-09-25T12:32:36Z · sase-17d.land] Superseded by epic sase-17d: the Agents 'view:' chip and its '(p)' picker key hint were deleted by sase-17d.10.1.2 (742c1df38b), and agents_view_picker_five_layouts_120x40.png plus its test were deleted with the p view picker. No '(p)' hint remains in src/sase/ace/tui at 8fd6a054fd, so the flaky text run this task describes can no longer render in agents_filter_bar_editing. Verified by sase-17d.land.

## Lineage

```mermaid
flowchart TD
    n0["sase-14w: Agents-tab PNG snapshots capture the '(p)' view hint before it settles: filter_bar_editing and view_picker_five_layouts fail the determinism check under load [closed]"]
```
