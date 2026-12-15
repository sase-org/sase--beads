# Bead: sase-t3 — Notification tab priority-mark tests fail only in full selected lane

[Bead Pages](../README.md) / sase-t3

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0cq](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0cq.md) · **Size:** large
**Created:** 2026-08-24 15:03:44 EDT · **Closed:** 2026-09-18 12:14:03 EDT

## Description

During unrelated Artifacts query-history verification, just check selected a 7,238-node ACE-heavy lane and failed six notification tab-order/priority-mark tests. The local diff does not touch notification modal/tag strip code, and the same six nodes pass immediately in isolation. The failures all show Beads priority/lowered-tab state not matching expected ordering or missing the down marker, so they likely share one order-dependent/global-state cause.

---

\## Flake report

- **Test:** `tests/test_notification_modal_tag_strip.py::test_tag_strip_renders_a_down_mark_only_on_a_lowered_tab`
- **Repro:** `.venv/bin/python -m pytest tests/test_notification_modal_mark_and_tabs.py::test_panel_and_hyphenated_tag_labels_are_humanized tests/test_notification_modal_tab_order.py::test_declared_panels_sort_after_hitl_and_before_other_tabs tests/test_notification_modal_tag_strip.py::test_a_narrow_tag_strip_sheds_inactive_labels_instead_of_whole_tabs tests/test_notification_modal_tag_strip.py::test_tag_strip_renders_a_down_mark_only_on_a_lowered_tab tests/test_notification_modal_tag_strip.py::test_tag_strip_click_ranges_survive_a_priority_mark tests/test_notification_modal_tag_strip.py::test_a_narrow_tag_strip_keeps_the_priority_mark_after_shedding_labels -q`

just check failed tests/test_notification_modal_mark_and_tabs.py::test_panel_and_hyphenated_tag_labels_are_humanized, tests/test_notification_modal_tab_order.py::test_declared_panels_sort_after_hitl_and_before_other_tabs, and four tests/test_notification_modal_tag_strip.py nodes in the 7,238-node selected lane; immediate focused rerun of all six nodes passed: 6 passed in 17.67s.

## +1 Evidence

> **+1** by `sase-tj.land` · 2026-08-25 14:56:11 EDT
> **Observed since:** 2026-08-25 14:23:13 EDT
>
> Independently reproduced by phase agent sase-tj.5--1 (epic sase-tj, Artifacts Agent pane) on 2026-08-25 ~13:17 EDT, recorded as a PROPOSED FOLLOW-UP on bead sase-tj.5 and routed here by sase-tj.land. During Agent-pane query-session verification, just check failed six notification tab/tag-strip tests; the exact six nodes passed when rerun directly in the same workspace. Same signature as this bead: full-lane-only failure of the notification tab-order/priority-mark/tag-strip set, clean on isolated rerun. The phase diff touched only src/sase/ace/tui/widgets/artifacts/agents_* and the agents query profile -- no notification modal, tab-strip, or priority-mark code -- so it is independent of the original report's Artifacts query-history diff. Second observation of this set on a different tree within ~22h.

## Lineage

```mermaid
flowchart TD
    n0["sase-t3: Notification tab priority-mark tests fail only in full selected lane [closed]"]
```
