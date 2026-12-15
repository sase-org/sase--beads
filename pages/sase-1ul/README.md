# Bead: sase-1ul — Remote-attention dismissals are lost once compaction archives the dismissed row

[Bead Pages](../README.md) / sase-1ul

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md) · **Size:** medium
**Created:** 2026-11-21 07:33:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ur][1] | Both change reconcile_remote_attention_inbox in src/sase/dispatch/attention_inbox.py; coordinate edits |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ur/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `sase-core notifications compaction (crates/sase_core/src/notifications/store.rs) + src/sase/dispatch/attention_inbox.py:reconcile_remote_attention_inbox`

Proposed by phase sase-1tz.4.1.3 (attention_key) note #2; filed by the sase-1tz.4.1 land agent.

Root cause: sase-core notification compaction archives a dismissed row once its latest
activity is older than 3 days (moves it to `notifications-archive.jsonl`). The
remote-attention reconciler (`reconcile_remote_attention_inbox` in
`src/sase/dispatch/attention_inbox.py`, via sase-core `reconcile_notification_rows`)
only consults the live `notifications.jsonl`. So when a remote request is still pending at
the same revision after its dismissed row was archived, the next reconcile recreates the
row as a fresh, unread, undismissed row. A user dismissal therefore only sticks for its
revision while the row is still in the live store.

Evidence (athena, read-only, 2026-11-20): notification id
`23bf34b3-82d3-5d60-a9bf-f4e207c9172f` appears twice in `notifications-archive.jsonl`
for one revision (archived, recreated, dismissed again).

Repro sketch: dismiss a remote-attention row for a still-pending request; age it past the
3-day archive window and run compaction; run the remote-attention reconcile with the
same revision; the row comes back unread.

This predates epic sase-1tz.4.1 (the old per-revision key had the same gap); the epic's
stable `(origin, request_id)` key does not change it.


Users see remote-attention rows they already dismissed come back as unread every few
days while the remote request stays pending, which undercuts sase-168.1's "dismissal
sticks for its revision" guarantee. Fix belongs in sase-core: either keep dismissed rows
owned by an inventory reconciler in the live store while their request is still listed,
or record a dismissal tombstone that reconcile consults. Then move the sase pin.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ul: Remote-attention dismissals are lost once compaction archives the dismissed row [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
