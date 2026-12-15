# Bead: sase-1b3 — Fleet owner snapshot stays frozen until index gc and a gateway restart

[Bead Pages](../README.md) / sase-1b3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.7.4.land` · **Size:** large
**Created:** 2026-09-27 06:43:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1aq.4][1] | Phase sase-1aq.4 note #1 proposed this frozen owner-snapshot defect |
| related | [bead:sase-1mg][2] | Both concern stale agent listings; this report is the local CLI post-index launch path, not the frozen fleet snapshot |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1aq/sase-1aq.4.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1mg/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `fleet owner snapshot refresh (rebuilt only after sase agent index gc and a gateway restart)`

On 2026-09-26, during sase-1aq.4's live Apollo snapshot proof, the owner snapshot stayed frozen for 45+ minutes. It omitted 4 live rows, including 45-minute-old agent sase-1af.5.1, while the summary freshness read aging/partial-false. The snapshot rebuilt only after `sase agent index gc` plus a gateway restart. This landing did not re-run that live case. Later catalog-overlay work serves fresh launches before a rebuild; it does not explain a whole snapshot staying frozen.

Viewers keep a stale fleet until someone restarts the gateway, so live rows disappear from remote and owner catalogs.

---

\## Bug

- **Location:** `fleet owner snapshot refresh`

On 2026-09-26 Apollo's owner snapshot omitted 4 live rows, including 45-minute-old sase-1af.5.1, while summary freshness read aging/partial-false. It rebuilt only after sase agent index gc and a gateway restart. Reported by sase-1aq.4 note #1.

Viewers miss live fleet rows until a manual index gc and gateway restart.

## Lineage

```mermaid
flowchart TD
    n0["sase-1b3: Fleet owner snapshot stays frozen until index gc and a gateway restart [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.final][1] | Check fleet reliability bead status for research.46 consolidation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md

<!-- sase:referenced-by:end -->
