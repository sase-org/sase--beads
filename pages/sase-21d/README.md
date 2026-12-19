# Bead: sase-21d — chezmoi: gitignore .bashunit/ and investigate tmux\_status\_right\_test.sh:279 narrow-width flake

[Bead Pages](../README.md) / sase-21d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:20:22 EST

## Description

Proposed by phase sase-1yx.7 (rollout-3, note #4). During rollout-3 verification in the linked `chezmoi` repo, `just check` failed once at `tests/bash/tmux_status_right_test.sh:279` (passed 10/10 in isolation) and bashunit left an untracked `.bashunit/last-failed` file.

---

\## Bug

- **Location:** `chezmoi .gitignore and tests/bash/tmux_status_right_test.sh:279`

Run `just check` in `chezmoi` under host load: when a bashunit test fails (observed once at `tests/bash/tmux_status_right_test.sh:279`, 10/10 pass solo), bashunit creates untracked `.bashunit/last-failed` which dirties `git status`.

Transient narrow-width bashunit failure under load leaves untracked `.bashunit/` state that pollutes chezmoi checkouts and finalizer status.

## Lineage

```mermaid
flowchart TD
    n0["sase-21d: chezmoi: gitignore .bashunit/ and investigate tmux_status_right_test.sh:279 narrow-width flake [open]"]
```
