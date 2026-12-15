# Bead: sase-6n.1 — Clan wire model and runtime aggregation in sase-core

[Bead Pages](../README.md) / [sase-6n](README.md) / sase-6n.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6n.1`
**Created:** 2026-07-17 17:34:45 EDT
**Plan:** [202607/agent\_clans\_families\_tribes.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_clans_families_tribes.md)

## Description

'Phase core-runtime' section: add the agent_clan wire field with legacy mapping and implement interval-union clan runtime (excluding human-wait) in sase_core plus Python facade mirrors.

## Notes

[2026-07-17T22:02:18Z · bryanbugyi34@gmail.com] COMMIT: cfc517ace

[2026-07-30T22:02:40Z · bryanbugyi34@gmail.com] [2026-07-17T21:59:15Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented agent_clan wire/index projection with legacy parallel-family mapping, Rust interval-union runtime aggregation with human-wait exclusion, PyO3/Python facades, schema bumps, and parity/unit coverage. Verified with just rust-check and just check.

[2026-07-30T22:02:43Z · bryanbugyi34@gmail.com] [2026-07-17T22:01:31Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 738aca7

## Dependencies

- **Blocks:** [sase-6n.2](sase-6n.2.md) ✓ · ⧖ 2026-07-17
- **Blocks:** [sase-6n.6](sase-6n.6.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6n.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.1/README.md) | [sase-6n.1](sase-6n.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b317a43`](https://github.com/sase-org/sase-core/commit/b317a431d6c4e24bb76917a4b51aec5a7501ef74) | feat(runtime): aggregate clan wall-clock runtime (sase-6n.1) | [sase-6n.1](sase-6n.1.md) | 2026-07-17 18:01:35 EDT |
| sase | [`35c44d8`](https://github.com/sase-org/sase/commit/35c44d8221717b7c70c9e1552402f2d51901f33c) | feat(runtime): expose clan wall-clock aggregation (sase-6n.1) | [sase-6n.1](sase-6n.1.md) | 2026-07-17 18:02:23 EDT |
