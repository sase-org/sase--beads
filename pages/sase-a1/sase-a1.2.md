# Bead: sase-a1.2 — Record and display how a bead was resolved

[Bead Pages](../README.md) / [sase-a1](README.md) / sase-a1.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-a1.2` · **Size:** medium
**Created:** 2026-07-27 12:34:28 EDT · **Closed:** 2026-07-27 13:00:28 EDT
**Plan:** [202607/bead\_history\_truthful\_close.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_history_truthful_close.md)

## Description

resolution: add a stored done/canceled/superseded resolution to the bead record end to end — wire, close event, SQLite mirror, Python model, and the close CLI — and surface it with the close reason, which no human-readable surface prints today.

## Dependencies

- **Blocks:** [sase-a1.4](sase-a1.4.md) ✓ · ⧖ 2026-07-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-a1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-a1.2/README.md) | [sase-a1.2](sase-a1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@815e2e1`](https://github.com/sase-org/sase-core/commit/815e2e17dcfc19b3a51ee13d3dc6741e2d480a08) | feat(bead): record typed close resolutions (sase-a1.2) | [sase-a1.2](sase-a1.2.md) | 2026-07-27 13:04:18 EDT |
| sase | [`d1b02a6`](https://github.com/sase-org/sase/commit/d1b02a69f3471c97c40cb214eb42f411bd5184e8) | feat(bead): expose typed close resolutions (sase-a1.2) | [sase-a1.2](sase-a1.2.md) | 2026-07-27 13:05:25 EDT |
