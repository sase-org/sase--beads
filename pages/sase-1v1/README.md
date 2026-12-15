# Bead: sase-1v1 — Staged-monitor owner index entries outlive dismissed held members

[Bead Pages](../README.md) / sase-1v1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ux.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md) · **Size:** medium
**Created:** 2026-11-22 15:35:02 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ra.8][1] | Active phase settling orphaned/held staged monitors; must keep the owner-index custody rule this fix touches |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ra/sase-1ra.8.md

<!-- sase:links:end -->

## Description

Listed as an out-of-scope follow-up in epic sase-1ux's plan
(plan:202611/failed_clan_visibility.md, "Owner-index leaks"); filed by the sase-1ux land
agent after re-verifying on athena.

Root cause (from source): `cleanup_staged_monitor(held=True)` in
`src/sase/monitor/start_stage_cleanup.py` deliberately keeps the staged-owner index
(`~/.sase/staged-monitor-owners/<monitor_id>.json`) so `sase agent readopt` can find the
held member (custody rule from sase-1rg.8, commit 956310b7ad). The only deletions are
`clear_staged_owner_index` on successful adoption (`start_launch.py`,
`_start_stage_adopt_proc.py`) and on non-held discard. When a held member is later
dismissed or its artifact dir is removed, nothing clears its owner-index entry.

Evidence on athena, 2026-11-22: 6 entries exist; 4 point at member artifact dirs that no
longer exist (`0yn961767pq8`, `4mbt06rp80w2`, `k0jynj8q7ygf`, `xsf0de5y1fjf`, the last
being incident member `tailnet-1e.6.1.8--mon-0`). The other 2 (`sase-1r2.6--mon-2`,
`1dt--mon`) are live held stages and must stay.

Fix shape: clear the owner index when a held member is dismissed or purged, and/or have
housekeeping sweep entries whose `artifacts_dir` is gone. Keep the readopt custody rule:
never delete the entry for a held member that still exists.

---

\## Bug

- **Location:** `src/sase/monitor/start_stage_cleanup.py (held branch keeps index); src/sase/monitor/staged_owner.py (clear_staged_owner_index)`

Stage a monitor, let the starter fail so cleanup_staged_monitor(held=True) runs, then dismiss or delete the held member's artifact dir. ~/.sase/staged-monitor-owners/<monitor_id>.json remains forever, pointing at a missing artifacts_dir.

Unbounded small-file leak in ~/.sase and stale readopt lookups that point at members that no longer exist.

## Lineage

```mermaid
flowchart TD
    n0["sase-1v1: Staged-monitor owner index entries outlive dismissed held members [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 1 |
| read-by | [agent:sase-1ux.land][3] | Verify link and status after timed-out command | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md

<!-- sase:referenced-by:end -->
