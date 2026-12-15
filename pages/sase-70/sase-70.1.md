# Bead: sase-70.1 — Commit-time ChangeSpec attribution

[Bead Pages](../README.md) / [sase-70](README.md) / sase-70.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-70.1`
**Created:** 2026-07-18 22:19:31 EDT
**Plan:** [202607/statistics\_project\_changespec\_views.md](https://github.com/sase-org/sase--plans/blob/main/202607/statistics_project_changespec_views.md)

## Description

'Commit-time ChangeSpec attribution' section: propagate per-commit ChangeSpec names from commit_results.json into done.step_output.meta_commits[] and agent_meta.json's commit_changespec_name so which-spec-an-agent-committed-to reaches the durable artifact index, with regression tests.

## Notes

[2026-07-19T02:39:09Z · bryanbugyi34@gmail.com] COMMIT: 69c4872d7

[2026-07-30T22:06:07Z · bryanbugyi34@gmail.com] [2026-07-19T02:37:41Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented commit_results ChangeSpec projection and primary-workspace agent_meta commit_changespec_name persistence with linked/external-repo and no-op rewrite safeguards. Regression coverage passes (45 focused tests); full lint/validation passes, and the sole unrelated parallel TUI timing failure passes serially.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-70.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-70.1/README.md) | [sase-70.1](sase-70.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8f6d3a2`](https://github.com/sase-org/sase/commit/8f6d3a2d4c410815ef79059442315b2322751a75) | fix: preserve commit ChangeSpec attribution (sase-70.1) | [sase-70.1](sase-70.1.md) | 2026-07-18 22:39:13 EDT |
