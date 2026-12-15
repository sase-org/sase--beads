# Bead: sase-12d — Selection-health flake: visual fixture host path audit

[Bead Pages](../README.md) / sase-12d

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:19:20 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_visual_fixture_host_paths.py::test_visual_fixtures_embed_no_host_home_paths`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260819T204028Z-9f24f133d76c-2878562-full-run.json, last 20260914T185259Z-dd672fd6cbd3-2641591-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-12d: Selection-health flake: visual fixture host path audit [ready]"]
```
