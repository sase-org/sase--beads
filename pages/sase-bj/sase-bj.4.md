# Bead: sase-bj.4 — Document the gate and guard against type-list drift

[Bead Pages](../README.md) / [sase-bj](README.md) / sase-bj.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bj.4` · **Size:** small
**Created:** 2026-07-31 07:14:21 EDT · **Closed:** 2026-07-31 09:20:47 EDT
**Plan:** [202607/conventional\_commit\_subject\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202607/conventional_commit_subject_gate.md)

## Description

docs_and_guidance: document the new configuration and the rejection behavior, mention the gate in the git commit skill, and add a regression test that keeps the repo's PR-title CI type list compatible with the validator defaults.

## Notes

[2026-07-31T13:19:56Z · sase-bj.4] PROPOSED FOLLOW-UP: `just check` fails at `sase validate` on clean master — plan links validate reports 202607/conventional_commit_subject_gate.md is missing its `prompt` link to 202607/prompts/conventional_commit_subject_gate.md (and the reverse-link error). Pre-existing, blocks every agent in this repo.

[2026-07-31T13:20:11Z · sase-bj.4] PROPOSED FOLLOW-UP: pre-existing test failures on clean master — tests/test_xprompt_model_completion.py::test_model_completion_catalog_reflects_real_builtin_model_metadata plus 53 ACE PNG visual snapshot failures (54 failed at baseline via `just test-visual`).

[2026-07-31T13:20:21Z · sase-bj.4] PROPOSED FOLLOW-UP: the chezmoi-deployed sase_git_commit SKILL.md is stale relative to src/sase/xprompts/skills/ on clean master (`sase skill init --check` reports +9 -6 for all 5 providers, unrelated to this epic). Someone should land/deploy from a clean tree.

[2026-07-31T13:20:47Z · sase-bj.4] Documented commit.message in docs/configuration.md (new #### subsection + settings table, exempt prefixes, allowed_types-replaces-default, updated Source: line); documented the subject gate in docs/commit_workflows.md (added to the CommitWorkflow stage diagram before bead association, prose on ordering/reason=invalid_message/-M preservation, and the use_project_pr_prefix interaction); added the mandatory-tag note to src/sase/xprompts/skills/sase_git_commit.md step 2 and verified it renders for all 5 providers via .venv/bin/sase skill init --diff (deploy deferred until the change lands, per generated_skills). Added tests/test_pr_title_type_drift.py asserting every type in .github/workflows/pr-title.yml's allowed_types is a subset of default_commit_subject_types(), with a message naming the drifted type and both files to update; verified it fails as intended by injecting 'feet'. Also removed the now-stale --epic-symbol entries for closed bead sase-bj.3 from the Justfile and made CommitSubject/CommitMessagePolicy private (_-prefixed, matching commit_footer_facade) so symvision passes without a whitelist. just check: all fmt/lint stages green; just test shows only pre-existing failures (1 xprompt model-completion + 53 visual snapshots; 54 fail at baseline too). SASE validation's two failures (stale skill deploy, plan prompt-link) also reproduce on clean master — recorded as PROPOSED FOLLOW-UPs.

## Dependencies

- **Depends on:** [sase-bj.3](sase-bj.3.md) ✓ · ⧖ 2026-07-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bj.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bj.4/README.md) | [sase-bj.4](sase-bj.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2f565d0`](https://github.com/sase-org/sase/commit/2f565d0be3ba54489a50982aab93964990ec1df0) | docs(commit): document the conventional subject gate | [sase-bj.4](sase-bj.4.md) | 2026-07-31 09:22:37 EDT |
