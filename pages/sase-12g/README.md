# Bead: sase-12g — Selection-health flake: artifact capture default schema

[Bead Pages](../README.md) / sase-12g

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:21:50 EDT · **Closed:** 2026-10-27 09:01:18 EDT

## Description

\## Flake report

- **Test:** `tests/test_artifact_capture_policy.py::test_capture_config_default_and_schema`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260914T143506Z-8ed00c4ed67d-1150849-full-run.json, last 20260914T153829Z-16ee9c233645-2481419-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Notes

[2026-10-27T13:01:18Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_capture_config_default_and_schema has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-12g: Selection-health flake: artifact capture default schema [closed]"]
```
