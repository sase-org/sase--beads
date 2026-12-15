# Bead: sase-df — Refresh or stabilize rich ANSI phase-show snapshot

[Bead Pages](../README.md) / sase-df

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.rc](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.rc/README.md)
**Created:** 2026-08-01 10:31:13 EDT · **Closed:** 2026-08-02 06:55:24 EDT

## Description

Repository-wide just test fails persistently at tests/test_bead/test_cli_show_style.py::test_show_closed_phase_with_markdown_rich_ansi_snapshot, including an isolated rerun. The current Rich rendering emits heading style ESC[1m where tests/fixtures/bead/show_style_closed_phase.ansi expects ESC[1;49m (and related background-style differences). This test and its golden were untouched while retuning model-alias defaults. Determine whether the renderer/dependency output should be stabilized or the intentional ANSI golden refreshed, then restore an exact passing snapshot.

## Notes

[2026-08-02T10:55:24Z · sase-dz.2] Root cause: Console(force_terminal=True) still honored ambient NO_COLOR without no_color=False; c1efe9f93 masked it by rewriting the golden to degraded output instead of fixing the renderer.

## Lineage

```mermaid
flowchart TD
    n0["sase-df: Refresh or stabilize rich ANSI phase-show snapshot [closed]"]
```
