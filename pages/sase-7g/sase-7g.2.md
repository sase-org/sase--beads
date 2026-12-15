# Bead: sase-7g.2 — Add the clan= kwarg to %id

[Bead Pages](../README.md) / [sase-7g](README.md) / sase-7g.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7g.2`
**Created:** 2026-07-19 12:05:02 EDT
**Plan:** [202607/id\_directive\_clan\_kwarg.md](https://github.com/sase-org/sase--plans/blob/main/202607/id_directive_clan_kwarg.md)

## Description

'Phase 2: Add the clan= kwarg to %id' section: parse %id(<id>, clan=<clan>), derive the <clan>.<id> agent name, add the clan-membership flags to PromptDirectives, and enforce the new directive-combination validation errors.

## Notes

[2026-07-19T17:50:14Z · bryanbugyi34@gmail.com] COMMIT: 453d6833c

[2026-07-30T22:08:06Z · bryanbugyi34@gmail.com] [2026-07-19T17:48:26Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented %id(<id>, clan=<clan>) parsing, derived clan-scoped names and template metadata, force-reuse handling, PromptDirectives/StaticClanDirective declaration flags, prompt-local validation, launch preflight/name validation, runner metadata defense, completion, docs, and focused coverage. 132 focused tests pass. just check formatting and all lint/validation gates pass; the full suite reached 19,303 passes, with four parallel flakes passing serially and two unrelated baseline failures remaining (stale git-lock helper patch and 107-pixel clan-panel renderer drift).

## Dependencies

- **Depends on:** [sase-7g.1](sase-7g.1.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7g.3](sase-7g.3.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7g.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7g.2/README.md) | [sase-7g.2](sase-7g.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`985b1c0`](https://github.com/sase-org/sase/commit/985b1c0d1dbd20c91d473b5d19283bb56c28cfbe) | feat: support clan-scoped agent IDs (sase-7g.2) | [sase-7g.2](sase-7g.2.md) | 2026-07-19 13:50:21 EDT |
