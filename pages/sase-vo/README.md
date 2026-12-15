# Bead: sase-vo — test\_commits\_persistent\_filter\_small\_terminal\_png\_snapshot captures a frame wait\_for\_visual\_idle accepted but the golden does not match

[Bead Pages](../README.md) / sase-vo

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-um.9.5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-um.9.5.land/README.md) · **Size:** large
**Created:** 2026-08-29 14:19:39 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-up][1] | Ruled out as the cause here: sase-up is a one-row chrome shift across 360 goldens, while this mismatch keeps the same layout and hit 1 of 841 visual tests. |
| related | [bead:sase-uy][2] | Sibling node in the same file with the same remedy shape: add an explicit semantic wait before assert_page_png because wait_for_visual_idle is not a sufficient readiness signal for this pane. |
| related | [bead:sase-wh][3] | Sibling flake surfaced by the same sase-w0 landing verification run with the same profile: parallel-only PNG mismatch that wait_for_visual_idle accepted |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-up/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-uy/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wh/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-um.9.5.3 (note #6) during epic sase-um.9.5 ("Complete the
interrupted sase-um.9 release-gate landing"), routed to a task by sase-um.9.5.land on
2026-08-29.

`wait_for_visual_idle` accepted a frame that the golden does not match, on a test whose
widget-level assertions had already passed. Before the screenshot the test asserts the
resolved filter text, the "capped" filter status, and the `[1/2+]` stitches position,
then waits for `pane._diff_cache` and generic visual idle -- so the raced content is
something none of those signals cover. Golden and actual share the same layout, which
rules out the one-row chrome shift that sase-up tracks; the difference is content inside
a settled layout.

Triage should identify which async content is still in flight at screenshot time and add
an explicit semantic wait for it, the same remedy sase-uy prescribes for the sibling
`test_commits_sidecar_filter_png_snapshot` in this file. Filed as its own bead rather
than a +1 on sase-uy because sase-uy's root cause (a bulk regeneration blessed a
pre-brief golden) is established and node-specific, while this node's raced content has
not been identified yet -- corroborating there would assert a shared root cause that has
not been shown.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_commits.py::test_commits_persistent_filter_small_terminal_png_snapshot`
- **Repro:** `just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_commits.py::test_commits_persistent_filter_small_terminal_png_snapshot`

One CI failure in a 841-test visual job that was otherwise green:

- Full CI run 33226037754, visual-test job 99030887452, SHA 1a1463028: 841 passed,
  1 failed. ACE PNG mismatch on artifacts_stitches_persistent_filter_80x24.png,
  146865 of 632184 pixels (23.2% material). Golden and actual share the same layout.
  The test's own widget assertions ([1/2+] position, "capped" status, resolved query
  bar text) all passed before the screenshot was taken.

Not reproduced serially: the epic's workspace rerun deselected the node because the
visual lane is a pytest extra (FAST_MARKER_EXPRESSION excludes it from
just test/just check/just check-full). A targeted repro therefore needs
`just test-visual -- <node>` under load. Do not mute, and do not rebaseline the golden
until the raced content is identified.

## +1 Evidence

> **+1** by `sase-w0.land` · 2026-09-04 06:50:04 EDT
> **Observed since:** 2026-09-04 06:41:55 EDT
>
> Independent reproduction during epic sase-w0 landing verification (tree 719275bc8, 2026-09-04, recorded by phase sase-w0.5 and routed by sase-w0.land): test_commits_persistent_filter_small_terminal_png_snapshot failed twice identically with a ~23% pixel diff under the full parallel 'just test-visual' run and passed 1/1 in isolation on the same tree. The test touches no plugins_browser/Updates code, so the sase-w0 merge is unrelated; failure profile matches this bead (content mismatch inside a settled layout that wait_for_visual_idle accepted).

## Lineage

```mermaid
flowchart TD
    n0["sase-vo: test_commits_persistent_filter_small_terminal_png_snapshot captures a frame wait_for_visual_idle accepted but the golden does not match [closed]"]
```
