# Bead: sase-ua — artifact-links.json aggregate is 231 rows stale and drops every agent/cites/read row, so sase-tw.13's linked:/relation:/artifact: filters are dead

[Bead Pages](../README.md) / sase-ua

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.16.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.16.cld/README.md) · **Size:** large
**Created:** 2026-08-26 12:55:50 EDT · **Closed:** 2026-10-26 13:47:30 EDT

## Previously Closed

> ↺ Closed 2026-09-18T16:14:03Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-27T08:59:11Z by a +1 from @sase-1aq.10.7.5.7.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-t0][1] | the other inflow defect in the same read model; sase-t0 loses read rows before they are committed, this bead loses already-committed rows in the aggregate projection |
| related | [bead:sase-u9][2] | the likely upstream cause: an artifact_link_backfill chop whose job 4 has no time budget cannot finish the reconciliation job that keeps this aggregate converged |
| related | research:202608/cross_tab_artifact_links.md | the aggregate-staleness defect this report found while measuring; section 1.4 carries the measurements and section 6.2 records that it blocks the Agents-tab adapter |
| related | research:202608/link_rail_every_tab/link_rail_every_tab__b.md | the aggregate-staleness defect this report found while measuring; section 1.4 carries the measurements and section 6.2 records that it blocks the Agents-tab adapter |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-t0/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u9/README.md

<!-- sase:links:end -->

## Description

The machine-local artifact-link read model
(`~/.sase/projects/gh_sase-org__sase/artifact-links.json`) is 231 rows behind the store,
and the missing rows are not a random tail: they are **100% of the agent-endpoint rows,
100% of `cites`, and 100% of `read`**. Consumers read that file with no freshness check,
so the entire agent half of the artifact-link graph is invisible in the TUI and in
`sase agent search`.

Measured on 2026-08-26 at `f4b827af6`:

| | store (`sase artifact link list -l 0`) | on-disk aggregate |
| --- | --- | --- |
| rows | 1262 | 1031 |
| `agent:`-sourced | 230 | **0** |
| `cites` | 142 | **0** |
| `read` | 88 | **0** |
| `agent:` anywhere (source or target) | 230 | **0** |

The 231 missing rows were created between 2026-08-13 and 2026-08-26; 87 of them predate
today, so this is a class omission, not a minutes-old lag.

**The rebuild logic is correct; the file is simply never rebuilt.** A read-only dry run
from this workspace produces the right answer:

