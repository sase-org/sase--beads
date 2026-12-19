# Bead: sase-209.2 — Durable relaunch hold store, collectors, and cache invalidation

[Bead Pages](../README.md) / [sase-209](README.md) / sase-209.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1od](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1od.md) · **Assignee:** `sase-209.2` · **Size:** medium
**Created:** 2026-12-18 11:28:18 EST · **Closed:** 2026-12-18 13:54:19 EST
**Plan:** [202612/suppress\_stranded\_on\_kill\_and\_edit.md](https://github.com/sase-org/sase--plans/blob/main/202612/suppress_stranded_on_kill_and_edit.md)

## Description

relaunch-hold-store-and-collectors: ratchet sase-core-revision.txt, add lock-free per-operation hold files, wire relaunch_in_flight into collectors, and invalidate stranded/zombie caches.

## Notes

[2026-12-18T18:54:00Z · sase-209.2] PROPOSED FOLLOW-UP: Flaky monitor settlement test under full-check load — tests/monitor/test_monitor_settlement_recovery.py::test_a_supervisor_killed_while_its_followup_starts_is_settled failed once as NEW in the diff-scoped lane of check run 88b808a7296c3b36a5a2a3c7b8db4834 (host load1 47-86), then passed 47/47 across an isolated rerun and the full 46-test file scope on the unchanged tree; the test has no stranded/zombie/hold coverage and is untouched by this phase. Consider a flake task bead if it recurs.

[2026-12-18T18:54:19Z · sase-209.2] Phase 2 complete and verified: ratcheted sase-core-revision.txt to 941b4303 and rebuilt sase_core_rs (accepts relaunch_in_flight, reports owned/relaunch); added src/sase/bead/relaunch_hold.py (per-operation atomic hold files, acquire/transition/attach/rename/restore/settle/release lifecycle, TUI-liveness and durable-proc liveness with pruning, prompt/agent target extraction); wired relaunch_in_flight into stranded-work and zombie-plan collectors; added hold-aware cache fingerprints to wait_checks targeted reports, ACE stranded cache, and zombie cache; new tests/test_relaunch_bead_hold.py (23 tests) passes plus 113 related stranded/zombie/wait_checks tests. Full just check (run 88b808a7296c3b36a5a2a3c7b8db4834): all lint gates green including symvision; 12 new hold symbols whitelisted under still-open sase-209.3 via Justfile epic-symbol rows; scoped test lane had one KNOWN witnessed core-parity failure and one load-flake in monitor settlement recovery (47/47 green on rerun, recorded as PROPOSED FOLLOW-UP).

[2026-12-18T20:53:20Z · sase-209.2--1] Monitored check b88715cc9c43be4402b38e59376dd934 (started pre-whitelist) reported 12 NEW symvision items in relaunch_hold.py with no owner; on the landed tree (83cb978037) just _lint-symvision passes with the 12 symbols whitelisted under still-open sase-209.3, and sase bead epic-symbols sase-209.2 is clean. Stale failure, no reopen needed.

## Dependencies

- **Depends on:** [sase-209.1](sase-209.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-209.3](sase-209.3.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-209.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-209.2.md) | [sase-209.2](sase-209.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`83cb978`](https://github.com/sase-org/sase/commit/83cb9780372e4b2ab1c01f131f3c71b7352cd003) | feat(bead): durable relaunch hold store, collectors, and cache invalidation (sase-209.2) | [sase-209.2](sase-209.2.md) | 2026-12-18 14:34:56 EST |
