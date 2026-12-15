# Bead: sase-ba.6 — Documentation, skill, and configuration reference

[Bead Pages](../README.md) / [sase-ba](README.md) / sase-ba.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-ba.6` · **Size:** small
**Created:** 2026-07-30 10:41:26 EDT · **Closed:** 2026-07-30 16:09:09 EDT
**Plan:** [202607/artifact\_store\_lifecycle.md](https://github.com/sase-org/sase--plans/blob/main/202607/artifact_store_lifecycle.md)

## Description

docs-and-skill: document the store lifecycle, the new subcommands, the trash contract, and the retention block across the CLI, configuration, and artifact docs, and refresh the `sase_artifact_file` skill source and its deployed copy.

## Notes

[2026-07-30T20:09:09Z · sase-ba.6] docs-and-skill phase complete. docs/cli.md: retargeted the prune/reclaim/stats/trash rows at a new Store Lifecycle anchor (the old #artifact-consumption-ledger anchor did not exist) and added prose for the staged report -> dry-run -> trash contract. docs/configuration.md: documented the artifacts.retention block (yaml + field table with types/defaults/minimums), its fail-open reads, the finalization summary/skip lines, and how the same values drive prune/stats/trash purge; cross-linked artifacts.capture to the lifecycle section; expanded the sase artifact flag table with per-subcommand trash list/purge/restore rows, added the missing create -b/--bead flag, and added a trash-layout paragraph. docs/agent_images.md: new Store Lifecycle section covering the stage table, the six-rule protection contract, stats, the reclaim workflow including why a reclaimed row's id changes and a reason-by-reason table for unresolved rows (verified against _ineligible_reason/_resolve_candidate), prune, the trash layout and grace period, and opt-in enforcement. Skill source src/sase/xprompts/skills/sase_artifact_file.md: new Retention section telling agents that declared artifacts are permanent, automatic captures are not, that a file: ref persisted in a bead/plan/ChangeSpec or consumed via @file: is thereby protected, that reclaim changes ids, and not to run --apply/purge unasked. Parser: sharpened prune -b/--before (DATE grammar) and trash purge (irreversibility + grace-period source) help. Verified: just fmt, just check green through lint (ruff/mypy/keep-sorted/symvision/toobig/changelog/markdown) and just test 24496 passed / 7 skipped. Every doc claim was checked against the implementation (prune -g defaults to artifacts.retention.keep_per_label but -b has no config default; reclaim -d defaults to 100; only reclaim --apply prints the disk-not-freed warning). NOT DONE and blocking one check: sase init skills --check still reports the 5 provider SKILL.md files as needing overwrite. Per the generated_skills memory a chezmoi deploy is refused from a dirty/unlanded tree, so the deploy must run as 'sase skill init --force' after this commit lands on master.

## Dependencies

- **Depends on:** [sase-ba.4](sase-ba.4.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-ba.5](sase-ba.5.md) ✓ · ⧖ 2026-07-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ba.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ba.6/README.md) | [sase-ba.6](sase-ba.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`38e3b72`](https://github.com/sase-org/sase/commit/38e3b725a75b9bc16d888cfeedc0b96c6fd21b59) | docs(artifact): document the artifact store lifecycle | [sase-ba.6](sase-ba.6.md) | 2026-07-30 16:10:11 EDT |
