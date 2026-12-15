# Bead: sase-8v.5 — Transactional import, v1 migration, and family revival

[Bead Pages](../README.md) / [sase-8v](README.md) / sase-8v.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8v.5` · **Size:** large
**Created:** 2026-07-23 12:59:12 EDT · **Closed:** 2026-07-24 15:50:02 EDT
**Plan:** [202607/global\_agent\_hoods.md](https://github.com/sase-org/sase--plans/blob/main/202607/global_agent_hoods.md)

## Description

Validate and import hood snapshots as recoverable batches, rewrite all run relationships, preserve conditional local naming, support legacy v1 safely, and expose synced families directly to the R revival flow.

## Notes

[2026-07-24T19:54:44Z · bryanbugyi34@gmail.com] COMMIT: 2409ed2e3

[2026-07-30T22:13:37Z · bryanbugyi34@gmail.com] [2026-07-24T19:49:58Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented strict immutable v2 hood-package validation with per-owner quarantine; transactional staged import journals with prepared rollback, applying/finalizing recovery, and loader visibility gated on completion; one-save batch registry claims plus Rust relationship rewrites; stable saved-family revival groups with source identity/digest/order and restart metadata; optional restart-payload publication; and conservative proof-based v1 same-machine migration. Added focused import, recovery, idempotence, refresh, registry, v1, rendering, and audit coverage. Validation passed with SASE_PYTEST_WORKERS=4 just check; linked sase-core cargo test --workspace and cargo fmt --all -- --check passed.

[2026-07-30T22:13:41Z · bryanbugyi34@gmail.com] [2026-07-24T19:51:35Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 17b36ba

[2026-07-30T22:13:44Z · bryanbugyi34@gmail.com] [2026-07-24T19:52:31Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 8b2e38a19

## Dependencies

- **Blocks:** [sase-8v.10](sase-8v.10.md) ✓ · ⧖ 2026-07-23
- **Depends on:** [sase-8v.4](sase-8v.4.md) ✓ · ⧖ 2026-07-23
- **Blocks:** [sase-8v.7](sase-8v.7.md) ✓ · ⧖ 2026-07-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8v.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.5.md) | [sase-8v.5](sase-8v.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@17b36ba`](https://github.com/sase-org/sase-core/commit/17b36baecd8f5b9351c6915d23f432f75af1b0ba) | feat: support transaction-gated imported agent families (sase-8v.5) | [sase-8v.5](sase-8v.5.md) | 2026-07-24 15:51:34 EDT |
| sase | [`2409ed2`](https://github.com/sase-org/sase/commit/2409ed2e37e454f712f44651534516d04517ef4f) | feat: import agent packages transactionally (sase-8v.5) | [sase-8v.5](sase-8v.5.md) | 2026-07-24 15:54:41 EDT |
