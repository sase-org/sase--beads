# Bead: sase-1vs — Profile and restore healthy sase agent persist-cleanup latency

[Bead Pages](../README.md) / sase-1vs

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hf--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hf.md) · **Size:** large
**Created:** 2026-11-27 15:11:38 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [plan:202611/relaunch_cleanup_barrier_race.md][1] | the approved plan that recorded this latency regression and fixed the race around it |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202611/relaunch_cleanup_barrier_race.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `sase agent persist-cleanup` (ACE kill/dismiss persistence proc)

On athena, recent `sase agent persist-cleanup` procs ran 14–55s each (median ~31s). The original `,x` relaunch barrier (`plan:202608/kill_and_edit_prompt_latency.md`) assumed a healthy cleanup takes ~1.5–3s, so a 30s timeout would only fire for a hung supervisor. That assumption no longer holds: four `,x` cleanups in the 2026-11-27 relaunch race all exceeded 30s, and `tui.log` shows the barrier timing out several times a day since at least 2026-11-15.

The race itself is fixed by holding the relaunch until cleanup settles (with a 300s ceiling) and by one forced-reuse wipe retry. This bead is only the latency regression: profile why persist-cleanup now takes tens of seconds (startup, index sync, termination grace, or load) and restore the ~1.5–3s healthy path.

Evidence proc IDs on athena (2026-11-27): `kwycaj6tx9da`, `e2ajaa1p8pn0` (48s, the incident cleanup), `4tpkamx0c58d`, `bphq3bybz5cf`.

Do not change the relaunch barrier or wipe retry here.

---

\## Bug

- **Location:** `sase agent persist-cleanup`

Inspect recent persist-cleanup procs on athena; kwycaj6tx9da, e2ajaa1p8pn0 (48s), 4tpkamx0c58d, and bphq3bybz5cf ran 14-55s (median ~31s) vs the ~1.5-3s the original barrier assumed.

,x relaunches used to abandon a still-running cleanup at 30s; even with the 300s hold, tens-of-seconds cleanups remain a 10x regression from the healthy path.

## References

- [plan:202611/relaunch\_cleanup\_barrier\_race.md](https://github.com/sase-org/sase--plans/blob/main/202611/relaunch_cleanup_barrier_race.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1vs: Profile and restore healthy sase agent persist-cleanup latency [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.mus][1] | Review task beads for real bugs for epic ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md

<!-- sase:referenced-by:end -->
