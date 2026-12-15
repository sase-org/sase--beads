# Bead: sase-7z.1 — Core plan schema for phase size and parent\_bead

[Bead Pages](../README.md) / [sase-7z](README.md) / sase-7z.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7z.1`
**Created:** 2026-07-19 21:09:32 EDT
**Plan:** [202607/epic\_phase\_sizes\_and\_child\_epics.md](https://github.com/sase-org/sase--plans/blob/main/202607/epic_phase_sizes_and_child_epics.md)

## Description

'Core plan schema: required phase size and managed parent_bead' section: extend sase-core's plan validator with a required per-phase size enum (authoring errors, launch-mode legacy downgrade) and a managed epic-level parent_bead field, updating schema specs, diagnostics, and Rust parity tests.

## Notes

[2026-07-20T01:23:09Z · bryanbugyi34@gmail.com] COMMIT: 9150852

[2026-07-30T22:10:45Z · bryanbugyi34@gmail.com] [2026-07-20T01:21:00Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented in sase-core: required small|medium|large phase size with phase-size-missing/phase-size-invalid diagnostics; launch validation mode defaults legacy missing sizes to small with a warning; optional epic-only type-checked parent_bead in normalized/schema payloads; additive Python binding mode and parity/schema/unit coverage. Verified with just rust-check.

## Dependencies

- **Blocks:** [sase-7z.3](sase-7z.3.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7z.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7z.1/README.md) | [sase-7z.1](sase-7z.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9150852`](https://github.com/sase-org/sase-core/commit/915085264240c7b8fc17e163769ac4146e827e02) | feat(plan): validate phase sizing and parent beads (sase-7z.1) | [sase-7z.1](sase-7z.1.md) | 2026-07-19 21:23:08 EDT |
