# Bead: sase-26h.1.11 — Move both jobs to standing tasks

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.11

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.11` · **Size:** medium
**Created:** 2026-12-27 23:42:12 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

switch: after one full day of comparison with every difference explained, ask Bryan through one gate, create the six standing tasks, and move both jobs.

## Notes

[2026-12-30T20:38:10Z · sase-26h.1.11--1] PROPOSED FOLLOW-UP: Preload standing_launch/task_types before ThreadPoolExecutor ticks in lumberjack — on 2026-12-30 at 09:50 and 09:51 EST, refresh_docs crashed twice on Python 3.14.7 with _frozen_importlib._DeadlockError on sase.task_types._snapshot when worker threads lazily imported standing_launch -> standing_store -> bead_read_facade -> task_types.fields concurrently.

[2026-12-30T21:57:03Z · sase-26h.1.11--2] PROPOSED FOLLOW-UP: Corroborate sase-20b (stale ~/.cache/symvision/external-repos) — ToolRun 9b55b0190b2440dde823caea88c313b5 on master b71b8f12ca failed lint (symvision) on 8 sase-bob URI pragmas (observe, RunningBeadClaim, claim_bead_for_running_agent, BeadBindingError, BeadBindingConflictError, BindTurnBeadResult, bind_turn_bead, launch_proc_status) because sase/repos/linked/sase-bob was not opened in workspace #15; 'sase repo open sase-bob' cleared all 8 with no code change, forcing a second full check run.

## Dependencies

- **Depends on:** [sase-26h.1.10](sase-26h.1.10.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.12](sase-26h.1.12.md) ◐ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.13](sase-26h.1.13.md) ◐ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.7](sase-26h.1.7.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.9](sase-26h.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.11](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.11.md) | [sase-26h.1.11](sase-26h.1.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0167cd6`](https://github.com/sase-org/sase/commit/0167cd6b7be861cf05665d95d2e0441fd7e37c8a) | fix(axe): judge only launched items for unstarted observe runs | [sase-26h.1.11](sase-26h.1.11.md) | 2026-12-30 18:07:44 EST |
| chezmoi | [`chezmoi@4bd3a55`](https://github.com/bbugyi200/dotfiles/commit/4bd3a55e2687bf0388d662f86fd397f8b2ae21e0) | feat(sase): switch toobig\_split and refresh\_docs to standing tasks | [sase-26h.1.11](sase-26h.1.11.md) | 2026-12-30 18:24:48 EST |
