# Bead: sase-52.1 — Phase 1: Core Grammar Contract

[Bead Pages](../README.md) / [sase-52](README.md) / sase-52.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-52.1`
**Created:** 2026-06-20 14:28:13 EDT · **Closed:** 2026-06-20 15:07:44 EDT
**Plan:** [202606/alt\_brace\_syntax.md](https://github.com/sase-org/sase--plans/blob/main/202606/alt_brace_syntax.md)

## Description

Repo: ../sase-core workspace 10. Implement %{...} in the Rust launch fan-out planner before touching UI surfaces. Extend alt directive detection to include %{...}, parse branches via top-level | separators, preserve nested/quoted branch behavior, named branches, single-branch with/without variants, %model fan-out parity, and keep %alt(...)/%(...) compatibility. Add focused Rust tests. Validation: cargo fmt --all -- --check; cargo test -p sase_core fanout_planner; cargo test -p sase_core agent_launch.

## Notes

[2026-06-20T19:09:01Z · bryanbugyi34@gmail.com] COMMIT: b62f5160d

## Dependencies

- **Blocks:** [sase-52.2](sase-52.2.md) ✓ · ⧖ 2026-06-20
- **Blocks:** [sase-52.3](sase-52.3.md) ✓ · ⧖ 2026-06-20
- **Blocks:** [sase-52.4](sase-52.4.md) ✓ · ⧖ 2026-06-20
- **Blocks:** [sase-52.5](sase-52.5.md) ✓ · ⧖ 2026-06-20
- **Blocks:** [sase-52.7](sase-52.7.md) ✓ · ⧖ 2026-06-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-52.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52.1/README.md) | [sase-52.1](sase-52.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f47e7cc`](https://github.com/sase-org/sase-core/commit/f47e7cc2964260df52f5b0934663b5b1f056c6b9) | feat(agent\_launch): support %{...} alt fan-out shorthand (sase-52.1) | [sase-52.1](sase-52.1.md) | 2026-06-20 15:09:50 EDT |
