# Bead: sase-so.4 — Deploy and exercise the repaired chop end to end

[Bead Pages](../README.md) / [sase-so](README.md) / sase-so.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0c6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0c6.md) · **Assignee:** `sase-so.4` · **Size:** xsmall
**Created:** 2026-08-24 07:02:27 EDT · **Closed:** 2026-08-24 09:22:22 EDT
**Plan:** [202608/toobig\_split\_identity\_tribe.md](https://github.com/sase-org/sase--plans/blob/main/202608/toobig_split_identity_tribe.md)

## Description

rollout_verification: install the ordered releases and capture dry-run plus live evidence for names, tribe membership, and skips.

## Notes

[2026-08-24T13:21:26Z · sase-so.4] PROPOSED FOLLOW-UP: Admission coordinator liveness checks sidecar.json pid, not started.json — a restarted coordinator (here pid 2704041 vs sidecar 18405) looks dead while still holding the typed-launch flock, so the next toobig_split dry-run/live run blocks in dispatch_typed_launch_request until the stuck process is SIGTERM’d.

[2026-08-24T13:21:45Z · sase-so.4] PROPOSED FOLLOW-UP: Detached launch-admission coordinator can busy-loop at 99% CPU in find_named_agent/_find_named_dismissed_bundle JSON decode when a later unit waits on a planned identity that never launched (pre-fix unit-2 dispatched as split_file.tests.test_query_profile.0).

[2026-08-24T13:22:02Z · sase-so.4] PROPOSED FOLLOW-UP: Live skip-promotion drill when no toobig- clan is active — this rollout batch had 4/4 files still >=700 at %if so inhibit_if correctly forbade a second overlapping swarm; phase-2 tests cover the skip→promote path.

[2026-08-24T13:22:22Z · sase-so.4] Verified ordered installs in the uv-tool env (sase f7595ad53, sase-core 1d3c9c6e5, bugyi-chops 0.7.0@22b3db5). Doctor OK. Dry-run 20260824T091654_613516: raw keyed basename+toobig-@+%if, preview toobig-3w.<basename>.0 with tribe=chop. Live scheduled run 20260824T091645_021963 admission complete 4/4 launched as toobig-3w.test_*.0, clan_tribe=chop, unit-1 declarer, joiners kept clan (not @default). Skip not live-exercised: all four files still over the 700-line floor and a toobig- clan is active.

## References

- file:explicit:f4b915a11af0220779d7a780
- file:explicit:6ed62262eed3462ece37f57b
- file:explicit:87304df86f887170dff4072d
- file:explicit:7280ec0b33719d01a2fa8a96
- file:explicit:a6500a0345857b0ce270ccb3

## Dependencies

- **Depends on:** [sase-so.2](sase-so.2.md) ✓ · ⧖ 2026-08-24
- **Depends on:** [sase-so.3](sase-so.3.md) ✓ · ⧖ 2026-08-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-so.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-so.4/README.md) | [sase-so.4](sase-so.4.md) | 0 |
