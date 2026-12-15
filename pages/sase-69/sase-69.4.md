# Bead: sase-69.4 — GitHub issues implementation in sase-github

[Bead Pages](../README.md) / [sase-69](README.md) / sase-69.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-69.4`
**Created:** 2026-07-15 20:27:39 EDT
**Plan:** [202607/artifacts\_tab.md](https://github.com/sase-org/sase--plans/blob/main/202607/artifacts_tab.md)

## Description

Implement the new issue hooks in the sase-github plugin repo using the gh CLI with JSON output: list/get/create/edit/close/reopen, error and auth mapping, and plugin-side tests. Hooks are optional so older plugin versions simply report the capability as absent.

## Notes

[2026-07-16T01:05:49Z · bryanbugyi34@gmail.com] COMMIT: 2b7bb90

[2026-07-30T21:56:01Z · bryanbugyi34@gmail.com] [2026-07-16T01:03:01Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented GitHub issue list/get/create/update/close/reopen hooks with gh JSON normalization, full label replacement, issue URL lookup, and typed authentication/rate-limit/command errors. Added 20 network-free plugin tests. Verification: just check passed (Ruff, mypy, 186 tests). Manual smoke recipe: in a disposable GitHub repository, use the selected VCS provider to list and get issues; create a uniquely titled issue with body and labels; edit its title, body, and labels; close it; reopen it; verify its URL; then close it for cleanup.

## Dependencies

- **Depends on:** [sase-69.2](sase-69.2.md) ✓ · ⧖ 2026-07-15
- **Blocks:** [sase-69.7](sase-69.7.md) ✓ · ⧖ 2026-07-15
