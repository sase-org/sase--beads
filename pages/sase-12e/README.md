# Bead: sase-12e — Selection-health flake: completion mutex groups

[Bead Pages](../README.md) / sase-12e

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:20:10 EDT

## Description

\## Flake report

- **Test:** `tests/completion/test_build.py::test_mutex_groups_found`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260829T145515Z-fbd37ca3da3b-1420141-full-run.json, last 20260914T161525Z-9ff2662c0cb7-3274129-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-12e: Selection-health flake: completion mutex groups [ready]"]
```
