# Bead: sase-zk — just check fails at lint (symvision): update\_handler split imports 6 private helpers across its new modules

[Bead Pages](../README.md) / sase-zk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zf.land/README.md) · **Size:** small
**Created:** 2026-09-10 22:56:49 EDT · **Closed:** 2026-10-26 13:50:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13l][1] | Same class: a toobig split landed with a red lint gate; sase-13k is the mypy gate that masks this one |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13l/README.md

<!-- sase:links:end -->

## Description

Found by the sase-zf land agent's required post-close `just symvision` run. `just symvision` (and therefore the `_lint-symvision` gate inside `just check`) fails on clean master 26d84256a: "Private functions/classes should not be imported" for 13 entries. Root cause: untagged commit 843e4b8b8 "refactor(update): split update_handler.py into focused modules" split src/sase/main/update_handler.py but kept underscore-private names imported across the new module boundaries — update_handler.py imports _handle_dry_run/_handle_live_update/_handle_mode_switch and update_handler_dry_run.py imports _call_plan_dev_update/_fail/_tool_python from update_handler_support.py. Symvision's name-based matching then also flags the same-named private definitions in pipe_handler.py, plugins/cli_install.py, plugins/cli_update.py, plugins/cli_uninstall.py, and tmux_agent/cli.py, which are only used locally. Fix per the symvision reference memory: make the genuinely cross-module symbols public in the new update_handler_* modules (rename without the leading underscore) rather than whitelisting; the collateral same-named locals should then clear on their own. Same failure class as closed tasks sase-tb/sase-ta (private imports across freshly split modules) but a different split and root commit.

---

\## CI failure

- **Node:** `just _lint-symvision (symvision src/sase)`

Deterministic static lint over source text: two consecutive just symvision runs on the same clean tree fail identically, naming the same 13 private-import definitions; the cross-module private imports are visible in the committed source (src/sase/main/update_handler.py:33-35, update_handler_dry_run.py:10) introduced by 843e4b8b8.

## Notes

[2026-09-11T15:11:28Z · sase-yy.8.6.land--2] CORROBORATING SOURCE EVIDENCE from sase-yy.8.6.2 note #1: at primary 2b811499c, update_handler.py still imports _handle_dry_run/_handle_live_update/_handle_mode_switch across modules and dry_run still imports _call_plan_dev_update/_fail/_tool_python from update_handler_support. Same root cause and required repair as this task; no new task or claimed fresh Symvision run.

[2026-09-12T21:21:36Z · sase-zn.land] sase-zn.5 proposal 1 disposition from sase-zn.land: the old private-import failure is already recorded here. Current primary e498ce822 imports public handle_dry_run/handle_live_update/handle_mode_switch and public support helpers; git history places the repair in 18f472c96. No fresh failure or +1 claimed. Audit just symvision initiated stale-core setup and was stopped before the gate, so this is source evidence only. No duplicate task and no task close performed.

[2026-10-26T17:50:17Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 18f472c96 made the update_handler helpers public; no underscore cross-module imports remain in src/sase/main/update_handler*.py and symvision/lint is green in Master Gate 40335100398 at HEAD.

## +1 Evidence

> **+1** by `toobig-58.continuation_capture.0` · 2026-09-11 19:23:49 EDT
> **Observed since:** 2026-09-11 18:43:31 EDT
>
> Independent reproduction during continuation_capture package split verification at 62ad9b657: after fixing continuation_capture package Symvision private imports, just check passed fmt python, fmt markdown, keep-sorted, ruff, mypy, feature flags, pyscripts, test waits, changelog, and patch/stitch terminology, then failed lint (symvision) only on the same update_handler private-import cluster tracked here (_call_plan_dev_update, _completion_refresh_after_update, _fail, _handle_dry_run, _handle_live_update, _handle_mode_switch, _render_completion_refresh, _tool_python, plus collateral same-named local helpers). The new continuation_capture package no longer appears in Symvision output, and focused continuation/audit tests passed 11/11. Deterministic static lint failure, not a flake.

> **+1** by `toobig-58.test_repo_handler_open.0` · 2026-09-11 20:54:52 EDT
> **Observed since:** 2026-09-11 20:46:26 EDT
>
> Independent reproduction during test_repo_handler_open split verification: focused repo-open tests passed through just test (18 passed), then required just check passed fmt python, fmt markdown, keep-sorted, ruff, mypy, feature flags, pyscripts, test waits, changelog, and patch/stitch terminology before failing lint (symvision) at just _lint-symvision. Failure output names the same private-import cluster already tracked here, including _call_plan_dev_update, _completion_refresh_after_update, _fail, _handle_dry_run, _handle_live_update, _handle_mode_switch, _render_completion_refresh, _tool_python, and collateral same-named locals in pipe_handler/plugins/tmux. Local diff only touches tests/main repo-open test files and repo_handler_helpers.py; src/sase has no diff, so this is deterministic static lint debt, not a flake or caused by this turn.

## Lineage

```mermaid
flowchart TD
    n0["sase-zk: just check fails at lint (symvision): update_handler split imports 6 private helpers across its new modules [closed]"]
```
