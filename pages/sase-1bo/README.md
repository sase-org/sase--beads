# Bead: sase-1bo — ToolRun retention never prunes stage rows: stage stamps are epoch ms, detail cutoff is epoch seconds

[Bead Pages](../README.md) / sase-1bo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0tc](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0tc.md) · **Size:** small
**Created:** 2026-09-27 18:22:36 EDT

## Description

Found while planning the `sase tool` TUI surfaces epic (verifying ToolRun stage data units).

`apply_retention` in sase-core computes `detail_cut` in epoch **seconds**
(`now.saturating_sub(detail_days * 86400)`), then prunes stage rows with
`COALESCE(s.finished_ts, s.started_ts, 0) < ?1`. But `stages.started_ts` / `finished_ts`
are stored in epoch **milliseconds**: the `tools/_run_silent_record.py` producer writes
ms stamps and `StageIngestor` / `lifecycle.rs` (stage upsert, ~lines 837-881) store them
unchanged. A 13-digit ms value is never below a 10-digit seconds cutoff, so the
detail-age pruning of `stages` is a no-op. Samples, events, and triage rows use
seconds and do prune.

Fix: compare stage stamps against `detail_cut * 1000` (or normalize in one helper),
add a retention test with a settled run whose stages are older than `detail_days`, and
check `retention_preview` reports the same counts. Do not change the stored unit (the
TUI/CLI readers already treat stage stamps as ms).

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/tool_run/store/retention.rs (DELETE FROM stages ... < detail_cut)`

Read-only on any host with a ledger:

    python3 -c "import sqlite3;c=sqlite3.connect('file:'+__import__('os').path.expanduser('~/.sase/tools/runs.sqlite')+'?mode=ro',uri=True);print(c.execute('select started_ts,finished_ts from stages order by rowid desc limit 2').fetchall(), c.execute('select created_ts from events order by rowid desc limit 1').fetchall())"

On athena (2026-09-27) stages hold `1790547674615`-style values (ms) while events hold
`1790547707` (s). Then read `crates/sase_core/src/tool_run/store/retention.rs` (the
`DELETE FROM stages ... COALESCE(s.finished_ts, s.started_ts, 0) < ?1` bound to the
seconds `detail_cut`).


The stages table is only pruned with its run at the 180-day summary horizon instead of the 60-day detail horizon, so ~/.sase/tools/runs.sqlite grows beyond its documented bound (about 8 stage rows per run, ~1.3k runs/week on athena). No data loss.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bo: ToolRun retention never prunes stage rows: stage stamps are epoch ms, detail cutoff is epoch seconds [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:3m][1] | Check whether ToolRun store pruning (a stats prerequisite) has landed | 1 |
| read-by | [agent:research.3a.cdx][2] | Check dependencies, active epic coverage, and alternatives to the leading task candidates | 1 |
| read-by | [agent:research.6j.cdx][3] | Check high-impact bug evidence, current status, and reproduction before ranking | 1 |
| read-by | [agent:research.6j.cld][4] | Final detail check for top-ranked bug beads | 1 |
| read-by | [agent:research.q.cld][5] | Check prerequisite/status for E6-E8 re-evaluation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.3m/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cld/README.md

<!-- sase:referenced-by:end -->
