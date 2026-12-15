# Bead: sase-12b — Selection-health flake: commits renderer compact rows

[Bead Pages](../README.md) / sase-12b

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:17:40 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_commits_pane_rendering.py::test_commits_renderer_builds_compact_single_line_rows`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260912T035530Z-e48aa7db0fdc-3350252-full-run.json, last 20260918T035519Z-f90c6b549f6e-2814658-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-12b: Selection-health flake: commits renderer compact rows [ready]"]
```
