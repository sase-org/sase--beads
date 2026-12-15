# Bead: sase-76.2 — Remap edit-query and help to leader chords \`,/\` and \`,?\`

[Bead Pages](../README.md) / [sase-76](README.md) / sase-76.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-76.2`
**Created:** 2026-07-19 09:04:41 EDT
**Plan:** [202607/agent\_metadata\_vim\_search.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_metadata_vim_search.md)

## Description

'Remap edit-query and help to leader chords' section: retire the app-level `slash`/`question_mark` bindings for edit_query and show_help, re-home both as leader-mode keys on all tabs, and update every hint surface (help modal, footer, onboarding, command palette, quickstart) that displays those keys.

## Notes

[2026-07-19T13:54:32Z · bryanbugyi34@gmail.com] COMMIT: b44d95d39

[2026-07-30T22:07:18Z · bryanbugyi34@gmail.com] [2026-07-19T13:52:33Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the remap of edit-query/help from app-level / and ? to leader chords ,/ and ,? across all top-level tabs. Added reserved metadata search bindings with no-op-safe gating, stale override compatibility, command palette/availability updates, shared leader chord formatting, and refreshed all help/footer/onboarding/quickstart/artifact hint surfaces plus PNG goldens. Verification: SASE_PYTEST_WORKERS=8 just check passed (19,040 tests); dedicated visual suite passed (270 passed, 1 skipped).

## Dependencies

- **Blocks:** [sase-76.3](sase-76.3.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-76.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-76.2/README.md) | [sase-76.2](sase-76.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`286b992`](https://github.com/sase-org/sase/commit/286b992e4289edf2ca1f1ced20d37d6833b80e30) | feat(ace)!: move query and help to leader chords (sase-76.2) | [sase-76.2](sase-76.2.md) | 2026-07-19 09:54:43 EDT |
