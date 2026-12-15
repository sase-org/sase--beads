# Bead: sase-6w.1 — Shared numbered roster section and clan panel adoption

[Bead Pages](../README.md) / [sase-6w](README.md) / sase-6w.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6w.1`
**Created:** 2026-07-18 17:47:28 EDT
**Plan:** [202607/member\_roster\_sections.md](https://github.com/sase-org/sase--plans/blob/main/202607/member_roster_sections.md)

## Description

'Phase 1: Roster core' section: build the shared numbered member-roster renderer with per-member fold anchors and jump-target publication, and adopt it in the clan detail panel as CLAN MEMBERS.

## Notes

[2026-07-18T22:12:39Z · bryanbugyi34@gmail.com] COMMIT: 657ebce13

[2026-07-30T22:05:05Z · bryanbugyi34@gmail.com] [2026-07-18T22:09:49Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented shared numbered member-roster rendering, clan CLAN MEMBERS adoption, per-member fold anchors/inheritance, 100-entry truncation, and app-published jump maps. Focused roster/clan/navigation tests: 33 passed; ruff, mypy, Symvision, formatting, and nonvisual full suite passed. Exact PNG gate remains for Phase 4 golden refresh; this environment also reproduces a 75-pixel mismatch on an unchanged agents-list golden.

[2026-07-30T22:05:08Z · bryanbugyi34@gmail.com] [2026-07-18T22:11:45Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: a2da85e57

## Dependencies

- **Blocks:** [sase-6w.2](sase-6w.2.md) ✓ · ⧖ 2026-07-18
- **Blocks:** [sase-6w.3](sase-6w.3.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6w.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6w.1/README.md) | [sase-6w.1](sase-6w.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`657ebce`](https://github.com/sase-org/sase/commit/657ebce13e0242f5586a00ade616bf279278e2fa) | feat(ace): add shared numbered clan roster (sase-6w.1) | [sase-6w.1](sase-6w.1.md) | 2026-07-18 18:12:33 EDT |
