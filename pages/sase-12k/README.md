# Bead: sase-12k — Selection-health flake: scoped suite gate exhausted pool token

[Bead Pages](../README.md) / sase-12k

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:25:28 EDT · **Closed:** 2026-10-27 09:01:34 EDT

## Description

\## Flake report

- **Test:** `tests/test_suite_gate_scoped_integration.py::test_scoped_run_takes_no_token_while_the_pool_is_exhausted`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 3 full-run failure records across 3 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260828T234933Z-0235ff059ad3-2414978-full-run.json, last 20260917T191507Z-43ddcf15f5a7-371414-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Notes

[2026-10-27T13:01:34Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_scoped_run_takes_no_token_while_the_pool_is_exhausted has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The only 9 store hit(s) are inside mass-failure records with 15+ failures each (last 2026-10-01T05:18Z). The flake-baseline gate does not count records with more than 5 failures, so these are not flake evidence. The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-12k: Selection-health flake: scoped suite gate exhausted pool token [closed]"]
```
