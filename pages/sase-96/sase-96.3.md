# Bead: sase-96.3 — Stop leaking ChangeSpec lock and archive siblings into the system temp dir

[Bead Pages](../README.md) / [sase-96](README.md) / sase-96.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-96.3` · **Size:** medium
**Created:** 2026-07-25 08:15:29 EDT
**Plan:** [202607/tmp\_space\_exhaustion.md](https://github.com/sase-org/sase--plans/blob/main/202607/tmp_space_exhaustion.md)

## Description

'Stop leaking ChangeSpec lock and archive siblings into the system temp dir' section: migrate the test call sites that create ProjectSpec temp files in the default system temp dir onto pytest's tmp_path, so the `.lock`, `-archive`, and `-archive.lock` siblings that sase creates alongside them land inside a directory pytest can collect.

## Notes

[2026-07-25T13:22:35Z · bryanbugyi34@gmail.com] COMMIT: 782844a73

[2026-07-30T22:16:07Z · bryanbugyi34@gmail.com] [2026-07-25T13:21:30Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Migrated ChangeSpec ProjectSpec tempfiles and shared helper factories across 27 test files to pytest tmp_path. Focused validation: 356 passed, 4 skipped. Isolated leakage audit: 40 passed, 0 top-level ChangeSpec siblings, 30 siblings contained under pytest-managed per-test directories. Full just check passed.

## Dependencies

- **Blocks:** [sase-96.6](sase-96.6.md) ✓ · ⧖ 2026-07-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-96.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-96.3/README.md) | [sase-96.3](sase-96.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4520b4c`](https://github.com/sase-org/sase/commit/4520b4cc353a8368fc1534dd92acf03f01f55324) | test: contain ChangeSpec temp artifacts (sase-96.3) | [sase-96.3](sase-96.3.md) | 2026-07-25 09:22:41 EDT |
