# Bead: sase-1zk.8 — Unique temp names for the four colliding atomic writers

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.8` · **Size:** large
**Created:** 2026-12-16 10:37:05 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

atomic-writers: sase-1yj moves the four fixed- or PID-named writers onto the shared unique-temp atomic writer, adds multi-process and multi-thread stress tests, and guards against new copies.

## Notes

[2026-12-16T23:48:05Z · sase-1zk.8] atomic-writers implementation complete.

Before (base a398a1fb05, unmodified):
- No tests/test_atomic_writers.py; fixed/PID temps collide.
- Expected failures per plan: 278/600 SDD, 265/600 checkpoint None, 580/1200 + 722/1200 declaration/hook errors; sync regression fails.

After (this workspace):
- src/sase/core/atomic_json.py: unique mkstemp helper _atomic_text_stream (owner-only 0600, fdopen directly, flush/fsync/close/replace, opt-in mkdir/sync_parent, best-effort _fsync_dir).
- Migrated 4 writers to share helper: sdd/_store_records.py, workflows/commit/checkpoint.py (mkdir_parents=False, serialization outside OSError), finalizers/declaration_store.py (thin delegate), file_hooks/runner.py (mkdir_parents=False).
- tests/test_atomic_writers.py: 6 sync overlap (distinct tmps, intact seed, no leaks, time_ns constant) + 8 stress (2 proc + 4 thread per writer, 5 iters default, 300 slow).
- tests/test_commit_workflow_checkpoint.py: sentinel untouched, exact json.dumps formatting, new-boundary OSError (warning+None+preserve), serialization propagates.
- tools/check_shared_utilities: RETIRED _atomic_tmp_path, .tmp prefilter, fixed-tmp-copy detector (plus-tmp/with-name/with-suffix, same dest, try/with scope, unique exclusions), 60-entry backlog (44 src + 16 tests/tools), stale/extra failures.
- tests/test_check_shared_utilities_tool.py: 4 old snippets, renamed, legal names, safe mkstemp/uuid/time_ns, unrelated renames, prefilter, pragma, backlog extra/stale, diagnostic.

Verified:
- 6/6 sync passed; 14/14 non-slow passed (8 stress small + 6 sync).
- 8/8 slow (300/worker) passed in ~51s: 600 proc + 1200 thread saves per writer, zero exceptions/drops/partial/mixed/leaks.
- Focused: 142 passed (atomic, checkpoint, sdd resolution, empty-submit noop, file-hook engine, runner completion, check-shared-utilities tool).
- Shared-utilities gate: exit 0.
- Guarded: sase tool run check 6d7cbdaa90fa42c35b1db8b3a3933370 — all lint stages green (ruff, mypy, symvision, shared-utilities, etc.); test (scoped) still running at turn end.

SHAs: base a398a1fb05; sase-core-revision.txt 45f8d41f349968c5659db114627906a1f5cfd12e.
Check run: 6d7cbdaa90fa42c35b1db8b3a3933370.

PROPOSED FOLLOW-UP: consolidate remaining ~44 src fixed/PID writers + directory sync helpers in FIXED_TMP_BACKLOG and shrink lint exceptions (tied to long-tail follow-up). -m

## Dependencies

- **Depends on:** [sase-1zk.7](sase-1zk.7.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1zk.9](sase-1zk.9.md) ◐ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.8.md) | [sase-1zk.8](sase-1zk.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e70e3e9`](https://github.com/sase-org/sase/commit/e70e3e933547e4eecaf2ec50ba43072dc8e1e37a) | feat(atomic): give each concurrent writer its own temp file | [sase-1zk.8](sase-1zk.8.md) | 2026-12-16 18:50:05 EST |
