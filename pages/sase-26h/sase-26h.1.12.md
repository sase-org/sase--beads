# Bead: sase-26h.1.12 — Keep bob-cli's daily release landing

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.12` · **Size:** medium
**Created:** 2026-12-27 23:42:13 EST · **Closed:** 2026-12-31 07:42:53 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

bob-release: add a check that notices when bob-cli's daily release stops landing, and a standing task whose runs Bryan reviews in Obsidian.

## Notes

[2026-12-31T12:33:49Z · sase-26h.1.12] Built bugyi_chop_release_watch (bugyi-chops) and its athena job run_every/release_watch[bob-cli] (chezmoi: standing release, review each, every 3h). Replay of the real release.yml attempts since v0.10.0: Dec 16 (failed slot, then a good release) no finding; Dec 17 none; Dec 18-30 one finding, first seen after run 50321339395. Live dry run on 2026-12-31: one finding, 28 attempts, 391 waiting commits, one proposal; the result passes validate_chop_result, and in a sase block the recipe adds no macro or directive. A paused train gives no finding. A done repair on the standing task gives check_error until a completed attempt started after it closed. bugyi-chops just check: 201 passed. Still open: Bryan's gate (install on athena, create the standing task) and the first live run.

[2026-12-31T12:42:36Z · sase-26h.1.12--1] Live evidence. Bryan approved the gate at 07:38 EST on 2026-12-31; athena installed sase 9da5c0c0bb, bugyi-chops d74a84d, chezmoi 74e9f8dd. Standing task: bob-cli-1bi. Replay of the real release.yml attempts: Dec 16 no finding, Dec 17 none, Dec 18-30 one finding. First scheduled run: run_every/release_watch[bob-cli] run 20261231T074107_315237, exit 0, no error, findings=1 proposals=1 attempts=28 waiting_commits=391. Its status is 'skipped' because the scheduler launches no agent for a reviewed run; its reason is 'bob-cli-1bi: asked for a run that you review: bob.md#^sase-f0a87dbdefc6'. bob agents requests lists exactly one request, that task: 'Repair bob-cli's daily release', #agent, ready, eligible, with #for(bob-cli-1bi, keep=true). Not yet seen live: the next 3h run holding back a second task, and the repair agent's start.

[2026-12-31T12:42:53Z · sase-26h.1.12--1] First scheduled run 20261231T074107_315237 reported one finding and made exactly one review task (bob.md#^sase-f0a87dbdefc6) for standing task bob-cli-1bi. Replay: Dec 16 and 17 no finding, Dec 18-30 one. No epic symbols left.

## Dependencies

- **Depends on:** [sase-26h.1.11](sase-26h.1.11.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.9](sase-26h.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.12.md) | [sase-26h.1.12](sase-26h.1.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@74e9f8d`](https://github.com/bbugyi200/dotfiles/commit/74e9f8ddd3e3323ee7e2cafff0895fcaf78b78b4) | feat(sase): watch bob-cli's daily release on athena | [sase-26h.1.12](sase-26h.1.12.md) | 2026-12-31 07:34:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.12][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.12.md

<!-- sase:referenced-by:end -->
