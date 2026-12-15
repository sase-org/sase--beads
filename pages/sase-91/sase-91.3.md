# Bead: sase-91.3 — Per-item publication isolation, honest errors, and quarantine

[Bead Pages](../README.md) / [sase-91](README.md) / sase-91.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-91.3` · **Size:** medium
**Created:** 2026-07-24 19:42:03 EDT
**Plan:** [202607/agents\_sidecar\_publication\_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202607/agents_sidecar_publication_recovery.md)

## Description

'Phase 3: Per-item publication isolation, honest errors, and quarantine' section: stop head-of-line blocking in the outbox drain, record per-item errors instead of broadcasting one error to every item, and quarantine repeatedly failing items.

## Notes

[2026-07-25T01:07:45Z · bryanbugyi34@gmail.com] COMMIT: c2fa0149b

[2026-07-30T22:15:21Z · bryanbugyi34@gmail.com] [2026-07-25T01:04:06Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented per-request outbox drain isolation and attributable errors; successful requests are acknowledged independently while failed requests remain queued. Added schema-v2 quarantine state with v1 backlog migration, configurable SASE_AGENTS_PUBLICATION_MAX_ATTEMPTS threshold, status/CLI diagnostics, and manual retry via sase agent sync --retry-quarantined. Added mixed-queue, quarantine, all-quarantined idempotence, status, CLI, and schema migration tests. Focused suite: 30 passed; Ruff and targeted mypy passed. Required just check reached 21,571 passed / 7 skipped with only 6 unrelated PNG golden mismatches caused by decorative Rich terminal-window dots, confirmed by serial rerun.

[2026-07-30T22:15:24Z · bryanbugyi34@gmail.com] [2026-07-25T01:05:02Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: fc9ee46e0

## Dependencies

- **Depends on:** [sase-91.2](sase-91.2.md) ✓ · ⧖ 2026-07-24
- **Blocks:** [sase-91.6](sase-91.6.md) ✓ · ⧖ 2026-07-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-91.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-91.3/README.md) | [sase-91.3](sase-91.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7bb485d`](https://github.com/sase-org/sase/commit/7bb485d33f966a4471cd67c59a20b0b4e6c0982e) | fix(agents): quarantine failing publication requests (sase-91.3) | [sase-91.3](sase-91.3.md) | 2026-07-24 21:07:50 EDT |
