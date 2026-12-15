# Bead: sase-90.7 — Open or revive the agent behind a chat

[Bead Pages](../README.md) / [sase-90](README.md) / sase-90.7

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-90.7` · **Size:** medium
**Created:** 2026-07-24 19:29:57 EDT
**Plan:** [sase/repos/plans/202607/artifacts\_chats\_subtab.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/artifacts_chats_subtab.md)

## Description

"Phase 7 — Agent link and revival" section: add the action that jumps from the selected chat to its agent on the Agents tab, reviving the agent through the existing revive machinery first when it is dismissed, and degrade clearly when no local agent backs the transcript.

## Notes

[2026-07-25T01:18:35Z · bryanbugyi34@gmail.com] COMMIT: c8dadf13e

[2026-07-30T22:15:06Z · bryanbugyi34@gmail.com] [2026-07-25T01:17:25Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented Chats-to-Agent navigation using catalog artifact links and loaded live/dismissed agent state; dismissed agents revive through _do_revive_agent, selection preserves identity with raw-suffix fallback, and unlinked local/remote chats receive explicit warning messages. Added focused action coverage. Verification: 15 focused tests pass; all static/validation gates pass; full suite reached 21,578 passes with 6 unrelated pre-existing PNG baseline mismatches caused by stale linked sase-core, and non-visual rerun reached 21,237 passes with one timing-soak flake that passed alone.

## Dependencies

- **Depends on:** [sase-90.5](sase-90.5.md) ✓ · ⧖ 2026-07-24
- **Blocks:** [sase-90.8](sase-90.8.md) ✓ · ⧖ 2026-07-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-90.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-90.7/README.md) | [sase-90.7](sase-90.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8a0ae27`](https://github.com/sase-org/sase/commit/8a0ae2730091422830390c8385b59df993e753e7) | feat(tui): link chats to local agents (sase-90.7) | [sase-90.7](sase-90.7.md) | 2026-07-24 21:18:40 EDT |
