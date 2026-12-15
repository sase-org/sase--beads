# Bead: sase-6v.1 — Rust core chop engine and wire types

[Bead Pages](../README.md) / [sase-6v](README.md) / sase-6v.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6v.1`
**Created:** 2026-07-18 15:41:37 EDT
**Plan:** [202607/chops\_redesign.md](https://github.com/sase-org/sase--plans/blob/main/202607/chops_redesign.md)

## Description

'Rust core chop engine and wire types' section: add chop result/proposal wire types, result and proposal validation, trigger/guard decision logic, checkpoint and once-per bookkeeping transforms, target expansion, and strict axe-config validation to ../sase-core, exposed through sase_core_rs with a thin Python facade.

## Notes

[2026-07-18T20:21:35Z · bryanbugyi34@gmail.com] COMMIT: 97a493be8

[2026-07-30T22:04:39Z · bryanbugyi34@gmail.com] [2026-07-18T20:18:29Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the Rust axe_chop domain module in sase-core with versioned result/proposal wires, fail-closed validation, workflow-reference rejection, derived agent names, guard/trigger decisions, checkpoint and bounded once-per transforms, literal/projects target expansion, compound durations, and provenance-aware strict axe config diagnostics. Added sase_core_rs JSON bindings, a thin Python facade, Rust unit coverage, and Python facade/binding tests. Verification: cargo fmt, workspace clippy with -D warnings, full cargo test --workspace, focused Python facade/binding tests, and all non-visual just check gates passed. The exact local PNG lane reported 34 unrelated agent-panel raster drifts of 11-110 pixels; a representative case passed at 0.01% diagnostic tolerance.

[2026-07-30T22:04:42Z · bryanbugyi34@gmail.com] [2026-07-18T20:21:05Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 85bf2a2

## Dependencies

- **Blocks:** [sase-6v.2](sase-6v.2.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6v.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6v.1/README.md) | [sase-6v.1](sase-6v.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@85bf2a2`](https://github.com/sase-org/sase-core/commit/85bf2a2d53d39ca6eeb9d4d3bd8819eaddad0a61) | feat: add axe chop domain engine (sase-6v.1) | [sase-6v.1](sase-6v.1.md) | 2026-07-18 16:21:05 EDT |
| sase | [`59a7b71`](https://github.com/sase-org/sase/commit/59a7b717289bed998b56a0ff19f38a2565228f90) | feat: expose axe chop core facade (sase-6v.1) | [sase-6v.1](sase-6v.1.md) | 2026-07-18 16:21:39 EDT |
