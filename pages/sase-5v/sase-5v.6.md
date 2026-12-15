# Bead: sase-5v.6 — Migrate sase to the published package

[Bead Pages](../README.md) / [sase-5v](README.md) / sase-5v.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-5v.6`
**Created:** 2026-07-12 19:22:00 EDT
**Plan:** [202607/basher\_extraction.md](https://github.com/sase-org/sase--plans/blob/main/202607/basher_extraction.md)

## Description

Work in a sase workspace; run just install first, migrate sase off the vendored bugyi.sh while preserving tools/pyscripts-260619, make only explicitly authorized memory/provider-shim edits, and verify with full just check against a clean baseline.

## Notes

[2026-07-13T10:51:19Z · bryanbugyi34@gmail.com] COMMIT: 3a6f38bcb

[2026-07-30T21:49:12Z · bryanbugyi34@gmail.com] [2026-07-13T10:49:19Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Removed the unused vendored lib/bugyi-260221.sh and its now-empty directory after confirming no source references; preserved tools/pyscripts-260619 unchanged and executable. just install passed. just check passed formatting and every lint stage, then stopped at the pre-existing init-memory freshness gate; a clean origin/master run reproduced the same memory/README.md failure. just test passed 16,776 tests with 7 skipped. tools/AGENTS.md and generated provider shims were intentionally left untouched because this conversation did not explicitly authorize protected memory/provider-shim edits. The closed symvision migration's noted commit was absent from origin/master, so its pyvision surface was not reintroduced or duplicated.

## Dependencies

- **Depends on:** [sase-5v.5](sase-5v.5.md) ✓ · ⧖ 2026-07-12
- **Blocks:** [sase-5v.7](sase-5v.7.md) ✓ · ⧖ 2026-07-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5v.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5v.6/README.md) | [sase-5v.6](sase-5v.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d643af6`](https://github.com/sase-org/sase/commit/d643af684dd90f11099195b33b27200d4eb91df8) | chore: remove unused vendored bugyi shell library (sase-5v.6) | [sase-5v.6](sase-5v.6.md) | 2026-07-13 06:51:24 EDT |
