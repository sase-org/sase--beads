# Bead: sase-5n.4 — Phase 4: Fix Private Cross-Module Boundaries

[Bead Pages](../README.md) / [sase-5n](README.md) / sase-5n.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-5n.4`
**Created:** 2026-07-08 22:17:00 EDT
**Plan:** [202607/pyvision\_markdown\_pragmas.md](https://github.com/sase-org/sase--plans/blob/main/202607/pyvision_markdown_pragmas.md)

## Description

Make pyvision's private-symbol failures reflect real module boundaries instead of underscore-prefixed compatibility exports.

## Notes

[2026-07-09T03:21:19Z · bryanbugyi34@gmail.com] COMMIT: d7f32c1d9

[2026-07-30T21:45:15Z · bryanbugyi34@gmail.com] [2026-07-09T03:17:07Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Fixed private cross-module pyvision boundaries in family attach, xprompt compatibility, and doctor resource checks; removed newly surfaced test-only public/dead helpers. Validation: just _lint-pyvision passed; just test passed (16211 passed, 7 skipped). just check reaches pyvision then fails only at SASE init --check because protected memory/provider instruction shims need regeneration; left those untouched per AGENTS.md.

## Dependencies

- **Depends on:** [sase-5n.3](sase-5n.3.md) ✓ · ⧖ 2026-07-08
- **Blocks:** [sase-5n.5](sase-5n.5.md) ✓ · ⧖ 2026-07-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5n.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5n.4/README.md) | [sase-5n.4](sase-5n.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e20dde9`](https://github.com/sase-org/sase/commit/e20dde983edfa6c8aeb57a6b55c58675246f2bc1) | refactor: clean up private visibility boundaries (sase-5n.4) | [sase-5n.4](sase-5n.4.md) | 2026-07-08 23:21:44 EDT |
