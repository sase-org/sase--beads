# Bead: sase-bj.3 — Reject invalid subjects in CommitWorkflow

[Bead Pages](../README.md) / [sase-bj](README.md) / sase-bj.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bj.3` · **Size:** medium
**Created:** 2026-07-31 07:14:17 EDT · **Closed:** 2026-07-31 08:40:41 EDT
**Plan:** [202607/conventional\_commit\_subject\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202607/conventional_commit_subject_gate.md)

## Description

commit_enforcement: gate `CommitWorkflow.run()` on the subject policy before any side effect runs, render the actionable rejection message, record the telemetry reason, and update the existing tests that commit with non-conventional messages.

## Notes

[2026-07-31T12:26:08Z · sase-bj.3] PROPOSED FOLLOW-UP: Repair the conventional-commit epic plan/prompt reciprocal link — `sase validate` reports missing `prompt` links between 202607/conventional_commit_subject_gate.md and 202607/prompts/conventional_commit_subject_gate.md, blocking `just check` after all lint stages pass.

[2026-07-31T12:33:56Z · sase-bj.3] PROPOSED FOLLOW-UP: Refresh config-center PNG visual snapshots for the new commit.message defaults — the full suite reports the config-center snapshot family changed after phase 2 added the default configuration block.

[2026-07-31T12:34:18Z · sase-bj.3] PROPOSED FOLLOW-UP: Reconcile Codex provider-label casing in model completion metadata/test — test_model_completion_catalog_reflects_real_builtin_model_metadata expects "Codex (gpt53spark)" but current catalog renders "codex (gpt53spark)".

[2026-07-31T12:40:41Z · sase-bj.3] Implemented the early Conventional Commit subject gate before cwd lookup and all mutable workflow steps; verified invalid_message telemetry, zero side-effect/provider calls on rejection, pass-through for all three methods, opt-out/exemption behavior, and empty-message rejection. Focused workflow coverage passed (63 tests), broad non-visual suite passed (24,384 passed, 7 skipped), git diff --check passed, all just check format/lint stages including Symvision passed, and real CLI smoke tests confirmed rejection output plus -M preservation/retry guidance. The remaining SASE plan-link validation, config-center PNG snapshot drift, and unrelated Codex label mismatch are recorded as PROPOSED FOLLOW-UP notes.

[2026-07-31T12:41:04Z · sase-bj.3] Implemented the early Conventional Commit subject gate before cwd lookup and all mutable workflow steps; verified invalid_message telemetry, zero side-effect/provider calls on rejection, pass-through for all three methods, opt-out/exemption behavior, and empty-message rejection. Focused workflow coverage passed (63 tests), broad non-visual suite passed (24,384 passed, 7 skipped), git diff --check passed, all just check format/lint stages including Symvision passed, and real CLI smoke tests confirmed rejection output plus -M preservation/retry guidance. The remaining SASE plan-link validation, config-center PNG snapshot drift, and unrelated Codex label mismatch are recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [sase-bj.2](sase-bj.2.md) ✓ · ⧖ 2026-07-31
- **Blocks:** [sase-bj.4](sase-bj.4.md) ✓ · ⧖ 2026-07-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bj.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bj.3/README.md) | [sase-bj.3](sase-bj.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8472192`](https://github.com/sase-org/sase/commit/84721922edb8209904588698dc3068b09e6a3109) | feat(commit)!: reject invalid conventional subjects | [sase-bj.3](sase-bj.3.md) | 2026-07-31 08:42:45 EDT |
