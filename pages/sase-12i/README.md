# Bead: sase-12i — Selection-health flake: managed tmp bucket horizon audit

[Bead Pages](../README.md) / sase-12i

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:23:41 EDT · **Closed:** 2026-10-27 09:01:23 EDT

## Description

\## Flake report

- **Test:** `tests/test_managed_tmp_reaper.py::test_every_literal_managed_tmpdir_bucket_has_a_horizon`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260912T194154Z-3114dbd03c33-1573633-full-run.json, last 20260917T192435Z-ff088437985f-509941-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Notes

[2026-10-27T13:01:23Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_every_literal_managed_tmpdir_bucket_has_a_horizon has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-12i: Selection-health flake: managed tmp bucket horizon audit [closed]"]
```
