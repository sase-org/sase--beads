# Bead: sase-93.7 — Align sase's \`sase-core-rs\` window with a published core release

[Bead Pages](../README.md) / [sase-93](README.md) / sase-93.7

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-93.7` · **Size:** medium
**Created:** 2026-07-25 07:27:35 EDT
**Plan:** [202607/restore\_green\_ci.md](https://github.com/sase-org/sase--plans/blob/main/202607/restore_green_ci.md)

## Description

'Phase: core-release-window' section: land a sase-core release that contains the 20 bindings sase requires, then point sase's pyproject window at that published version and stop the speculative minor ratchet.

## Notes

[2026-07-25T13:05:36Z · bryanbugyi34@gmail.com] COMMIT: e80b4a120

[2026-07-30T22:15:54Z · bryanbugyi34@gmail.com] [2026-07-25T13:03:48Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Merged sase-core release PR #29 with the patch-release policy documented; published sase-core-rs 0.9.1. Updated sase's dependency window to >=0.9.1,<0.10.0, updated the minimum-version fixture, and wired a PyPI exact-minimum guard into just validate. The published wheel passed telemetry smoke and exposes all 181 required bindings. just check passed.

## Dependencies

- **Depends on:** [sase-93.6](sase-93.6.md) ✓ · ⧖ 2026-07-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-93.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-93.7/README.md) | [sase-93.7](sase-93.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`07e45d2`](https://github.com/sase-org/sase/commit/07e45d21e07961921fbcb95885c1b35cebffb203) | build(deps): align sase-core-rs with published release (sase-93.7) | [sase-93.7](sase-93.7.md) | 2026-07-25 09:05:41 EDT |
