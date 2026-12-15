# Bead: sase-6d.4 — Rust catalog and editor integration alignment

[Bead Pages](../README.md) / [sase-6d](README.md) / sase-6d.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6d.4`
**Created:** 2026-07-16 12:38:01 EDT
**Plan:** [202607/canonical\_sase\_directories.md](https://github.com/sase-org/sase--plans/blob/main/202607/canonical_sase_directories.md)

## Description

Phase `editor-and-core-integrations` in approved epic plan `sase/repos/plans/202607/canonical_sase_directories.md`.

## Notes

[2026-07-16T18:15:25Z · bryanbugyi34@gmail.com] COMMIT: b067003

[2026-07-30T21:58:50Z · bryanbugyi34@gmail.com] [2026-07-16T18:12:39Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented Phase 4 alignment across sase-core and sase-nvim. Rust catalog now consumes the shared canonical layout for project/workspace xprompts and project config, keeps ordered legacy read fallbacks, reports canonical/legacy config collisions, includes canonical cross-project file prompts, removes obsolete memory-backed xprompt discovery for Python parity, and emits canonical editor/gateway metadata paths. Neovim now applies schemas to sase/sase.yml and sase/xprompts/**/*.{yml,yaml}, retains documented legacy globs, and covers canonical Markdown attachment, alternate editing, definition, snippet, and placeholder fixtures. Audited sase-github (valid unchanged ~/.config/sase/sase.yml and package xprompt references) and sase-telegram (API/command references only); no edits needed. Validation: cargo test --workspace; cargo clippy --workspace --all-targets -- -D warnings; cargo fmt --all -- --check; all sase-nvim Lua tests plus definition/snippet/placeholder/VCS LSP smoke tests.

[2026-07-30T21:58:54Z · bryanbugyi34@gmail.com] [2026-07-16T18:14:42Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: bf9bd72

## Dependencies

- **Depends on:** [sase-6d.2](sase-6d.2.md) ✓ · ⧖ 2026-07-16
- **Depends on:** [sase-6d.3](sase-6d.3.md) ✓ · ⧖ 2026-07-16
- **Blocks:** [sase-6d.7](sase-6d.7.md) ✓ · ⧖ 2026-07-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6d.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.4/README.md) | [sase-6d.4](sase-6d.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@287fc8a`](https://github.com/sase-org/sase-core/commit/287fc8a64d09fc67376210dd18c8e5dfcfb6dfba) | feat: align catalog with canonical SASE paths (sase-6d.4) | [sase-6d.4](sase-6d.4.md) | 2026-07-16 14:14:49 EDT |
