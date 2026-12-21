# Bead: sase-221.6 — Deploy on athena and cancel the wedged toobig-bh batch

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.6` · **Size:** small
**Created:** 2026-12-21 11:57:05 EST · **Closed:** 2026-12-21 15:13:18 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

athena-cutover: verify every phase landed, inspect the live toobig batch and coordinator state, then propose one human-approved gate that deploys sase, bugyi-chops, and the chezmoi config before cancelling toobig-bh and dry-running the job. Commit-free by design: it only runs and verifies commands, and the global install is human-only.

## Notes

[2026-12-21T19:02:52Z · sase-221.6] INSPECTION: All five predecessor phases closed. Landed on origin/master: sase 36def9cf36 wait-fail-fast, 1e0a539e6d coordinator-swap, f533b0bd82 batch-cli, a024bf1e32 split-macro, workspace HEAD def619b3eb; bugyi-chops ede093f worst-first queue; chezmoi 7d0a4f79 10m/max_proposals 1. Live ~/.config/sase/sase_athena.yml already matches. Not deployed: primary sase /home/bryan/projects/github/sase-org/sase is 4 behind origin/master (global sase 0.19.0+774.gf533b0bd8 from that checkout); primary bugyi-chops still 5828753 while GitHub master is ede093f. Live toobig-bh batch 20261221T071255_464399 open, 8 launched / 53 remaining; coordinator PID 3451766 alive since 07:13 and stale (started.json has no swap_generation). One WAITING agent toobig-bh.publication_planning.0 (pid 2101695, lean-wait) parked on dismissed toobig-bh.publication_replay_recovery_apply.0. Worst file still src/sase/ace/tui/modals/statistics_pane_rendering.py 965 lines. Staging one human gate to pull+install-dev, chezmoi-apply, cancel toobig-bh, stop the stale coordinator, clear waiters, and dry-run toobig_split[sase].

[2026-12-21T19:32:13Z · sase-221.6--1] FAILURE: Approved cutover gate custom-75af97c6-b45f-4bad-8f1e-ba1badcb0f65 failed at `sase axe batch cancel` (exit -15 SIGTERM) after persisting cancellation. Deploy succeeded: primary sase def619b3eb (global 0.19.0+778.gdef619b3e); bugyi-chops 5828753→ede093f live editable 0.6.0; chezmoi apply no-op. Batch 20261221T071255_464399 status=cancelled reason="toobig_split fix cutover" (53 units cancelled, 8 previously launched); `sase axe batch list` empty; coordinator 3451766 gone; cancel-time coordinator 3158846 booted swap_generation 227 and exited complete. Leftover WAITING agent toobig-bh.publication_planning.0 (PID 2101695, lean-wait since 13:47) still holds the toobig- inhibit. Unforced dry-run skipped as inhibited by that waiter. Forced dry-run (-n -V -f) proposed exactly one file, src/sase/ace/tui/modals/statistics_pane_rendering.py (965 lines), wait_on null, no %wait, worst-first. Staging a remainder gate to dismiss the waiter and unforced-dry-run. Parent epic sase-221 left open.

[2026-12-21T20:13:00Z · sase-221.6--2] PROPOSED FOLLOW-UP: dry-run toobig_split writes cooldown ledger — cutover verification dry-runs at 19:30:20Z and 19:39:28Z recorded statistics_pane_rendering.py at the same hash, so the first live tick marked it cooled and launched snipstop_facade.py

[2026-12-21T20:13:18Z · sase-221.6--2] Remainder gate custom-489283d0 dismissed leftover waiter toobig-bh.publication_planning.0 (PID 2101695) and unforced dry-run at 19:39:28Z proposed exactly one file, src/sase/ace/tui/modals/statistics_pane_rendering.py (965 lines), with no %wait and no inhibit. Reverified: bugyi-chops primary HEAD ede093f matches origin/master (editable 0.6.0); sase primary still def619b3eb (global 0.19.0+778.gdef619b3e), 2 unrelated commits behind later origin/master (e5749d15ae, 0e140835f4); live sase_athena.yml run_every 10m and max_proposals 1; sase axe batch list empty (no toobig-bh); coordinator PID 3451766 gone; publication_planning.0 and PID 2101695 gone; no toobig- WAITING/RUNNING agents. Live toobig-bi.snipstop_facade.0 is QUEUED (chop_run 20261221T143959) after cooldown skipped the twice-dry-run file; current unforced dry-run skips as inhibited by that member. epic-symbols: no leftovers. Parent sase-221 left open.

## Dependencies

- **Depends on:** [sase-221.1](sase-221.1.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-221.2](sase-221.2.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-221.3](sase-221.3.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-221.4](sase-221.4.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-221.5](sase-221.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-221.6.md) | [sase-221.6](sase-221.6.md) | 0 |
