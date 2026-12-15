# Bead: sase-1b4 — Live fleet row reports status FAILED while status\_bucket is running

[Bead Pages](../README.md) / sase-1b4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.7.4.land` · **Size:** large
**Created:** 2026-09-27 06:44:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1aq.4][1] | Phase sase-1aq.4 note #2 proposed this status versus status_bucket defect |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1aq/sase-1aq.4.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `fleet row status versus status_bucket for a live RUNNING agent`

On 2026-09-26, during sase-1aq.4's live Apollo proof, the remote row for live RUNNING agent 1z had status=FAILED while status_bucket=running, liveness=alive, and owner_status=true, which matched the owner's RUNNING row. This landing did not re-run that live case.

A viewer that trusts status reads a healthy live agent as failed.

---

\## Bug

- **Location:** `fleet row status versus status_bucket`

On 2026-09-26 the remote row for live RUNNING agent 1z had status=FAILED while status_bucket=running, liveness=alive, and owner_status=true, matching the owner RUNNING row. Reported by sase-1aq.4 note #2.

A viewer that trusts status treats a healthy live agent as failed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1b4: Live fleet row reports status FAILED while status_bucket is running [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.final][1] | Check fleet reliability bead status for research.46 consolidation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md

<!-- sase:referenced-by:end -->
