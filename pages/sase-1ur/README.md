# Bead: sase-1ur — Delete the remote-attention per-revision legacy migration once no host holds legacy rows

[Bead Pages](../README.md) / sase-1ur

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md) · **Size:** small
**Created:** 2026-11-21 07:34:39 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ul][1] | Both change reconcile_remote_attention_inbox in src/sase/dispatch/attention_inbox.py; coordinate edits |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ul/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by phase sase-1tz.4.1.3 (attention_key) note #3; filed by the sase-1tz.4.1 land agent.

Delete the one-time remote-attention legacy migration once no host still holds an
undismissed per-revision row. In `src/sase/dispatch/attention_inbox.py` that means:
- the supersede/fold branch in `reconcile_remote_attention_inbox`, commented at about
  line 215 as removable once no host has legacy rows;
- `_legacy_rows_by_identity`;
- `_inherit_legacy_browsing_state`;
- their tests in `tests/test_dispatch_attention_inbox_legacy.py`.

Gate: after the human installs the epic, the first TUI refresh dismisses every
per-revision row for a pending request with the reversible marker, and compaction
archives those rows 3 days later. Before deleting anything, run the jq census recorded
on sase-1tz.4.1.3 note #1 on athena and apollo (`ssh apollo`). It must show 0 live
remote-attention rows whose `dedup_key` has 4 colon-separated fields
(`remote-attention:{origin}:{request_id}:{revision}`).


Epic sase-1tz.4.1 had to ship the migration and could not remove it: removal depends on
post-install live state on athena and apollo, and the epic treated live hosts as
read-only with install left to the human. The code is harmless meanwhile, because it is
a no-op once no legacy rows remain.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ur: Delete the remote-attention per-revision legacy migration once no host holds legacy rows [ready]"]
```
