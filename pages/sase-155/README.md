# Bead: sase-155 — test\_zero\_link\_selection\_is\_pixel\_identical\_to\_no\_rail\_at\_all differs at PNG byte 35 under host load, passes alone

[Bead Pages](../README.md) / sase-155

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11y.10.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11y.10.1.land.md) · **Size:** large
**Created:** 2026-09-21 03:50:58 EDT · **Closed:** 2026-10-30 04:42:48 EDT

## Description

Two captures of one running app (link rail cleared vs. rail unmounted) should be
byte-identical PNGs, but under host load they differ at PNG byte 35. Reported by two
phases of epic sase-11y.10.1, both reproducing it on trees without their changes.

- sase-11y.10.1.2 (PROPOSED FOLLOW-UP note #7, 2026-09-20): batched with the axe,
  axe_runs, axe_descriptions, axe_layout, link_rail and help_panel visual modules via
  `just fix-tui-screenshots --check -- <those six modules>`, it failed 3 of 3 on
  ec7dbbfdf + that phase and 2 of 3 on a pristine export of origin/master 8bb6e2ec1 (no
  service_host change). Run alone it passed 6 of 6 on the phase tree and 5 of 6 on the
  pristine tree. Host load1 was 23-32. Failure: `assert cleared_png == unmounted_png`.
- sase-11y.10.1.4 (PROPOSED FOLLOW-UP note #2, 2026-09-21): failed on clean HEAD in a
  baseline worktree during the full suite.

Likely cause: the test compares two renders of a live app, so any late paint (clock,
countdown, spinner, or rail teardown settling) between captures changes the bytes.
Neither report found a code change that caused it.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_link_rail.py::test_zero_link_selection_is_pixel_identical_to_no_rail_at_all`
- **Repro:** `just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_link_rail.py tests/ace/tui/visual/test_ace_png_snapshots_axe.py (batched, under host load)`

Proposed by sase-11y.10.1.2 note #7 and sase-11y.10.1.4 note #2. Batched under load: 3/3 fail on a phase tree, 2/3 fail on pristine origin/master 8bb6e2ec1. Alone: 6/6 pass on the phase tree, 5/6 pass on the pristine tree. Failure: assert cleared_png == unmounted_png, differing at PNG byte 35.

## Notes

[2026-10-30T08:42:48Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 802 gate-eligible full-lane records (30 days, at most five failures) plus all 4328 primary ToolRun failure-signature groups; current and historical node aliases/sibling scope searched. Recent scheduled Full CI 40976564464/41011050293, Master Gate 41023260975, and Full CI 40400940314 reviewed. Both scheduled visual manifests and complete capture logs were inspected; no matching failure, and applicable named snapshot records are byte-equal unchanged. Visual nodes are not assumed covered by the ordinary full-run store. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-155: test_zero_link_selection_is_pixel_identical_to_no_rail_at_all differs at PNG byte 35 under host load, passes alone [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
