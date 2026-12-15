# Bead: sase-12j — Selection-health flake: suite gate automatic range peer capacity

[Bead Pages](../README.md) / sase-12j

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:24:29 EDT · **Closed:** 2026-10-27 09:01:29 EDT

## Description

\## Flake report

- **Test:** `tests/test_suite_gate_lease.py::test_default_automatic_range_keeps_room_for_a_peer_full_run`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 3 full-run failure records across 3 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260828T234933Z-0235ff059ad3-2414978-full-run.json, last 20260917T191507Z-43ddcf15f5a7-371414-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Notes

[2026-10-27T13:01:29Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_default_automatic_range_keeps_room_for_a_peer_full_run has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-12j: Selection-health flake: suite gate automatic range peer capacity [closed]"]
```