\```
resolve_artifact_link_store().preview_aggregate()
  -> 1261 rows: plan 542, bead 334, agent 230, research 150, file 5
     implements 542, related 353, cites 142, derives-from 136, read 88
resolve_artifact_link_store().load_aggregate()
  -> 1031 rows: plan 542, bead 334, research 150, file 5   (no agent, no cites, no read)
\```

So `artifact-links.json` is only rewritten as a side effect of a link mutation in
whichever workspace happens to perform one, plus the hourly `artifact_link_backfill`
chop's reconciliation job. Neither has produced a correct file for at least 13 days, and
no consumer validates freshness before reading.

\## Who it hurts

`load_artifact_links_snapshot()` (`src/sase/ace/tui/relations/artifact_links.py:48`) is
the sole source for:

- every Artifacts pane's relation panel link rows;
- `build_agent_catalog_link_facets()`, which powers the `linked:`, `relation:`, and
  `artifact:` query keys shipped by phase `sase-tw.13`;
- `sase agent search`.

Consequence: `sase agent search 'linked:true'` returns **0 of 12,898** rows even though
193 agents in the catalog have link rows in the store. `relation:cites`, `relation:read`,
and `artifact:<ref>` are likewise dead. `linked:false` matches everything. The whole
deliverable of `sase-tw.13` is inert on this host, and a `sase-tj` worker verifying the
Agent pane would reasonably diagnose it as their own regression.

\## Likely upstream cause

`sase-u9` reports that the `artifact_link_backfill` chop's job 4 (rename repair) has no
time budget on a per-ref `git` subprocess loop, and that the combined reconcile+repair
call took 98s of the chop's 300s budget in a real run. A reconciliation job that never
finishes would explain an aggregate that never converges. That is a hypothesis, not a
measurement: this bead reports the observable defect and its blast radius.

\## Two things worth fixing, not one

1. Make the reconciliation actually converge (likely `sase-u9`'s fix, or a rebuild
   trigger that does not depend on the chop completing).
2. Give the consumers a freshness check. `load_artifact_links_snapshot()` already caches
   on the aggregate's `(mtime, size)` signature but has no notion of the aggregate being
   *wrong*; a silently stale read model that drops an entire endpoint class is worse than
   a slow one. At minimum `sase artifact doctor` should report aggregate/store drift.

---

\## Bug

- **Location:** `~/.sase/projects/<key>/artifact-links.json; src/sase/sdd/_artifact_link_store_aggregate.py (rebuild_aggregate/preview_aggregate); src/sase/ace/tui/relations/artifact_links.py:48 (load_artifact_links_snapshot); src/sase/agents/catalog/_query.py:147 (build_agent_catalog_link_facets)`

\```bash
\# 1. The store has agent rows; the aggregate does not.
sase artifact link list -j -l 0 | python3 -c "
import sys,json,collections
rows=json.load(sys.stdin)
print('store', len(rows), collections.Counter(r['source_ref'].split(':',1)[0] for r in rows))"
python3 -c "
import json,collections
rows=json.load(open('$HOME/.sase/projects/gh_sase-org__sase/artifact-links.json'))['rows']
print('aggregate', len(rows), collections.Counter(r['source_ref'].split(':',1)[0] for r in rows))"

\# 2. A dry-run rebuild would produce the agent rows, proving the file is just stale.
python3 -c "
from sase.sdd.artifact_link_store import resolve_artifact_link_store
s=resolve_artifact_link_store()
print('preview', len(s.preview_aggregate()['rows']), 'on disk', len(s.load_aggregate()['rows']))"

\# 3. The user-visible symptom.
sase agent search 'linked:true'      # 0 of 0 -- expected 193
sase agent search 'relation:cites'   # 0 of 0 -- expected 142 rows' worth of agents
sase agent search 'linked:false'     # matches everything
sase agent search 'name:"research.16.cdx"'   # matches; that agent has 2 `read` rows in the store
\```


Every agent-endpoint link (230 rows, 193 agents) plus all 142 cites and 88 read rows are invisible to the Artifacts relation panels, the Agent pane's linked:/relation:/artifact: filters, and sase agent search. sase-tw.13's entire deliverable returns zero on this host, and the staleness is silent -- no consumer validates the read model against the store.

## Notes

[2026-08-26T19:12:54Z · sase-ug.1] Corrected diagnosis (phase sase-ug.1, plan:202608/link_rail_every_tab.md): this is not simple staleness — it is two competing projections writing the same file. rebuild_aggregate() (this workspace's own scan, unfiltered) and reconcile_aggregate() (cross-workspace scan, filtered by _row_is_publishable) disagreed on which rows survive, and the last writer replaced the whole file with no merge. From the housekeeping chop's primary-checkout cwd, agent refs resolve as unpublished, so reconcile_aggregate() silently dropped every cites/read row whose endpoint is an agent -- confirmed live just now: preview_reconciled_aggregate() currently returns 1321 rows, and replaying the old chop-context publishability filter against those same rows drops 17 read rows (0 cites this moment, since those agents have since published -- the mechanism is time-varying, not fixed at 233). Fixed in sase-ug.1: publishability is a publication-holdback concern (still enforced by durable_sidecar_rows() for the outbox) and must never gate the local read model; both preview paths now route through one project_aggregate_rows() call, and writes carry a monotonic generation so a chop and a workspace merge instead of clobbering. Rescoping or closing this bead is the owner's call -- the underlying mechanism this bead reported is fixed, but re-verify against a live chop run before closing outright.

[2026-10-26T17:47:30Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The described defect (aggregate dropping all agent/cites/read rows) was fixed by 452ac54cf9 (sase-ug.1, single project_aggregate_rows + generation merge); athena's artifact-links.json today (gen 4391, mtime 2026-10-26) holds 31,713 agent-sourced, 14,787 read and 320 cites rows. The 2026-09-27 reopen reported generic drift; `sase doctor -C project.artifact_links_aggregate` now errors for a different reason ("artifact-link cutover is incomplete"), not this bug.

## +1 Evidence

> **+1** by `sase-1aq.10.7.5.7.land` · 2026-09-27 04:59:11 EDT
> **Observed since:** 2026-09-27 04:54:03 EDT
>
> Still present 2026-09-27 on Athena (build sase 48c3e0ddc + core b57cd21): sase doctor project.artifact_links_aggregate ERROR, aggregate missing/stale vs durable links (171 rows). Observed by phase sase-1aq.10.7.5.7.2 (matched_deploy, PROPOSED FOLLOW-UP #3) as pre-existing projection staleness unrelated to the deploy.

## Lineage

```mermaid
flowchart TD
    n0["sase-ua: artifact-links.json aggregate is 231 rows stale and drops every agent/cites/read row, so sase-tw.13's linked:/relation:/artifact: filters are dead [closed]"]
```
