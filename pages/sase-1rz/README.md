# Bead: sase-1rz — Archive restore toast PNG flakes after its toast expires during settling

[Bead Pages](../README.md) / sase-1rz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.2.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.land/README.md) · **Size:** large
**Created:** 2026-11-07 18:28:09 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_archive_actions.py::test_archive_restored_row_with_toast_png_snapshot`
- **Repro:** `sase tool run test-visual`

Proposed by sase-1rq.2.1.5.1.4 note 2. ToolRun 23c36bb7de62054ea9523a65d7444ea2 on 5922991bcf plus the recovered golden patch failed the first assertion for "is back in the inbox" after j/settle/stabilize, then passed unchanged on built-in recapture in 5.70s. Lander independently read both outcomes. The same log contains archive-reader-hydrate AttributeError: SimpleNamespace has no status; source still builds that incomplete fake agent. Determine and fix the toast-lifetime capture seam plus malformed hydration fixture without broad waits or masking pump errors. One first-pass failure and one serial pass observed; rate unknown. Epic edits did not touch this fixture or archive restore behavior.

## References

- file:explicit:75c033fca2a65c5156167bcb

## Lineage

```mermaid
flowchart TD
    n0["sase-1rz: Archive restore toast PNG flakes after its toast expires during settling [ready]"]
```
