# Bead: sase-12v — Waiter agent fails with NameCollisionError at wake after a long wait, and nothing retries it

[Bead Pages](../README.md) / sase-12v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.5.final` · **Size:** large
**Created:** 2026-09-18 08:30:06 EDT · **Closed:** 2026-11-01 14:22:39 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1el][1] | Same NameCollisionError class on a successor launch for a reserved agent name |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1el/README.md

<!-- sase:links:end -->

## Description

The sase-11l.6 waiter waited 41 hours; when its dependency epic sase-11l.5.1 was manually closed at 2026-09-18 06:18 EDT it woke and immediately failed with NameCollisionError: agent name 'sase-11l.6' is already taken, requiring a manual epic relaunch at 06:21. The week's notification history shows the same failure class on 08-03 and 08-14. Root cause not yet diagnosed - plausibly a stale name reservation from the original launch or a prior shell surviving in the registry - but the pattern is clear: the longer a waiter sleeps, the likelier its wake-time launch collides, and a wake-time failure has no automatic retry, so long waits convert into permanent stalls that look like ordinary WAITING rows until someone digs.

---

\## Bug

- **Location:** `agent launch name reservation / waiter wake path (exact locus undiagnosed)`

Let a %w waiter outlive its original launch context by many hours, then satisfy its dependency; wake launch fails NameCollisionError (sase-11l.6 after 41h, 2026-09-18 06:18 EDT; prior on 08-03 and 08-14)

Long-waiting epic dependents die at the exact moment they become runnable, silently re-stalling the epic a human just unblocked

## Notes

[2026-11-01T19:22:39Z · sase-1pu.land] Resolved by epic sase-1pu phase sase-1pu.2, commit 188073fe06 (tests only; no runner change was needed). The current production refresh claim rebuilds a stale owner that exists only in the registry, keeps the waiter's name, and launches it exactly once. A live foreign owner is still refused. Real-registry regressions in tests/test_run_agent_wait_name_refresh_recovery.py cover: a simulated 41h wait with source refresh, a wake without a source update, refusal of a live foreign owner, and session-attach payload replay. The tests also check that bead, clan, workspace, dependency, and wait metadata survive. The sase-1pu lander reran this module on master 71827cfecc: 4/4 passed. Caveat: the historical Sept 18 traceback is unavailable, so this synthetic stale-owner case cannot be proven to be that exact failure. A recurrence should be filed as a new bead with its traceback. sase-1el (monitor-start collision) stays separate, since no shared cause was shown.

## References

- file:explicit:1eb45f0014c7519cc6731e74

## Lineage

```mermaid
flowchart TD
    n0["sase-12v: Waiter agent fails with NameCollisionError at wake after a long wait, and nothing retries it [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: backlog epic chain seed outcome/reopen check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md

<!-- sase:referenced-by:end -->
