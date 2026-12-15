# Bead: sase-8v.1 — Rust owner identity and relationship domain

[Bead Pages](../README.md) / [sase-8v](README.md) / sase-8v.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `athena.sase-8v.1` · **Size:** large
**Created:** 2026-07-23 12:58:59 EDT
**Plan:** [202607/global\_agent\_hoods.md](https://github.com/sase-org/sase--plans/blob/main/202607/global_agent_hoods.md)

## Description

Define explicit username/machine ownership, global/local name transforms, hood/family classification, and portable relationship validation/rewrite in sase-core and its Python bindings.

## Notes

[2026-07-23T18:07:26Z · bryanbugyi34@gmail.com] COMMIT: 8ba83e074

[2026-07-30T22:13:24Z · bryanbugyi34@gmail.com] [2026-07-23T18:05:08Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the explicit owner-aware Rust identity and relationship domain, v2 batch validation and destination rewrite, typed pyo3 bindings, and the thin Python facade. Added Rust binding/domain tests plus Python delegation and integration coverage. Validation passed: just install, rust fmt, clippy, full Rust workspace tests, focused Python tests, required-binding audit, and full just check.

[2026-07-30T22:13:27Z · bryanbugyi34@gmail.com] [2026-07-23T18:06:55Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: d54a56f

## Dependencies

- **Blocks:** [sase-8v.2](sase-8v.2.md) ✓ · ⧖ 2026-07-23
- **Blocks:** [sase-8v.3](sase-8v.3.md) ✓ · ⧖ 2026-07-23
- **Blocks:** [sase-8v.4](sase-8v.4.md) ✓ · ⧖ 2026-07-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8v.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.1.md) | [sase-8v.1](sase-8v.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d54a56f`](https://github.com/sase-org/sase-core/commit/d54a56fe185ed0b0a882e857781e4e4c836742b5) | feat(identity): add owner-aware relationship domain (sase-8v.1) | [sase-8v.1](sase-8v.1.md) | 2026-07-23 14:06:54 EDT |
| sase | [`de816e0`](https://github.com/sase-org/sase/commit/de816e064b19a40f4490f4aa1407e0e8093de614) | feat(identity): expose owner-aware agent facade (sase-8v.1) | [sase-8v.1](sase-8v.1.md) | 2026-07-23 14:07:30 EDT |
