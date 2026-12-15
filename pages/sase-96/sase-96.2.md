# Bead: sase-96.2 — Stop copying multi-megabyte PNG assets into every scaffolded test home

[Bead Pages](../README.md) / [sase-96](README.md) / sase-96.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-96.2` · **Size:** medium
**Created:** 2026-07-25 08:15:15 EDT
**Plan:** [202607/tmp\_space\_exhaustion.md](https://github.com/sase-org/sase--plans/blob/main/202607/tmp_space_exhaustion.md)

## Description

'Stop copying multi-megabyte PNG assets into every scaffolded test home' section: find the scaffolding path that installs the sdd and memory directory-map PNGs, and make asset installation skippable or redirectable so each per-test temp home costs kilobytes instead of ~2.3 MB.

## Notes

[2026-07-25T13:26:38Z · bryanbugyi34@gmail.com] COMMIT: e82cc553c

[2026-07-30T22:16:04Z · bryanbugyi34@gmail.com] [2026-07-25T13:25:09Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Added SASE_DIRECTORY_MAP_ASSET_OVERRIDE so tests redirect SDD, sidecar, and memory directory-map installs to a 26-byte fixture while production keeps packaged PNGs. Retained scaffold measured 108 KB total; focused affected suite: 35 passed. just lint passed. just check reached 21,735 passed with 6 unrelated flakes; all 6 passed on exact isolated reruns.

## Dependencies

- **Blocks:** [sase-96.6](sase-96.6.md) ✓ · ⧖ 2026-07-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-96.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-96.2/README.md) | [sase-96.2](sase-96.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7340235`](https://github.com/sase-org/sase/commit/7340235b22b94173d94dc752127932895552f749) | perf(test): avoid copying large directory map assets (sase-96.2) | [sase-96.2](sase-96.2.md) | 2026-07-25 09:26:44 EDT |
