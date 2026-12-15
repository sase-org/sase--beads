# Bead: sase-87.2 — The bead= kwarg on %wait

[Bead Pages](../README.md) / [sase-87](README.md) / sase-87.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-87.2` · **Size:** medium
**Created:** 2026-07-20 11:01:49 EDT
**Plan:** [202607/bead\_gated\_wait.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_gated_wait.md)

## Description

'The bead= kwarg on %wait' section: extend the %wait directive grammar with a repeatable bead=<bead_id> keyword collected alongside time=/runners=, expose AgentDirectives.wait_beads, keep bare-wait rewriting and templates ignoring bead-only occurrences, and round-trip the kwarg through directive editing.

## Notes

[2026-07-20T16:01:52Z · bryanbugyi34@gmail.com] COMMIT: de0a23484

## Dependencies

- **Blocks:** [sase-87.3](sase-87.3.md) ✓ · ⧖ 2026-07-20
- **Blocks:** [sase-87.4](sase-87.4.md) ✓ · ⧖ 2026-07-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-87.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-87.2.md) | [sase-87.2](sase-87.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e6c865e`](https://github.com/sase-org/sase/commit/e6c865e9ab838696545d21e6509a7eb5b7d612bd) | feat(xprompt): support bead waits (sase-87.2) | [sase-87.2](sase-87.2.md) | 2026-07-20 12:01:57 EDT |
