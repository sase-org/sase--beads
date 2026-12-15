# Bead: sase-t0 — sase artifact read never commits its link rows, so ~45% of recorded read edges are lost

[Bead Pages](../README.md) / sase-t0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.11.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.11.cld/README.md) · **Size:** medium
**Created:** 2026-08-24 14:35:35 EDT · **Closed:** 2026-08-27 09:42:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-t1][1] | both are inflow defects in the same artifact-link write path found in one measurement pass; sase-t1's fix touches the same upsert_row callers |
| related | [bead:sase-ua][2] | the other inflow defect in the same read model; sase-t0 loses read rows before they are committed, this bead loses already-committed rows in the aggregate projection |
| related | research:202608/artifact_link_derivation/artifact_link_derivation__b.md | reports and measures this defect in section 2.1 |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-t1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ua/README.md

<!-- sase:links:end -->

## Description

`sase artifact read` records a `read` link row that is never committed, so the row is
destroyed with the ephemeral workspace and vanishes from the aggregate on the next
rebuild.

Measured on 2026-08-24 at `cbea4f23b`: the project read log
(`~/.sase/projects/gh_sase-org__sase/artifact_reads.jsonl`) holds 145 events with
`recorded_link: true`, covering 140 distinct `(agent, ref)` pairs. The live link graph
holds **78** read rows. 63 recorded pairs (45%) have no durable row; 56 of them are
`plan:` targets.

Root cause: `handle_link_add` (`src/sase/artifact_cli/link_ops.py:158`) calls
`store.upsert_row(...)` **and then** `_persist_link_mutation(...)` ->
`persist_artifact_link_graph_mutation`, which commits each sidecar it changed.
`_record_read_link` (`src/sase/artifact_cli/read.py:243`) calls `store.upsert_row(...)`
and stops. `persist_artifact_link_graph_mutation` has exactly two call sites, both in
`link_ops.py`.

The row therefore lands only in the ephemeral workspace's clone of the sidecar working
tree. `upsert_row` finishes by calling `rebuild_aggregate()`, documented as "rebuild
``artifact-links.json`` from sidecar JSON plus bead events" - a full rescan of the
current working tree. The next agent, in a different workspace whose sidecar clone was
just fast-forwarded to origin, rebuilds from a clean checkout and the uncommitted rows
disappear from the machine-local aggregate too. The rows that survived are the ones
whose workspace happened to run a `link add` or a projection commit afterward.

This is hazard #1 of the original design (`research:202608/artifact_link_graph/artifact_link_graph.md`,
"index silently uncommitted") re-emerging on the write path that generates 57% of all
link volume.

The naive fix is to call `persist_artifact_link_graph_mutation` from `_record_read_link`.
That is probably correct but deserves one design decision first: reads run ~37/day and
would each produce a sidecar commit and push, so consider batching the persist at turn
end (the finalizer already commits sidecars) rather than per read.

Add a doctor counter comparing `recorded_link: true` events against durable rows so the
leak cannot silently return.

---

\## Bug

- **Location:** `src/sase/artifact_cli/read.py:243 _record_read_link`

Measured at `cbea4f23b`, 2026-08-24:

\```bash
python3 - <<'PY'
import json
P="~/.sase/projects/gh_sase-org__sase/artifact_reads.jsonl"
ev=[json.loads(l) for l in open(__import__("os").path.expanduser(P)) if l.strip()]
rec=[e for e in ev if e.get("recorded_link")]
pairs={(e["agent_name"], e["ref"]) for e in rec}
print("recorded events:", len(rec), "distinct pairs:", len(pairs))
PY
sase artifact link list -j -l 0 | python3 -c "import json,sys; r=json.load(sys.stdin); print('read rows:', sum(1 for x in r if x['relation']=='read'))"
\```

Output: 145 recorded events / 140 distinct `(agent, ref)` pairs against 78 durable read
rows. 63 pairs (45%) have no row.

Then confirm the write path never persists:

\```bash
grep -rn "persist_artifact_link_graph_mutation" src/sase | grep -v "def persist"
\# only src/sase/artifact_cli/link_ops.py:154,158 - never read.py
\```


Silently destroys 45% of the highest-volume automatic link writer's output, so the artifact link graph under-reports what agents actually read; also makes any future derived-link work leak the same way.

## Notes

[2026-08-27T13:42:02Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. _record_read_link (src/sase/artifact_cli/read.py:251) now calls store.upsert_row(row) and then append_artifact_link_outbox_entry(...), and src/sase/workflows/commit/workflow_publication.py drains that outbox at publication time (_ARTIFACT_LINK_OUTBOX_STEP = 'drain_artifact_link_outbox', _drain_artifact_link_outbox_for_agent at lines 127/170/179 -> drain_artifact_link_outbox). That is the deferred/batched persist this bead preferred over one sidecar commit and push per read at ~37 reads/day. The requested leak detector also shipped: link_health.py now reports read_events, recorded_read_events, durable_read_rows, durable_store_rows, durable_sidecar_rows and aggregate_rows, and calls inspect_artifact_link_outbox (line 179) for queued/dropped counts. sase_chop_artifact_link_backfill.py drains it on a schedule too.

## Lineage

```mermaid
flowchart TD
    n0["sase-t0: sase artifact read never commits its link rows, so ~45% of recorded read edges are lost [closed]"]
```
