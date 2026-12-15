# Bead: sase-ay.6 — TUI reference menu behavior

[Bead Pages](../README.md) / [sase-ay](README.md) / sase-ay.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-ay.6` · **Size:** medium
**Created:** 2026-07-29 18:25:09 EDT · **Closed:** 2026-07-29 19:41:36 EDT
**Plan:** [202607/at\_reference\_completion\_menu.md](https://github.com/sase-org/sase--plans/blob/main/202607/at_reference_completion_menu.md)

## Description

tui_menu: rewire the TUI provider onto the shared binding, open on a bare `@`, merge the warm path inventory, and define accept, dismissal, and Enter-ownership rules.

## Notes

[2026-07-29T23:41:36Z · sase-ay.6] Verified 59 focused TUI completion/path tests pass; Ruff, mypy, and Symvision are clean. Full suite reached 23,947 passes; remaining failures were two pre-existing artifact-ref API test mismatches plus one suite-gate timeout. just check reached SASE validation and is blocked only by external generated-skill and SDD plan-link drift.

## Dependencies

- **Depends on:** [sase-ay.2](sase-ay.2.md) ✓ · ⧖ 2026-07-29
- **Depends on:** [sase-ay.5](sase-ay.5.md) ✓ · ⧖ 2026-07-29
- **Blocks:** [sase-ay.7](sase-ay.7.md) ✓ · ⧖ 2026-07-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ay.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.6/README.md) | [sase-ay.6](sase-ay.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9eb1f5d`](https://github.com/sase-org/sase/commit/9eb1f5d29e4182d3a41049ec67e80ca2907b7d93) | feat(tui): unify @ reference completion menu | [sase-ay.6](sase-ay.6.md) | 2026-07-29 19:43:13 EDT |
