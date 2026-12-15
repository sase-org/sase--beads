# Bead: sase-1wm — macOS CI flake: ob lock-wait diagnostics asserts probes: 4

[Bead Pages](../README.md) / sase-1wm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.hs--2` · **Size:** small
**Created:** 2026-12-05 19:45:12 EST · **Closed:** 2026-12-06 11:20:35 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-sy][1] | same descendant CI run leftover after meet_route went green |
| related | [bead:sase-1wn][2] | two independent macOS flakes on bob-cli CI run 47584246809 |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/bob-cli-sy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wn/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `native::ob::tests::diagnostics_notify_on_contention_and_once_at_the_terminal_outcome`
- **Repro:** `cargo test -p bob-obsidian --lib diagnostics_notify_on_contention_and_once_at_the_terminal_outcome`

The assertion requires a timeout event with `probes: 4` after a 325ms wait. On macOS CI job 145875588780 (run 47584246809 @ bb733114, which contains meet_route fixture 29654ba9) the waiter timed out after 356ms with 3 probes:

\```
bob: waiting for another vault maintenance run; owner pid=43645 ... held for 334 ms (Alive)
bob: timed out waiting for vault lock after 356 ms (3 probes)
assertion failed: matches!(events.get(1), Some(LockWaitEvent::TimedOut { waited, probes: 4 }) if *waited >= Duration::from_millis(325))
\```

Same SHA passed Ubuntu `test (ubuntu-latest)` in 14m5s (job 145875588834). Failure is load-sensitive probe counting, not the meet_route pandoc stub. Serial vs parallel on macOS was not re-run locally (no macOS runner in this turn).

---

\## Flake report

- **Test:** `native::ob::tests::diagnostics_notify_on_contention_and_once_at_the_terminal_outcome`
- **Repro:** `cargo test -p bob-obsidian --lib diagnostics_notify_on_contention_and_once_at_the_terminal_outcome`

\## Flake report

- **Test:** `native::ob::tests::diagnostics_notify_on_contention_and_once_at_the_terminal_outcome`
- **Repro:** `cargo test -p bob-obsidian --lib diagnostics_notify_on_contention_and_once_at_the_terminal_outcome`

The assertion requires a timeout event with `probes: 4` after a 325ms wait. On macOS CI job 145875588780 (run 47584246809 @ bb733114, which contains meet_route fixture 29654ba9) the waiter timed out after 356ms with 3 probes:

\```
bob: waiting for another vault maintenance run; owner pid=43645 ... held for 334 ms (Alive)
bob: timed out waiting for vault lock after 356 ms (3 probes)
assertion failed: matches!(events.get(1), Some(LockWaitEvent::TimedOut { waited, probes: 4 }) if *waited >= Duration::from_millis(325))
\```

Same SHA passed Ubuntu `test (ubuntu-latest)` in 14m5s (job 145875588834). Failure is load-sensitive probe counting, not the meet_route pandoc stub. Serial vs parallel on macOS was not re-run locally (no macOS runner in this turn).

## Notes

[2026-12-06T16:20:35Z · bob-cli-us.1--2] Filed in the wrong project: this is a bob-cli test bug (bobs-org/bob-cli), not a sase bug; worked and verified under bob-cli epic phase bob-cli-us.1. Not a flake but near-deterministic on macOS runners: real thread::sleep overshoots there (3 probes in 337-473 ms vs the 325 ms budget), so the asserted probe count varied (baseline loop 47651615560: 28/30 fail). Fixed by ba9618177 "test(ob): drive lock-wait diagnostics with a fake clock" (real lock contention, fake clock via acquire_lock_waiting_with_clock; asserts sleeps [150,150,25], probes 4, waited == 325 ms). macOS 30x loops: 47655809142 and 47657959537 60/60 passing, 47661897652 30/30 passing. Green release dry run on f0e1dbca6 (contains ba9618177): https://github.com/bobs-org/bob-cli/actions/runs/47666049423 (lint, Ubuntu, macOS, package all green; guard GO, bob-obsidian 0.6.0 -> 0.7.0).

## Lineage

```mermaid
flowchart TD
    n0["sase-1wm: macOS CI flake: ob lock-wait diagnostics asserts probes: 4 [closed]"]
```
