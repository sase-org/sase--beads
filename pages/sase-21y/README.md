# Bead: sase-21y — just check fails at lint (symvision): unused public leftovers from two ACE TUI splits

[Bead Pages](../README.md) / sase-21y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-bh.plugins\_browser\_rendering.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-bh.plugins_browser_rendering.0/README.md) · **Size:** small
**Created:** 2026-12-21 08:28:32 EST

## Description

\## CI failure

- **Node:** `lint (symvision)`

Deterministic: `just _lint-symvision` reports the same two unused-public symbols on every run after `sase-bob` is opened so URI pragmas can resolve. Observed on HEAD `dae704a32d` while splitting `plugins_browser_rendering.py`; `git diff HEAD` for these two files is empty. `sase tool run check` 4b0391976cf538d2cba1bed1a59b6d88 stopped earlier on missing `sase-bob`; a follow-up `just _lint-symvision` with that linked repo open reports only these two names.

Unused public functions:

- `provider_badge_markup` in `src/sase/ace/tui/modals/_plan_approval_view_verdict.py` (in-file caller at `_build_title_markup`; tests import it). Landed in `dae704a32d` (`refactor(ace): split plan approval view mixin`).
- `projected_detail_row_version` in `src/sase/ace/tui/actions/agents/_display_detail_projected.py` (in-file callers on the projected-detail mixin; tests import it). Landed in `02541b8b7a` (`refactor(ace): split agent detail renderer`).

Each name is used only in its defining file plus tests. Tests do not keep a public symbol alive.

Fix: privatize both helpers (tests may import `_provider_badge_markup` / `_projected_detail_row_version`). Do not add `--epic-symbol` Justfile comments. Distinct from ready sase-21r (eight ACE ETA/stopwatch symbols from `60403aa4b1`).

---

\## CI failure

- **Node:** `lint (symvision)`

Same two unused-public symbols on every just _lint-symvision run at dae704a32d after sase-bob is opened; in-file plus test-only callers, never intermittent.

## Lineage

```mermaid
flowchart TD
    n0["sase-21y: just check fails at lint (symvision): unused public leftovers from two ACE TUI splits [open]"]
```
