# Bead: sase-21r — just check fails at lint (symvision): 8 unused public ACE ETA/stopwatch symbols from 60403aa4b1

[Bead Pages](../README.md) / sase-21r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p6--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1p6.md) · **Size:** small
**Created:** 2026-12-20 11:10:35 EST

## Description

\## CI failure

- **Node:** `lint (symvision)`

Deterministic: `just _lint-symvision` (and the lint (symvision) stage of
`sase tool run check`) reports the same eight unused-public symbols on every
run. Observed on HEAD `e786a8d86d` with an unrelated dirty tree (research-swarm
clan summaries); `git diff HEAD -- src/sase/ace` is empty. ToolRun
`dd848edbfa2a373088518678b5b65fc0` triaged 8 NEW with no owner.

Introduced by `60403aa4b1` (`feat(ace): add history-based ETA stopwatch to
updates badge`, ad-hoc agent `1oz`, plan `202612/updates_stopwatch.md`). No
open task or in-progress epic owns these names.

Unused public functions/classes:

- `RunEstimate` in `src/sase/ace/_update_runs_model.py`
- `nearest_rank` in `src/sase/ace/_update_runs_model.py`
- `update_stage_for` in `src/sase/ace/_update_runs_model.py`
- `update_stage_for` in `src/sase/ace/_update_attempts_model.py`
- `StopwatchView` in `src/sase/ace/tui/update_stopwatch.py`
- `format_running_duration` in `src/sase/ace/tui/update_stopwatch.py`
- `load_update_run_history` in `src/sase/ace/update_runs.py`
- `update_runs_path` in `src/sase/ace/update_runs.py`

Each name is used in-file and exported via `__all__`; tests import several of
them. Production consumers call other public entry points (`estimate_run`,
`load_update_run_history_in_worker`, `build_clock_pill`, `new_update_attempt`).
Tests do not keep a public symbol alive.

Fix per the symvision memory note: privatize in-file-only helpers (tests may
import `_foo`), keep a name public only when a non-test `src/` caller needs it,
and do not add `--epic-symbol` Justfile comments. Do not expand the ACE ETA
feature.

## Lineage

```mermaid
flowchart TD
    n0["sase-21r: just check fails at lint (symvision): 8 unused public ACE ETA/stopwatch symbols from 60403aa4b1 [open]"]
```
