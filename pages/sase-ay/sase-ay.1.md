# Bead: sase-ay.1 — Shared \`@\` reference menu core

[Bead Pages](../README.md) / [sase-ay](README.md) / sase-ay.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-ay.1` · **Size:** medium
**Created:** 2026-07-29 18:23:36 EDT · **Closed:** 2026-07-29 18:43:39 EDT
**Plan:** [202607/at\_reference\_completion\_menu.md](https://github.com/sase-org/sase--plans/blob/main/202607/at_reference_completion_menu.md)

## Description

core: add the `sase_core::editor::at_reference` module — cursor context detection that accepts a bare `@` and path-shaped tokens, plus a pure I/O-free grouped menu builder whose inventory is supplied by the caller.

## Notes

[2026-07-29T22:43:39Z · sase-ay.1] Implemented the pure sase_core::editor::at_reference context/menu core, public exports, and legacy adapters. Verified with focused at-reference/artifact tests, strict sase_core Clippy, and full just rust-check (fmt, workspace Clippy -D warnings, all workspace/unit/integration/doc tests; 1,042 sase_core unit tests passed).

[2026-07-29T22:55:32Z · sase-ay.1] Reverified after finalizer checkout refresh with cargo fmt, strict sase_core Clippy, all 1,043 sase_core unit tests, and full just rust-check across the Rust workspace, integration suites, bindings, gateway, LSP, and doc tests.

## Dependencies

- **Blocks:** [sase-ay.2](sase-ay.2.md) ✓ · ⧖ 2026-07-29
- **Blocks:** [sase-ay.3](sase-ay.3.md) ✓ · ⧖ 2026-07-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ay.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.1/README.md) | [sase-ay.1](sase-ay.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@93e6a69`](https://github.com/sase-org/sase-core/commit/93e6a69f8771a0dcf24664b20cbb173213bf6280) | feat(editor): add shared at-reference menu core | [sase-ay.1](sase-ay.1.md) | 2026-07-29 18:56:13 EDT |
