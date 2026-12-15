# Bead: sase-6g.1 — %family directive grammar, parsing, and validation

[Bead Pages](../README.md) / [sase-6g](README.md) / sase-6g.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6g.1`
**Created:** 2026-07-16 18:56:29 EDT
**Plan:** [202607/xprompt\_agent\_families.md](https://github.com/sase-org/sase--plans/blob/main/202607/xprompt_agent_families.md)

## Description

Phase `directive` in approved epic plan `sase/repos/plans/202607/xprompt_agent_families.md`.

## Notes

[2026-07-16T23:19:39Z · bryanbugyi34@gmail.com] COMMIT: e24fd654f

[2026-07-30T22:00:55Z · bryanbugyi34@gmail.com] [2026-07-16T23:15:33Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented %family/%f parsing and stripping with family_target/family_role metadata, member-role defaulting, role/duplicate/empty-target validation, %n(parent,suffix) conflict rejection, shared completion/highlighting support, and focused tests. Full just check passes.

[2026-07-30T22:00:59Z · bryanbugyi34@gmail.com] [2026-07-16T23:18:54Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 135748b48

## Dependencies

- **Blocks:** [sase-6g.3](sase-6g.3.md) ✓ · ⧖ 2026-07-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6g.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6g.1/README.md) | [sase-6g.1](sase-6g.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e24fd65`](https://github.com/sase-org/sase/commit/e24fd654f3f227999c3b0005ce06e5d0c2783c5c) | feat(xprompt): parse family directives (sase-6g.1) | [sase-6g.1](sase-6g.1.md) | 2026-07-16 19:19:34 EDT |
