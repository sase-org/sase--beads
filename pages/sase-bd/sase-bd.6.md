# Bead: sase-bd.6 — Redundant closes and restores in history

[Bead Pages](../README.md) / [sase-bd](README.md) / sase-bd.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bd.6` · **Size:** small
**Created:** 2026-07-30 13:45:03 EDT · **Closed:** 2026-07-30 14:35:15 EDT
**Plan:** [202607/bead\_close\_integrity.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_close_integrity.md)

## Description

history-notes: label close events the reducer treated as redundant so a timeline reads honestly, and add a non-interactive confirmation flag so lost-note restoration can be run under an approval gate.

## Notes

[2026-07-30T18:35:15Z · sase-bd.6] Implemented redundant issue_closed history labels in compact/full/json and history --restore --yes. Verified with just install, tests/test_bead/test_cli_history.py, test_cli_open reopen assertion, visual retry countdown rerun, and just check.

## Dependencies

- **Depends on:** [sase-bd.1](sase-bd.1.md) ✓ · ⧖ 2026-07-30
- **Blocks:** [sase-bd.7](sase-bd.7.md) ✓ · ⧖ 2026-07-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bd.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.6/README.md) | [sase-bd.6](sase-bd.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6521dd3`](https://github.com/sase-org/sase/commit/6521dd3c28b95ef49731a154f87ced3c5dc500a7) | feat(bead): label redundant close history | [sase-bd.6](sase-bd.6.md) | 2026-07-30 14:37:48 EDT |
