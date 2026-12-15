# Bead: sase-6d.3 — Memory and agent-document runtime migration

[Bead Pages](../README.md) / [sase-6d](README.md) / sase-6d.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6d.3`
**Created:** 2026-07-16 12:37:54 EDT
**Plan:** [202607/canonical\_sase\_directories.md](https://github.com/sase-org/sase--plans/blob/main/202607/canonical_sase_directories.md)

## Description

Phase `memory-amd-runtime` in approved epic plan `sase/repos/plans/202607/canonical_sase_directories.md`.

## Notes

[2026-07-16T17:44:35Z · bryanbugyi34@gmail.com] COMMIT: 41fed03cc

[2026-07-30T21:58:47Z · bryanbugyi34@gmail.com] [2026-07-16T17:41:09Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the memory and agent-document runtime migration to canonical sase/memory paths with legacy read compatibility, collision handling, safe init migration, canonical AMD references, proposal/read/inventory updates, dirty-path and opt-in integration, and migration coverage. Verification: just fmt passed; all just check format/lint/mypy/pyscripts/symvision/toobig stages passed; SASE plan-links validation passed; committed-plan validation passed; just test passed (17678 passed, 7 skipped). The remaining init --check drift is the expected physical 42-file project/home migration assigned to dependent migration beads, not this runtime bead.

## Dependencies

- **Depends on:** [sase-6d.1](sase-6d.1.md) ✓ · ⧖ 2026-07-16
- **Blocks:** [sase-6d.4](sase-6d.4.md) ✓ · ⧖ 2026-07-16
- **Blocks:** [sase-6d.5](sase-6d.5.md) ✓ · ⧖ 2026-07-16
- **Blocks:** [sase-6d.6](sase-6d.6.md) ✓ · ⧖ 2026-07-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6d.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.3/README.md) | [sase-6d.3](sase-6d.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`21dfb11`](https://github.com/sase-org/sase/commit/21dfb110a47f7e45cbff8199d58b3e9e32c3745a) | feat(memory): migrate runtime to canonical sase paths (sase-6d.3) | [sase-6d.3](sase-6d.3.md) | 2026-07-16 13:44:50 EDT |
