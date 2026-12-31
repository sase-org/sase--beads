# Bead: sase-26h.1.12 — Keep bob-cli's daily release landing

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.12

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.12` · **Size:** medium
**Created:** 2026-12-27 23:42:13 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

bob-release: add a check that notices when bob-cli's daily release stops landing, and a standing task whose runs Bryan reviews in Obsidian.

## Notes

[2026-12-31T12:33:49Z · sase-26h.1.12] Built bugyi_chop_release_watch (bugyi-chops) and its athena job run_every/release_watch[bob-cli] (chezmoi: standing release, review each, every 3h). Replay of the real release.yml attempts since v0.10.0: Dec 16 (failed slot, then a good release) no finding; Dec 17 none; Dec 18-30 one finding, first seen after run 50321339395. Live dry run on 2026-12-31: one finding, 28 attempts, 391 waiting commits, one proposal; the result passes validate_chop_result, and in a sase block the recipe adds no macro or directive. A paused train gives no finding. A done repair on the standing task gives check_error until a completed attempt started after it closed. bugyi-chops just check: 201 passed. Still open: Bryan's gate (install on athena, create the standing task) and the first live run.

## Dependencies

- **Depends on:** [sase-26h.1.11](sase-26h.1.11.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.9](sase-26h.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.12](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.12/README.md) | [sase-26h.1.12](sase-26h.1.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@74e9f8d`](https://github.com/bbugyi200/dotfiles/commit/74e9f8ddd3e3323ee7e2cafff0895fcaf78b78b4) | feat(sase): watch bob-cli's daily release on athena | [sase-26h.1.12](sase-26h.1.12.md) | 2026-12-31 07:34:43 EST |
