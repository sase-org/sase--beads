# Bead: sase-7o.2 — Replace %tribe with the tribe= kwarg and add

[Bead Pages](../README.md) / [sase-7o](README.md) / sase-7o.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7o.2`
**Created:** 2026-07-19 15:41:47 EDT
**Plan:** [202607/id\_kwargs\_tribe\_family.md](https://github.com/sase-org/sase--plans/blob/main/202607/id_kwargs_tribe_family.md)

## Description

'Phase 2: Replace %tribe with the tribe= kwarg and add #tribe' section: remove %tribe|%t behind a migration error, parse %id(..., tribe=<t>) into the tag flow with an implicit auto id when the positional is omitted, migrate the TUI tag modal, retry rewrites, and axe chop emitter, ship the built-in #tribe xprompt, and update completion, docs, skill sources, and tests.

## Notes

[2026-07-19T21:31:49Z · bryanbugyi34@gmail.com] COMMIT: 3f41c7c81

[2026-07-30T22:09:05Z · bryanbugyi34@gmail.com] [2026-07-19T21:28:15Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented phase-2 tribe grammar migration, rewrite/emitter/TUI/completion/docs/skill-source updates, built-in #tribe, and regression coverage. Formatting and lint pass; focused tests pass; full-suite flakes pass in isolation. Provider-skill regeneration remains assigned to sase-7o.4.

[2026-07-30T22:09:08Z · bryanbugyi34@gmail.com] [2026-07-19T21:30:30Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 9093de7b0

## Dependencies

- **Depends on:** [sase-7o.1](sase-7o.1.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7o.3](sase-7o.3.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7o.4](sase-7o.4.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7o.5](sase-7o.5.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7o.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7o.2/README.md) | [sase-7o.2](sase-7o.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3f41c7c`](https://github.com/sase-org/sase/commit/3f41c7c81a9ae5da291717e3f16994775b6a86ba) | feat!: fold tribe assignment into id kwargs (sase-7o.2) | [sase-7o.2](sase-7o.2.md) | 2026-07-19 17:31:42 EDT |
