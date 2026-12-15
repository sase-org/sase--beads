# Bead: sase-wf — v1-to-v2 adoption leaves orphaned imported v1 chat files on disk

[Bead Pages](../README.md) / sase-wf

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-w2.land` · **Size:** medium
**Created:** 2026-09-04 04:01:12 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ws][1] | epic sase-ws deleted the adoption machinery this task's remediation assumed and added purge-local-state, the likely new home for the orphaned-chat sweep |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ws/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-w2.4 (epic sase-w2, v2-adoption) as PROPOSED FOLLOW-UP #1; corroborated by sase-w2.land on 2026-09-04 while landing the epic.

When v1-to-v2 adoption refreshes a matched v1 artifact in place and the adopted run has its own v2 chat, the old v1 chat copy (~/chats/<shard>/imported-<name>-<ts>.md) stays on disk with no remaining referrer — its only referrer was the v1 agent_meta.json that adoption rewrote. 338 such files were observed on the wedged machine (kellys_mbp) that motivated the epic.

Remediation: a sweep (likely as part of adoption or a maintenance pass) that reclaims chat files whose only referrer was a v1 agent_meta.json rewritten by adoption. Deletion must be evidence-gated the same way adoption is: only reclaim when the rewritten meta provably pointed at the file and the adopted run's v2 chat is present.

---

\## Bug

- **Location:** `src/sase/agents_sync/v2_import_v1_adoption.py in-place refresh; ~/chats/<shard>/imported-<name>-<ts>.md copies`

Run sase agent sync on a machine with v1-imported agents whose adopted runs carry their own v2 chat; the old imported-*.md chat copies remain on disk unreferenced (338 observed on kellys_mbp)

Unbounded stale chat files accumulate after adoption; duplicate copies of the same run's chat confuse chat browsing and waste disk

## Notes

[2026-09-05T20:46:31Z · sase-ws.land] Context change from epic sase-ws (landed 2026-09-05): the entire agents-sync import leg, including the v1-to-v2 adoption machinery this task's remediation suggested extending, is deleted. The new 'purge-local-state' command (src/sase/agents_sync/purge_local_state.py, commit 2a216eda9) reclaims imported chat files only when a still-present import-origin meta references them via chat_path; the referrer-less orphans this task describes (metas rewritten by the now-deleted adoption) are NOT covered. If this task proceeds, the natural home is a filename-pattern (imported-*.md) referrer sweep in purge-local-state / the deep doctor check, not adoption.

## Lineage

```mermaid
flowchart TD
    n0["sase-wf: v1-to-v2 adoption leaves orphaned imported v1 chat files on disk [closed]"]
```
