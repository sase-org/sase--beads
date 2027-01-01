# Bead: sase-2am — Artifact index trusts rows written by an older sase process, so fields added by an update stay null

[Bead Pages](../README.md) / sase-2am

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.land/README.md) · **Size:** medium
**Created:** 2027-01-01 07:17:28 EST

## Description

Reported by phase `sase-29t.1.5` (note 4) as "`sase agent list -j` shows `agent_role` and `role_grant` as null". The `sase-29t.1` land agent found the cause.

The artifact index decides that a row is current by comparing file signatures only. It does not know which build wrote the row. A long-lived process that started before an update keeps writing rows without the fields that the update added. Because the signatures match, every newer reader trusts those rows, with `freshness=cached` and with `revalidate`.

**Seen on athena on 2027-01-01:**

- All 11 unfinished `ace-run` rows with an `agent_role` on disk had none in the index, and the signature of each row was current.
- Three processes still used a deleted `sase_core_rs` library: the TUI (started Dec 30), `sase service run` (Dec 31 19:24) and a federation worker (Dec 26).
- A new index built from the same files with the installed build returned both fields.

Restarting the old processes stops new bad rows. It does not repair existing ones: a row stays wrong until one of its files changes.

**Suggested fix:** store a projection revision on each row and treat a lower one as stale. Raise it whenever the scan record gains a field. Raising `AGENT_ARTIFACT_INDEX_SCHEMA_VERSION` is not enough on its own, because an old process that opens the index writes its own version back. Check the cost of the first refresh after an update on a large index (athena's is 477 MB).

`model_pacing` and `escalation_lineage` were added the same way, without a version change.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_scan/index/selection.rs and refresh.rs (row freshness), storage.rs (row writes)`

Build an index over one artifact directory whose agent_meta.json has agent_role. Remove agent_role from that row's record_json, as an older writer would leave it, and keep the signatures. Query with record_shape=list and freshness=revalidate: agent_role is still null.

sase agent list -j, cached sase agent load and index-backed views show missing values for new fields after an update. Saved agent records and capacity accounting are not affected.

## Lineage

```mermaid
flowchart TD
    n0["sase-2am: Artifact index trusts rows written by an older sase process, so fields added by an update stay null [open]"]
```
