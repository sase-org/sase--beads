# Bead: sase-26s.1.4 — Measure SASE's CPU and memory on macOS

[Bead Pages](../README.md) / [sase-26s.1](sase-26s.1.md) / sase-26s.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.plan.md) · **Assignee:** `sase-26s.1.4` · **Size:** small
**Created:** 2026-12-28 15:53:19 EST · **Closed:** 2026-12-28 22:05:27 EST
**Plan:** [202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Description

mac-recipe: add a macOS measurement recipe to the performance runbook and record the Mac's numbers before any fix.

## Notes

[2026-12-28T22:22:32Z · sase-26s.1.4--1] Added macOS idle-host measurement recipe and 30-minute MacBook baseline (2026-12-28 16:36:18-17:06:18 EST, Apple M1 8 GiB, macOS 26.5 build 25F71, battery 37%->22%, sase cfed2bef47 / sase-core fdbdf13c, post-sase-26r & pre-sase-26s.1, TUI open/idle, AGENTS_SEEN=none, STABLE=True) to docs/contribute/perf-runbook.md. Baseline before: SASE total 99.39% of 1 core (23.73% own + 75.66% children), 1970.2 MiB (1.92 GiB) across 19 live procs, 31.60 job starts/min (84% no-op); tmux (outside SASE) 21.52% CPU (12.2 MiB). Monitor: mn0xtd82c6fk.

[2026-12-29T01:14:45Z · sase-26s.1.4--4] PROPOSED FOLLOW-UP: Corroborate sase-20b — on master 14c543784c with no linked sase-bob checkout in this workspace, sase tool run check (ToolRun 51162fed8b8c827a623d4887a25570b6, monitor jdpexfxxmvea) failed at lint (symvision) on the six sase-bob URI pragmas (observe, BeadBindingError, BeadBindingConflictError, BindTurnBeadResult, bind_turn_bead, launch_proc_status) because ~/.cache/symvision/external-repos/git-github.com-bobs-org-sase-bob-a9dc6befc02a8287 is frozen at f683b1e (2026-12-18). Running 'sase repo open sase-bob' (at 957d0c5) immediately cleared all six errors on the unchanged tree.

[2026-12-29T02:37:28Z · sase-26s.1.4--5] PROPOSED FOLLOW-UP: Serialize or guard configure_primary_for_sharing writes to primary .git/config (size: small, task_type: bug) — src/sase/workspace_provider/_git_objects_git.py:109 (called from _utils_checkout_clone.py:312 and git_objects.py:123,132) unconditionally runs 'git config --local gc.pruneExpire never' and 'sase.gitObjectsSource true' without checking existing values or locking. Concurrent workspace clones (e.g. RebootHarness.launch_prompts spawning two sase run processes in tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[shutdown]) race on <primary>/.git/config.lock and fail with 'error: could not lock config file .git/config: File exists'. Observed in ToolRun f8ddc625a1f6c2bd7b06cd7d7afc242a (monitor ttdce61mnxzc) on 14c543784c; immediate rerun passed (1 passed in 34.98s). Fix by short-circuiting when already configured and/or synchronizing primary config writes.

[2026-12-29T02:37:35Z · sase-26s.1.4--5] PROPOSED FOLLOW-UP: Bump plugins.required sase-github floor (or mock parse_repo_ref in test_configured.py) so reused workspace venvs with sase-github 0.2.6 do not fail 5 tests in tests/project_onboarding/test_configured.py (size: small, task_type: bug) — Also logged as DISCOVERED ISSUE on active epic sase-260.1 (which added test_configured.py in 296a8cf101); land agent should skip creating a task bead if sase-260.1 already resolved it. Observed in ToolRun f8ddc625a1f6c2bd7b06cd7d7afc242a on 14c543784c; upgrading sase-github 0.2.6->0.2.26 cleared all 5 failures.

[2026-12-29T03:05:27Z · sase-26s.1.4--mon-4] Closed by explicit `sase stitch create -B close` after create_commit landed f442d7d8fd ("docs(perf): add macOS idle-host measurement recipe and MacBook baseline"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-26s.1.4` if more work remains.

## Dependencies

- **Blocks:** [sase-26s.1.6](sase-26s.1.6.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [sase-26s.1.7](sase-26s.1.7.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26s.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.1.4.md) | [sase-26s.1.4](sase-26s.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f442d7d`](https://github.com/sase-org/sase/commit/f442d7d8fda1a7d414827cb2f480c19176611602) | docs(perf): add macOS idle-host measurement recipe and MacBook baseline | [sase-26s.1.4](sase-26s.1.4.md) | 2026-12-28 22:04:41 EST |
