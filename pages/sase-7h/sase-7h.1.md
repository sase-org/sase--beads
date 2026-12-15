# Bead: sase-7h.1 — Kind-aware agent catalog and LSP completion

[Bead Pages](../README.md) / [sase-7h](README.md) / sase-7h.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7h.1`
**Created:** 2026-07-19 12:50:49 EDT
**Plan:** [202607/agent\_group\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_group_completion.md)

## Description

'Kind-aware agent catalog and LSP completion' section: extend the editor helper agent catalog with family/clan/tribe entries and teach the Rust xprompt LSP to complete and render all four reference kinds for %wait arguments and agent-typed xprompt arguments.

## Notes

[2026-07-19T17:20:05Z · bryanbugyi34@gmail.com] COMMIT: 9d077b85e

[2026-07-30T22:08:13Z · bryanbugyi34@gmail.com] [2026-07-19T17:17:30Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented schema-v1 kind-aware agent, family, clan, and tribe catalog entries from one artifact snapshot; added Rust kind-aware wait/fork candidates, active-clause exclusion, async %wait helper routing, and distinct LSP rendering. Verification: focused Python tests pass; sase_core and sase_xprompt_lsp full tests pass; Rust Clippy passes; Python fmt/ruff/mypy/symvision/toobig pass. Full Python suite: 19258 passed, 7 skipped, with 3 unrelated existing failures (two update-command console wrapping assertions and one 107-pixel clan-panel PNG drift). just check also reaches SASE validation but is blocked by unrelated generated-skill drift in the external chezmoi setup.

[2026-07-30T22:08:16Z · bryanbugyi34@gmail.com] [2026-07-19T17:19:35Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 1c28bc2

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7h.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7h.1/README.md) | [sase-7h.1](sase-7h.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1c28bc2`](https://github.com/sase-org/sase-core/commit/1c28bc2ee2e6d3789ba3d91bbf74ea058d0b9742) | feat(editor): complete grouped agent references in the LSP (sase-7h.1) | [sase-7h.1](sase-7h.1.md) | 2026-07-19 13:19:35 EDT |
| sase | [`390a7f1`](https://github.com/sase-org/sase/commit/390a7f1ea528e2650375d8a9805396e1b2623658) | feat(editor): add kind-aware agent catalog entries (sase-7h.1) | [sase-7h.1](sase-7h.1.md) | 2026-07-19 13:20:12 EDT |
