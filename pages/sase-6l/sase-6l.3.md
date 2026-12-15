# Bead: sase-6l.3 — Demo media post-processing and caption overlay tooling

[Bead Pages](../README.md) / [sase-6l](README.md) / sase-6l.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6l.3`
**Created:** 2026-07-17 11:29:55 EDT
**Plan:** [202607/readme\_demo\_gif\_overhaul.md](https://github.com/sase-org/sase--plans/blob/main/202607/readme_demo_gif_overhaul.md)

## Description

See "Phase `captions`": implement the research-recommended caption pipeline — per-tape captions.yml sidecars rendered to ASS and burned in with ffmpeg/libass, GIFs derived from the captioned MP4s via palettegen/paletteuse, replace-in-place output policy, Justfile integration, docs, and unit tests.

## Notes

[2026-07-17T15:55:13Z · bryanbugyi34@gmail.com] COMMIT: a26d4d244

[2026-07-30T22:02:22Z · bryanbugyi34@gmail.com] [2026-07-17T15:51:06Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented reusable demos/scripts/postprocess_demo_media tooling: captions.yml validation, ASS/libass burn-in, measured-fps palette GIFs, atomic replace-in-place outputs, optimized GIF/still derivatives, fontconfig guard, demo Justfile integration, docs, and unit tests. Verification: 12 focused tests pass; real ffmpeg/libass scratch smoke passed with captioned MP4/GIF, optimized GIF, and still; formatting/ruff/mypy/pyscripts/symvision/toobig and committed-plan validation pass. Full suite: 18054 passed, 7 skipped, one load-sensitive residual-freeze soak flaked and passed in isolation. Full just check is otherwise blocked by pre-existing personal generated-skill drift reported by sase validate.

## Dependencies

- **Blocks:** [sase-6l.4](sase-6l.4.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6l.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6l.3/README.md) | [sase-6l.3](sase-6l.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a26d4d2`](https://github.com/sase-org/sase/commit/a26d4d24453e6bab373852a93efcbf083f85790d) | feat(demos): add captioned media post-processing (sase-6l.3) | [sase-6l.3](sase-6l.3.md) | 2026-07-17 11:55:13 EDT |
