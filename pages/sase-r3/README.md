# Bead: sase-r3 — test\_jump\_all\_modal\_ctrl\_u\_scrolls\_up\_without\_dismissing fails under the full parallel lane, passes on isolated rerun

[Bead Pages](../README.md) / sase-r3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qt.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qt.land/README.md) · **Size:** large
**Created:** 2026-08-19 13:31:19 EDT · **Closed:** 2026-08-24 13:29:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-og][1] | a Textual modal test whose fixed pause(0.25) read of an async verdict fails under a loaded lane; if this node settles the modal the same way, one bounded-wait fix retires both. |
| related | [bead:sase-pe][2] | tests/ace/tui modal test that fails under the full parallel lane on a widget that had not mounted yet; same lane, same modal-settle family. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-og/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pe/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_jump_all_modal_hints.py::test_jump_all_modal_ctrl_u_scrolls_up_without_dismissing`
- **Repro:** `just check` (escalated to the full parallel lane)

PROPOSED BY phase bead sase-qt.4 (epic sase-qt, "ACE Memory panel for browsing
and editing SASE memory notes"), routed here by that epic's land agent.

OBSERVED: the node failed once inside a full-suite `just check` run on
2026-08-19 (34045 passed in that run) and passed when rerun individually on the
same tree. The phase's diff added the Memory panel shell
(`src/sase/ace/tui/modals/memory_panel*.py`), a TCSS block, and the modal export
table entry; it does not touch the JumpAll modal, its hints, or `ctrl+u`
scrolling, so the phase did not cause this.

NOT YET CORROBORATED: single sighting from one workspace. The node is NOT in
`tests/reproducible_flake_baseline.txt`, so `tools/selection_health
--fail-on-new-flake` will treat a second sighting as a new flake and turn
`check-full` red. Confirm it reproduces before chasing a mechanism, and per that
file's header add a baseline entry naming this bead only once there is real
repeat evidence.

LIKELY SHAPE: this is a Textual modal key-handling assertion, the same family as
several already-tracked parallel-lane flakes where a modal's async settle does
not complete under load -- compare sase-og (a fixed `pause(0.25)` read of an
async verdict in `test_snippet_name_modal.py`), sase-pe
(`test_enter_loads_raw_definition_and_binds_source`, NoMatches on a widget that
had not mounted yet), and sase-qm. If the test settles the modal with a fixed
`pause()` rather than a bounded wait for the scroll offset to change, the fix is
the same bounded-wait shape those beads describe.

SCOPE: confirm the failure mode from a real reproduction (the original run's
traceback was not captured), then either make the test wait deterministically on
the scroll offset or fix the modal path that drops the `ctrl+u` under load.

---

\## Flake report

- **Test:** `tests/ace/tui/test_jump_all_modal_hints.py::test_jump_all_modal_ctrl_u_scrolls_up_without_dismissing`
- **Repro:** `just check`

Failed once during a full-suite `just check` run on 2026-08-19 (34045 passed in that run) at epic sase-qt phase 4, then passed on an isolated rerun of the same tree. Fail rate 1/2 observed; parallel-lane only, not reproduced serially. Confirmed still passing serially at HEAD a67ba351f. Single workspace, single head. Not present in tests/reproducible_flake_baseline.txt, so a second sighting will trip tools/selection_health --fail-on-new-flake.

## Notes

[2026-08-19T17:31:58Z · sase-qt.land] RELATED: sase-og — a Textual modal test whose fixed pause(0.25) read of an async verdict fails under a loaded lane; if this node settles the modal the same way, one bounded-wait fix retires both.

[2026-08-19T17:32:14Z · sase-qt.land] RELATED: sase-pe — tests/ace/tui modal test that fails under the full parallel lane on a widget that had not mounted yet; same lane, same modal-settle family.

[2026-08-25T22:04:48Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-og

[2026-08-25T22:04:49Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-pe

## Lineage

```mermaid
flowchart TD
    n0["sase-r3: test_jump_all_modal_ctrl_u_scrolls_up_without_dismissing fails under the full parallel lane, passes on isolated rerun [closed]"]
```
