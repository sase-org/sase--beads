# Bead: sase-6w.3 — Digit-key member jump navigation

[Bead Pages](../README.md) / [sase-6w](README.md) / sase-6w.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6w.3`
**Created:** 2026-07-18 17:47:43 EDT
**Plan:** [202607/member\_roster\_sections.md](https://github.com/sase-org/sase--plans/blob/main/202607/member_roster_sections.md)

## Description

'Phase 3: Digit jump' section: capture 0-9 on selected clan/family rows, buffer two-digit input, reveal the target by expanding enclosing folds, and select it; update footer and help modal.

## Notes

[2026-07-18T23:58:07Z · bryanbugyi34@gmail.com] COMMIT: 7454fc26f

[2026-07-30T22:05:15Z · bryanbugyi34@gmail.com] [2026-07-18T23:56:23Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented fixed digit dispatch for numbered clan/family rosters, two-digit buffering and cancellation, stale-map validation, fold/group/panel reveal with back-jump anchoring, and conditional footer/help surfaces. Verification: just lint passed; focused member-jump/footer/help suite passed 13 tests. Required just check passed every non-test stage, but the global pytest run was interrupted at 99% after no progress for 39 minutes; captured failures were caused by the workspace's stale sase_core_rs extension missing bindings including validate_axe_config and resolve_clan_tribe.

## Dependencies

- **Depends on:** [sase-6w.1](sase-6w.1.md) ✓ · ⧖ 2026-07-18
- **Depends on:** [sase-6w.2](sase-6w.2.md) ✓ · ⧖ 2026-07-18
- **Blocks:** [sase-6w.4](sase-6w.4.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6w.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6w.3/README.md) | [sase-6w.3](sase-6w.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3877dce`](https://github.com/sase-org/sase/commit/3877dcedee60955cbef1467f925a4018828d2114) | feat(tui): add numbered member jump navigation (sase-6w.3) | [sase-6w.3](sase-6w.3.md) | 2026-07-18 19:58:14 EDT |
