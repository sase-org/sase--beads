# Bead: sase-1zk.5 — Break the Textual worker pin behind the TUI GC flakes

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.5` · **Size:** large
**Created:** 2026-12-16 10:37:03 EST · **Closed:** 2026-12-16 16:47:41 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

tui-gc-flake: fix sase-1v2 at the active_worker ContextVar pin, fix sase-1vx too only if it shares the root cause, and prove it with a loaded xdist repeat loop.

## Notes

[2026-12-16T20:19:13Z · sase-1zk.5] IMPLEMENTATION: v2_fix_shape=source_first. prompt-finalizers now schedules a zero-arg async worker that returns await asyncio.to_thread(task), matching the prompt-jump pattern. Clean-base SHA 68dbe1a9b2. Regression on original: isolated one-thread executor host left pool active_worker='prompt-finalizers' after StateChanged delivery (baseline None). After the change, tests/ace/tui/widgets/test_finalizer_inventory.py 9 passed (pool restored, result collectable, failing builder unavailable+clean). Combined finalizer inventory+completion, textual cycle guards, warmup GC, and countdown GC: 31 passed in 32.63s (warmup 19.07s, countdown 3.63s). One coalesced off-UI catalog build per isolated run. Loaded 20x -n 8 --dist=each proof starting next; sase-1vx left unchanged (no demonstrated same pin).

[2026-12-16T21:47:24Z · sase-1zk.5--1] VERIFICATION: prompt-finalizers worker GC fix (v2_fix_shape=source_first).

SHAs: clean base 68dbe1a9b2; worker-fix commit e5950cc8bd (HEAD at verification start). Working tree then added a mypy-only `run_worker(..., # type: ignore[arg-type])` because the mixin types `run_worker` as WorkType[Never].

Loaded proof monitor khe8sb12b22h (ad-hoc ToolRun 4ec324a05584ef1402c2ff0564ef0f9a): 20 xdist invocations, `-n 8 --dist=each`. SUMMARY combined_runs=2 warmup_runs=20 countdown_ok=0. Warmup node stayed green on every iteration including after countdown dropped (runs 4–20 warmup-only, 8/8 workers each). Combined runs 1–2: 16 passed. Combined run 3: 4 failed, 12 passed — all four failures were `test_countdown_tick_repaint_leaves_no_strip_or_fifocache_garbage` on gw7/gw0/gw4/gw1.

Countdown SAVEALL census before cleanup (collect_cyclic_garbage → gc.garbage types, four workers identical): Counter({Segment:522, FIFOCache:518, dict:518, list:148, tuple:74, Strip:74}). No `textual.worker.Worker`, no `FinalizerInventoryWorkerResult`, no `sase.*` types. Measured path is synchronous compositor (`_countdown_tick_repaint`). Counts match sase-1vx and the plan's unguarded Strip.divide synthetic control (74 full-width divides → 518 FIFOCache). Isolated countdown still passes (3.93s) after the worker fix. No same-pin regression; countdown tests left unchanged. No temporary diagnostics retained.

PROPOSED FOLLOW-UP: sase-1vx — loaded combined run 3 of khe8sb12b22h reproduced the exact 74 Strip / 518 FIFOCache countdown SAVEALL flake on 4/8 workers after the prompt-finalizers pin was already broken; isolated rerun green. Independent of sase-1v2.

Worker proof (prior turn, still standing): isolated one-thread executor host; one coalesced off-UI catalog build; pool `active_worker` restored to baseline after delivery; worker and result weakrefs collectable; SAVEALL reuse released 0 FinalizerInventoryWorkerResult. tests/ace/tui/widgets/test_finalizer_inventory.py 9/9. Combined inventory+completion+cycle-guards+warmup+countdown: 31 passed after the mypy annotation.

Check: monitor's inner `sase tool run check` f413f4ef43a9c71d1a86f2ccc8149754 failed NEW mypy on `_file_completion_workers_directives.py:123` (async callable vs WorkType[Never]); lint stopped, tests did not run. After the ignore, `sase tool run check` 7b2d92ea80517db0bb88f05dcc8a6739 succeeded (25m 15s; mypy 1m 6s; scoped tests 19m 8s). `sase bead epic-symbols sase-1zk.5` empty.

[2026-12-16T21:47:41Z · sase-1zk.5--1] Verified sase-1v2 at the prompt-finalizers worker: async run_worker + asyncio.to_thread restores the pool active_worker ContextVar. Loaded khe8sb12b22h: warmup 20/20 green at -n 8 --dist=each; combined_runs=2 then countdown dropped. Check 7b2d92ea80517db0bb88f05dcc8a6739 succeeded after a mypy WorkType[Never] ignore. Countdown 74 Strip/518 FIFOCache is sase-1vx, not this pin. epic-symbols empty. Leave sase-1v2/sase-1vx/ancestors to the lander.

## Dependencies

- **Depends on:** [sase-1zk.4](sase-1zk.4.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1zk.6](sase-1zk.6.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.5.md) | [sase-1zk.5](sase-1zk.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e5950cc`](https://github.com/sase-org/sase/commit/e5950cc8bd9a404a09aa1eda6f0a02826e0b5d83) | fix(tui): release prompt-finalizers worker from the pool thread | [sase-1zk.5](sase-1zk.5.md) | 2026-12-16 15:21:01 EST |
| sase | [`772d8ec`](https://github.com/sase-org/sase/commit/772d8ec85240f7dfa24b36c3baf19994232a3e2a) | fix(tui): type prompt-finalizers async worker for Textual stubs | [sase-1zk.5](sase-1zk.5.md) | 2026-12-16 16:49:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zk.5--1][1] | Finish sase-1zk.5 verification; need current status, notes, and epic-symbol leftovers | 1 |
| read-by | [agent:sase-1zk.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.5.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.land.md

<!-- sase:referenced-by:end -->
