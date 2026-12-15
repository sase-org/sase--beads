# Bead: sase-1c5 — sase sweep persistence fails with Issue not found sase-164; same documents retried every tick

[Bead Pages](../README.md) / sase-1c5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0tn--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0tn.md) · **Size:** medium
**Created:** 2026-09-28 13:47:29 EDT · **Closed:** 2026-10-26 13:48:47 EDT

## Description

\## Bug

- **Location:** `src/sase/sdd/_artifact_link_backfill.py` sweep path (_swept_refs_after_chunk marks nothing swept when a chunk has errors)

Repro: run artifact_link_backfill on gh_sase-org__sase; sweep persistence fails with 'artifact-link bead event publication failed: Issue not found: sase-164'. Same ~50 documents retried every tick; sweep_remaining grows 256 to 266 over 2026-09-28. Found during plan:202609/artifact_link_backfill_reconcile_timeout.md; out of scope for timeout fix.

Impact: sweep never converges; growing backlog and wasted work every tick.

---

\## Bug

- **Location:** `src/sase/sdd sweep persistence (_swept_refs_after_chunk)`

Run artifact_link_backfill on gh_sase-org__sase; observe Issue not found: sase-164 and growing sweep_remaining

## Notes

[2026-10-26T17:48:47Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 40c47cf6cd (2026-10-20 19:44, sase-1nf.8, "park unconverged outbox operations off the retry loop") parks operations whose bead endpoints are removed, absent or foreign, and counts parked keys as swept (src/sase/sdd/artifact_link_backfill.py:206-217). In the housekeeping log, "Issue not found: sase-164" (805 hits) last appears at 2026-10-20 17:24:34 and is absent through 2026-10-26 12:58.

## +1 Evidence

> **+1** by `12g` · 2026-10-20 10:36:04 EDT
> **Observed since:** 2026-10-20 10:13:45 EDT
>
> Independent production evidence on 2026-10-20: canonical athena housekeeping log since Oct 13 has 198 missing sase-164 errors, 197 missing sase-102, and 76 missing bob-cli-8s. At 09:37:25 EDT sase-164 still blocks bead projection and 1310 documents remain unswept despite failed_projects=0. Apollo reports bob-cli-5z 165 times and still fails with sweep_remaining=0. Source apply_events_to_beads batches endpoint requests against one store and returns receipt=False on exception. Resolve owner/missing distinctions and isolate invalid endpoints without fabricating publication success. Detailed counters, limits, source paths, and acceptance are in the attached report.
>
> **References:** file:explicit:ad1e7ce90193b27acc2942c4

## References

- file:explicit:ad1e7ce90193b27acc2942c4

## Lineage

```mermaid
flowchart TD
    n0["sase-1c5: sase sweep persistence fails with Issue not found sase-164; same documents retried every tick [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:12g][1] | Determine whether current log failures duplicate existing work or belong to its causal scope | 1 |
| read-by | [agent:9b][2] | Check status of existing beads the athena/apollo operational log audit routed evidence to | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md

<!-- sase:referenced-by:end -->
