# Bead: sase-1r6 — test\_muse\_invoke\_survives\_a\_provider\_the\_watchdog\_had\_to\_kill misses provider\_teardown\_stall.json after 300s under the loaded check lane, passes in isolation

[Bead Pages](../README.md) / sase-1r6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1r5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r5.1.land/README.md) · **Size:** large
**Created:** 2026-11-04 10:14:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16i][1] | Closed sibling: the Muse teardown watchdog behavior this test exercises |
| related | [bead:sase-1r5.1.4][2] | Proposing phase whose check run observed the failure |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16i/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1r5/sase-1r5.1.4.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/llm_provider/test_completion_watchdog_streams.py::test_muse_invoke_survives_a_provider_the_watchdog_had_to_kill`
- **Repro:** `sase tool run check (xdist scoped lane under host load)`

Proposed by sase-1r5.1.4 (epic sase-1r5.1 phase "network-git-and-lease-adopt") as a
PROPOSED FOLLOW-UP and triaged by the sase-1r5.1 land agent.

- Failed once during `sase tool run check` in the 17-minute xdist scoped lane on
  2026-11-04 (phase sase-1r5.1.4 verification). The test hung for 300.18s and then failed
  because `provider_teardown_stall.json` was never written.
- An isolated serial rerun on clean HEAD passed. The phase's diff (credential retries in
  SDD network git and the operational-lease fetch) does not touch llm_provider,
  the completion watchdog, or Muse.
- Observed fail rate: 1 failure in 2 runs (1/1 under the loaded parallel lane, 0/1 run
  serially in isolation). The epic's later `just check` runs (sase-1r5.1.5 and the land
  agent's run f124f37f1c8aaf42489f17bfaf428899) passed.
- Looks load-sensitive: the stall marker is written by a provider the watchdog had to
  kill, so a slow provider start under xdist load may miss the marker before the kill.
  Related but distinct closed beads: sase-16i (the teardown watchdog reaped Muse providers
  in production) and sase-1k0 (a different loaded-lane watchdog test).

## Lineage

```mermaid
flowchart TD
    n0["sase-1r6: test_muse_invoke_survives_a_provider_the_watchdog_had_to_kill misses provider_teardown_stall.json after 300s under the loaded check lane, passes in isolation [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1r5.1.land][1] | Check whether links and status applied after timeout | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r5.1.land/README.md

<!-- sase:referenced-by:end -->
