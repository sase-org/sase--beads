# Bead: sase-90.1 — Chat file discovery covers imported remote transcripts

[Bead Pages](../README.md) / [sase-90](README.md) / sase-90.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-90.1` · **Size:** small
**Created:** 2026-07-24 19:29:37 EDT
**Plan:** [sase/repos/plans/202607/artifacts\_chats\_subtab.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/artifacts_chats_subtab.md)

## Description

"Phase 1 — Chat file discovery" section: add a chats-specific file walker that yields YYYYMM shards, legacy top-level files, and the imported `v2-*` shard directories, then route the existing chat storage/catalog/resume helpers through it so imported remote transcripts stop being invisible.

## Notes

[2026-07-24T23:45:23Z · bryanbugyi34@gmail.com] COMMIT: 62faa5f51

[2026-07-30T22:14:59Z · bryanbugyi34@gmail.com] [2026-07-24T23:43:45Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented chat-specific imported-shard discovery via iter_chat_files, routed chat storage/catalog lookups through it, and added tests for sharded, legacy, imported, deduped, timestamp, and basename resolution paths. Verified with targeted history tests and just check.

## Dependencies

- **Blocks:** [sase-90.3](sase-90.3.md) ✓ · ⧖ 2026-07-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-90.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-90.1/README.md) | [sase-90.1](sase-90.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e7da5cd`](https://github.com/sase-org/sase/commit/e7da5cd18d378bf10a0289e849f028816e2b813f) | fix(history): discover imported chat transcripts (sase-90.1) | [sase-90.1](sase-90.1.md) | 2026-07-24 19:45:46 EDT |
