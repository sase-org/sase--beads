# Bead: sase-1va — test\_blocked\_render\_with\_young\_index\_lock\_is\_bounded fails under loaded check lane, passes isolated

[Bead Pages](../README.md) / sase-1va

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1v7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1v7.land.md) · **Size:** large
**Created:** 2026-11-25 19:45:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xo][1] | Same load-sensitive bounded-drain flake family, different test node; kept separate per the do-not-conflate precedent |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xo/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_with_young_index_lock_is_bounded`
- **Repro:** `sase tool run check` (scoped lane, `pytest -n 14 --dist=worksteal`)

Fail: 1 failed, 63678 passed in the `sase tool run check` run
`fb24d94391609bb349dc0b6c9edf1ef9` (test (scoped) 15m40s). The node
fault-injects a fresh sidecar `.git/index.lock` before a 30s blocked render and
asserts cleanup stays under budget; its own comment notes a CPU-starved runner
stretches the owner `/proc`-walk probe past the budget. Host load hit
`load1=133` during the run. Triage verdict: 1 NEW, possible owner sase-xo.
Pass: same node on the unchanged tree in isolation:
`1 passed in 6.30s` (serial, unloaded). Does not reproduce serially; parallel
only, under broad-lane load. Same load-sensitive bounded-drain family as
sase-xo/sase-1us, different node, so filed separately per the do-not-conflate
precedent.

---

\## Flake report

- **Test:** `tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_with_young_index_lock_is_bounded`
- **Repro:** ``

\## Flake report

- **Test:** `tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_with_young_index_lock_is_bounded`
- **Repro:** `sase tool run check` (scoped lane, `pytest -n 14 --dist=worksteal`)

Fail: 1 failed, 63678 passed in the `sase tool run check` run
`fb24d94391609bb349dc0b6c9edf1ef9` (test (scoped) 15m40s). The node
fault-injects a fresh sidecar `.git/index.lock` before a 30s blocked render and
asserts cleanup stays under budget; its own comment notes a CPU-starved runner
stretches the owner `/proc`-walk probe past the budget. Host load hit
`load1=133` during the run. Triage verdict: 1 NEW, possible owner sase-xo.
Pass: same node on the unchanged tree in isolation:
`1 passed in 6.30s` (serial, unloaded). Does not reproduce serially; parallel
only, under broad-lane load. Same load-sensitive bounded-drain family as
sase-xo/sase-1us, different node, so filed separately per the do-not-conflate
precedent.

## Lineage

```mermaid
flowchart TD
    n0["sase-1va: test_blocked_render_with_young_index_lock_is_bounded fails under loaded check lane, passes isolated [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.4][1] | Triage named this as possible owner of bounded drain test failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.4.md

<!-- sase:referenced-by:end -->
