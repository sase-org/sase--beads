# Bead: sase-90.4 — sase chat list exposes provenance

[Bead Pages](../README.md) / [sase-90](README.md) / sase-90.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-90.4` · **Size:** small
**Created:** 2026-07-24 19:29:48 EDT
**Plan:** [sase/repos/plans/202607/artifacts\_chats\_subtab.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/artifacts_chats_subtab.md)

## Description

"Phase 4 — CLI surface" section: add a provenance column and machine column to the `sase chat list` table, add `-P/--provenance` and `-m/--machine` filters, and extend the stable JSON schema with the new provenance fields.

## Notes

[2026-07-25T00:40:04Z · bryanbugyi34@gmail.com] COMMIT: e6e1647f8

[2026-07-30T22:15:02Z · bryanbugyi34@gmail.com] [2026-07-25T00:39:04Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Phase 4 landed: `sase chat list` now reads the provenance catalog (load_chat_catalog) instead of list_chat_transcripts.

- New CLI filters, alphabetically placed with short aliases: `-m/--machine` and `-P/--provenance {local,shared,remote,unknown}`; list help/description now describes the provenance taxonomy.
- Pretty table gains SYNC (three-channel badge: glyph + word + provenance color) and MACHINE columns; existing columns and order preserved. SYNC/MACHINE/MTIME are fixed-width so Rich collapses the free-text columns instead of erasing the provenance encoding; MTIME renders at minute precision in the table only (JSON keeps the full ISO value).
- New frontend-agnostic `chat_catalog_provenance/badges.py` (CHAT_PROVENANCE_BADGES + chat_provenance_badge) so the ACE Chats pane can reuse the same glyph/label/color triple.
- `chat_info_to_json()` appends the 11 provenance fields after the existing keys, keeping the documented key order stable for existing consumers.
- `list_chat_transcripts` lost its last non-test consumer and was deleted (symvision); its tests now exercise the same discovery/parsing paths through `load_chat_catalog`.
- Docs: sase_chats skill source (regenerated via `sase skill init --force`) and docs/cli.md.

`just check`: all lint stages pass; the only test failures are pre-existing on a clean tree (test_registry_rebuild_survives_un_globalizable_legacy_name plus flaky ACE PNG snapshots).

## Dependencies

- **Depends on:** [sase-90.3](sase-90.3.md) ✓ · ⧖ 2026-07-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-90.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-90.4/README.md) | [sase-90.4](sase-90.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c1c0e15`](https://github.com/sase-org/sase/commit/c1c0e1557314fb6a0db27a0bce919c9c466c72e7) | feat(chat): surface sync provenance in \`sase chat list\` (sase-90.4) | [sase-90.4](sase-90.4.md) | 2026-07-24 20:40:10 EDT |
