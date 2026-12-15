# Bead: sase-6d.9 — Cross-project migration and regression validation

[Bead Pages](../README.md) / [sase-6d](README.md) / sase-6d.9

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6d.9`
**Created:** 2026-07-16 12:38:27 EDT
**Plan:** [202607/canonical\_sase\_directories.md](https://github.com/sase-org/sase--plans/blob/main/202607/canonical_sase_directories.md)

## Description

Phase `end-to-end-validation` in approved epic plan `sase/repos/plans/202607/canonical_sase_directories.md`.

## Notes

[2026-07-16T20:33:01Z · bryanbugyi34@gmail.com] COMMIT: ca3660a75

[2026-07-30T21:59:51Z · bryanbugyi34@gmail.com] [2026-07-16T20:29:56Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Validated canonical-only, legacy-only, and collision behavior through the full SASE suite; ran just install/check, Rust core fmt/clippy/tests, all sase-nvim headless tests, actstat check, bob-cli all plus script checks, and chezmoi check. Verified idempotent init/config/xprompt/workflow/memory smokes in every enabled project and chezmoi, applied canonical home trees without changing global config, removed the empty legacy home xprompt directory, and confirmed byte-identical memory map assets. Fixed stale operational documentation and canonicalized save/browser fixtures plus four reviewed PNG goldens. Intentional legacy matches remain only for the 0.10 read-compatibility window, migration guidance/tests, historical provenance, relative memory-read arguments, and package/plugin/global paths; all writers remain canonical.

## Dependencies

- **Depends on:** [sase-6d.8](sase-6d.8.md) ✓ · ⧖ 2026-07-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6d.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.9/README.md) | [sase-6d.9](sase-6d.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1a39e38`](https://github.com/sase-org/sase/commit/1a39e3872aa5e2aae02105453b7016d97d4c98f0) | docs: finish canonical SASE path cleanup (sase-6d.9) | [sase-6d.9](sase-6d.9.md) | 2026-07-16 16:33:07 EDT |
