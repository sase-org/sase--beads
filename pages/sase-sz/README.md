# Bead: sase-sz — test\_visual\_idle.py errors under just check full lane without pinned visual renderer stack

[Bead Pages](../README.md) / sase-sz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0cm](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0cm.md) · **Size:** large
**Created:** 2026-08-24 13:42:47 EDT · **Closed:** 2026-08-27 09:40:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-up][1] | adjacent visual-lane report surfaced while triaging the 360-golden mismatch; not the same defect |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-up/README.md

<!-- sase:links:end -->

## Description

During commit_obligation_instructions verification on 2026-08-24, `just check` escalated to the full fast suite and reported 16 setup errors from tests/ace/tui/visual/test_visual_idle.py. Direct rerun of that file reproduced all 16 errors immediately. The shared failure is RendererEnvironmentError from tests/ace/tui/visual/conftest.py before test bodies run: the renderer fingerprint expects Python 3.12.11 era packages and resvg-py, but this workspace is Python 3.14.7 with newer markdown-it-py, mdit-py-plugins, pillow, pygments, rich, textual, tree-sitter, and no resvg-py. The current implementation diff only touches finalizer/xprompt/docs/memory instruction text and does not affect ACE visual renderer setup. Scope: keep visual-idle tests out of the ordinary non-visual just check lane or make the lane install/skip/report the pinned renderer stack coherently.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_visual_idle.py::test_visual_idle_waits_for_worker_and_five_converged_frames`

Deterministic setup failure, not intermittent: `.venv/bin/pytest tests/ace/tui/visual/test_visual_idle.py -q` reproduced 16/16 setup errors on the same tree with the same RendererEnvironmentError before any test body ran. This is an environment/selection contract failure, not a pass-on-rerun flake.

## Notes

[2026-08-27T13:40:05Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. Commit 9cf604978 (2026-08-25, one day after this bead was filed) added 'pytestmark = pytest.mark.visual' at tests/ace/tui/visual/test_visual_idle.py:24. tools/run_pytest:97 sets FAST_MARKER_EXPRESSION = "not slow and not visual", applied at lines 358/363/382, so the file is deselected from the ordinary just check / just test lanes. That is exactly the first remediation this bead's scope named ('keep visual-idle tests out of the ordinary non-visual just check lane'). Renderer-stack coherence for the dedicated just test-visual lane remains covered by sase-up and sase-u4.

## Lineage

```mermaid
flowchart TD
    n0["sase-sz: test_visual_idle.py errors under just check full lane without pinned visual renderer stack [closed]"]
```
