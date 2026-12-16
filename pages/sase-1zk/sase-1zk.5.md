# Bead: sase-1zk.5 — Break the Textual worker pin behind the TUI GC flakes

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.5` · **Size:** large
**Created:** 2026-12-16 10:37:03 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

tui-gc-flake: fix sase-1v2 at the active_worker ContextVar pin, fix sase-1vx too only if it shares the root cause, and prove it with a loaded xdist repeat loop.

## Notes

[2026-12-16T20:19:13Z · sase-1zk.5] IMPLEMENTATION: v2_fix_shape=source_first. prompt-finalizers now schedules a zero-arg async worker that returns await asyncio.to_thread(task), matching the prompt-jump pattern. Clean-base SHA 68dbe1a9b2. Regression on original: isolated one-thread executor host left pool active_worker='prompt-finalizers' after StateChanged delivery (baseline None). After the change, tests/ace/tui/widgets/test_finalizer_inventory.py 9 passed (pool restored, result collectable, failing builder unavailable+clean). Combined finalizer inventory+completion, textual cycle guards, warmup GC, and countdown GC: 31 passed in 32.63s (warmup 19.07s, countdown 3.63s). One coalesced off-UI catalog build per isolated run. Loaded 20x -n 8 --dist=each proof starting next; sase-1vx left unchanged (no demonstrated same pin).

## Dependencies

- **Depends on:** [sase-1zk.4](sase-1zk.4.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1zk.6](sase-1zk.6.md) ◐ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.5.md) | [sase-1zk.5](sase-1zk.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e5950cc`](https://github.com/sase-org/sase/commit/e5950cc8bd9a404a09aa1eda6f0a02826e0b5d83) | fix(tui): release prompt-finalizers worker from the pool thread | [sase-1zk.5](sase-1zk.5.md) | 2026-12-16 15:21:01 EST |
