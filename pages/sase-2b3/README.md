# Bead: sase-2b3 — test\_a\_cut\_off\_command\_is\_handed\_over\_once\[power-cut\] fails under a loaded check, passes on rerun

[Bead Pages](../README.md) / sase-2b3

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2at--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2at.md) · **Size:** large
**Created:** 2027-01-01 14:23:12 EST

## Description

Failed once in a full scoped check that also had other agents' work on the host. It passed when rerun right after with seven workers, and again in the next full scoped check. The failure text was not kept, so the cause is unknown.

---

\## Flake report

- **Test:** `tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[power-cut]`
- **Repro:** `sase tool run check`

1 failure in 2 full scoped checks (76,126 tests, 34 minutes, parallel). 1 pass in a focused rerun with 7 workers. Not tried serially. The change under test was the role capacity badge, which neither test reaches.

## Lineage

```mermaid
flowchart TD
    n0["sase-2b3: test_a_cut_off_command_is_handed_over_once[power-cut] fails under a loaded check, passes on rerun [open]"]
```
