# Bead: sase-2b2 — test\_tab\_reaches\_every\_field\_and\_scrolls\_it\_into\_view fails under a loaded check, passes on rerun

[Bead Pages](../README.md) / sase-2b2

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2at--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2at.md) · **Size:** large
**Created:** 2027-01-01 14:22:55 EST

## Description

Failed once in a full scoped check that also had other agents' work on the host. It passed when rerun right after with seven workers, and again in the next full scoped check. The failure text was not kept, so the cause is unknown.

---

\## Flake report

- **Test:** `tests/ace/tui/test_gate_input_panel_layout.py::test_tab_reaches_every_field_and_scrolls_it_into_view`
- **Repro:** `sase tool run check`

1 failure in 2 full scoped checks (76,126 tests, 34 minutes, parallel). 1 pass in a focused rerun with 7 workers. Not tried serially. The change under test was the role capacity badge, which neither test reaches.

## Lineage

```mermaid
flowchart TD
    n0["sase-2b2: test_tab_reaches_every_field_and_scrolls_it_into_view fails under a loaded check, passes on rerun [open]"]
```
