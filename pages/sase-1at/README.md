# Bead: sase-1at — test\_uppercase\_g\_reaches\_detail\_bottom flakes under full parallel load

[Bead Pages](../README.md) / sase-1at

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-19x.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-19x.land.md) · **Size:** large
**Created:** 2026-09-26 14:33:18 EDT

## Description

Proposed by sase-19x.5 note #4. tests/test_notification_modal_scroll.py::test_uppercase_g_reaches_detail_bottom_from_real_input_path failed once during a loaded full-suite just check, then passed in isolation on the unchanged tree. The phase touched decks block files, not notification-modal scrolling. Investigate the timing or shared-state race; retain the real input-path assertion.

---

\## Flake report

- **Test:** `tests/test_notification_modal_scroll.py::test_uppercase_g_reaches_detail_bottom_from_real_input_path`
- **Repro:** `sase tool run check; .venv/bin/python -m pytest -q tests/test_notification_modal_scroll.py::test_uppercase_g_reaches_detail_bottom_from_real_input_path`

One failure under loaded full parallel just check and one focused pass on unchanged tree, reported in sase-19x.5 note #4. Serial recurrence unknown; fail rate unknown beyond that pair.

## Lineage

```mermaid
flowchart TD
    n0["sase-1at: test_uppercase_g_reaches_detail_bottom flakes under full parallel load [ready]"]
```
