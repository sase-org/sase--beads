# Bead: sase-20k — 8 models-panel and prompt-model-completion PNG goldens fail deterministically in visual-test

[Bead Pages](../README.md) / sase-20k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.land/README.md) · **Size:** large
**Created:** 2026-12-18 20:48:21 EST

## Description

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_models_panel_navigation.py::test_models_panel_bucket_png_snapshot`

Fails deterministically with identical pixel diff counts across two hosted `release.yml` `qualify-ci / visual-test` runs (50210213481 job 154857774229 and 50231485257 job 154926723287, proposed by `sase-1zz.4` note #2) and locally on clean `origin/master` `85f9a31599` via `TZ=UTC .venv/bin/python -m pytest -q -m visual tests/ace/tui/visual/test_ace_png_snapshots_models_panel_navigation.py tests/ace/tui/visual/test_ace_png_snapshots_model_completion.py` (5 failed: `prompt_model_completion_aliases_120x40.png` differs by the exact same 202/1520532 (0.013285%) pixels locally and in CI).

All 8 affected snapshots (0.013%-0.027% changed pixels):
- `models_panel_bucket_120x40.png` (`tests/ace/tui/visual/test_ace_png_snapshots_models_panel_navigation.py::test_models_panel_bucket_png_snapshot`)
- `models_panel_bucket_drilled_in_120x40.png` (`tests/ace/tui/visual/test_ace_png_snapshots_models_panel_navigation.py::test_models_panel_bucket_drilled_in_png_snapshot`)
- `models_panel_worker_override_drilled_in_120x40.png` (`tests/ace/tui/visual/test_ace_png_snapshots_models_panel_navigation.py::test_models_panel_worker_override_drilled_in_png_snapshot`)
- `models_panel_overrides_120x40.png` (`tests/ace/tui/visual/test_ace_png_snapshots_models_panel.py`)
- `prompt_model_alias_completion_full_dark_120x40.png` (`tests/ace/tui/visual/test_ace_png_snapshots_model_alias_completion.py`)
- `prompt_model_alias_completion_full_light_120x40.png` (`tests/ace/tui/visual/test_ace_png_snapshots_model_alias_completion.py`)
- `prompt_model_completion_aliases_120x40.png` (`tests/ace/tui/visual/test_ace_png_snapshots_model_completion.py::test_model_completion_alias_only_menu_png_snapshot`)
- `prompt_model_completion_mixed_120x40.png` (`tests/ace/tui/visual/test_ace_png_snapshots_model_completion.py::test_model_completion_mixed_menu_png_snapshot`)

Find which commit changed these renders and verify whether the visual change is intentional before recapturing goldens.

## Lineage

```mermaid
flowchart TD
    n0["sase-20k: 8 models-panel and prompt-model-completion PNG goldens fail deterministically in visual-test [open]"]
```
