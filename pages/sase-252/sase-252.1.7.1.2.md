# Bead: sase-252.1.7.1.2 — Verify the saved work in every checkout

[Bead Pages](../README.md) / [sase-252.1.7.1](sase-252.1.7.1.md) / sase-252.1.7.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.md) · **Assignee:** `sase-252.1.7.1.2` · **Size:** medium
**Created:** 2026-12-27 15:08:31 EST · **Closed:** 2026-12-27 18:06:11 EST
**Plan:** [202612/reboot\_paused\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/reboot_paused_agents.md)

## Description

readback: read back each local rescue snapshot, compare it with the source, and return proof or an explicit failure for the whole workspace.

## Notes

[2026-12-27T20:44:50Z · sase-252.1.7.1.2] PROPOSED FOLLOW-UP: Fix 11 pre-existing type errors in the rescue tests — the supplemental .venv/bin/mypy tests/workspace_provider/test_rescue/__init__.py on clean base 9656c6a48e reproduces all 11 diagnostics in _snapshot_capture_tests.py (missing Path) and test_bundles.py and test_worktree.py (object indexing or iteration). No matching task found. The configured mypy gate targets src only.

[2026-12-27T23:05:49Z · sase-252.1.7.1.2] PROPOSED FOLLOW-UP: Two already tracked flakes recurred in check 033a739b63d26d978e9a4a818fa56118 (72,073 passed, 21 skipped) — sase-uz test_chops_run_concurrently took 2.10s against 1.8s and sase-1ry test_files_dispatch_skips_active_and_workspace_fallback got has_content=True,count=2. Both passed in check 77996fa4486983945c1a55d6e8638e62 and together on the unchanged final tree (scheduler 1.21s). All lint gates and the updated directory operation audit passed.

[2026-12-27T23:06:11Z · sase-252.1.7.1.2] Verified offline readback for clean, dirty, nested, linked, sidecar, opened and recorded checkouts, including staged/unstaged/untracked/deleted files, conflicts, missing or damaged evidence, stale fingerprints and concurrent edits. All 26 new tests and both directory audit tests passed. Check 033a739b63d26d978e9a4a818fa56118 passed lint and 72,073 tests with 21 skipped, and its only failures (sase-uz and sase-1ry) passed together on immediate unchanged-tree rerun. No epic symbols remain for this phase. The hold phase can call sase.workspace_provider.snapshot_readback.verify_workspace_snapshots(record) outside the lock and publish result.as_save_result() after rechecking custody. Remove its sase-252.1.7.1.5 Justfile entry at integration.

## Dependencies

- **Blocks:** [sase-252.1.7.1.5](sase-252.1.7.1.5.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.7.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.2/README.md) | [sase-252.1.7.1.2](sase-252.1.7.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8759215`](https://github.com/sase-org/sase/commit/8759215df70a60a2e17fe4614d8eb3e864f7aa60) | feat(workspace): verify paused agents’ saved checkouts offline | [sase-252.1.7.1.2](sase-252.1.7.1.2.md) | 2026-12-27 18:08:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.7.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-252.1.7.1.8][2] | Check whether the same test_rescue type errors already have a tracking bead before recording this phase's follow-up | 1 |
| read-by | [agent:sase-252.1.7.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.8/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md

<!-- sase:referenced-by:end -->
