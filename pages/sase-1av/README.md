# Bead: sase-1av — Remote attention inventory poll reads only the first page per host; next\_cursor is never followed

[Bead Pages](../README.md) / sase-1av

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.land` · **Size:** large
**Created:** 2026-09-27 02:07:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-168][1] | sase-168 fixed the 200-row inventory cap and made the reconciler treat has_more pages as incomplete; this task finishes the paging |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-168/README.md

<!-- sase:links:end -->

## Description

The viewer's remote attention inventory poll never pages past the first inventory page per host; see the bug body for the reproduction and proposed fix.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agents/_remote_attention.py:_poll_fleet_attention_inventory`

Proposed by phase bead sase-1aq.10.7.5.5 (note #1, 2026-09-27) during the sase-xe ancestor landing; originally sase-168 follow-up 1 and sase-xe.16.11.7 note #5, whose owning epics are now closed.

Reproduced by reading master 19abe261d4: `_poll_fleet_attention_inventory` (src/sase/ace/tui/actions/agents/_remote_attention.py:268) calls `fetch_remote_attention_inventory(cache_only=...)` with no `cursor`, so each poll reads only the first page (`_INBOX_PAGE_LIMIT`) per host. `fetch_remote_attention_inventory` (src/sase/dispatch/attention_inbox.py:~99) already accepts `cursor`, and the gateway returns `page.has_more` / `page.next_cursor`, but nothing follows them. The only mitigation is `_payload_is_fresh_complete` (attention_inbox.py:465), which refuses to settle absences when `has_more`/`next_cursor` is set. That stops wrong auto-dismissals but never mirrors rows past page one.

Fix: follow `next_cursor` per host until `has_more` is false, or up to a bounded page budget, before reconciling. Check whether the federated inventory read can carry a per-host cursor, or whether that needs a sase-core federation change.


Hosts with more than one page of actionable attention rows are only partly mirrored into the viewer's durable inbox. Attention items past page one never raise notifications on the controller.

## Lineage

```mermaid
flowchart TD
    n0["sase-1av: Remote attention inventory poll reads only the first page per host; next_cursor is never followed [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.cld][1] | Research remote attention first-page-only bug for fleet data path report | 1 |
| read-by | [agent:research.46.final][2] | Check fleet reliability bead status for research.46 consolidation | 1 |
| read-by | [agent:research.6j.cld][3] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
