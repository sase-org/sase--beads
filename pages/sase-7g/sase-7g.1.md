# Bead: sase-7g.1 — Rename %name\|%n to %id\|%i everywhere

[Bead Pages](../README.md) / [sase-7g](README.md) / sase-7g.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7g.1`
**Created:** 2026-07-19 12:05:00 EDT
**Plan:** [202607/id\_directive\_clan\_kwarg.md](https://github.com/sase-org/sase--plans/blob/main/202607/id_directive_clan_kwarg.md)

## Description

'Phase 1: Rename %name|%n to %id|%i' section: swap the canonical directive tables to id/i, add targeted migration errors for the old spellings, and update every consumer, emitter, completion surface, bundled template, doc, and test.

## Notes

[2026-07-19T16:52:18Z · bryanbugyi34@gmail.com] COMMIT: 6a07f1120

[2026-07-30T22:08:02Z · bryanbugyi34@gmail.com] [2026-07-19T16:50:53Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Renamed the prompt directive from %name|%n to %id|%i across canonical tables, parsing, emitters, completions, generated skill sources, docs, demos, and tests. Added targeted migration errors plus stored-history/strip compatibility for legacy prompts, and a temporary Python facade bridge for the older linked Rust repeat planner. Deployed regenerated provider skills. Verification: SASE validation and all static checks pass; focused migration/repeat/mobile coverage passes; full exact suite passes with 19,246 passed and 7 skipped.

## Dependencies

- **Blocks:** [sase-7g.2](sase-7g.2.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7g.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7g.1/README.md) | [sase-7g.1](sase-7g.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f628154`](https://github.com/sase-org/sase/commit/f628154527eac7e14d48f1732a00f61176f16843) | feat!: rename the agent directive to %id (sase-7g.1) | [sase-7g.1](sase-7g.1.md) | 2026-07-19 12:52:22 EDT |
