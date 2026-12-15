# Bead: sase-1c4 — bob-cli artifact-link event store invalid: operation\_id reuse blocks publication/drain/reconcile

[Bead Pages](../README.md) / sase-1c4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0tn--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0tn.md) · **Size:** medium
**Created:** 2026-09-28 13:47:13 EDT · **Closed:** 2026-10-26 13:48:45 EDT

## Description

\## Bug

- **Location:** `gh_bobs-org__bob-cli` artifact-link event store (operation_id de29d2e25c1cfb4381f223c44d576f8c reused for different artifact link events)

Repro: run the housekeeping artifact_link_backfill chop; bob-cli publication, drain and reconcile fail every tick with operation_id reuse error. Found during plan:202609/artifact_link_backfill_reconcile_timeout.md profiling; out of scope for the timeout fix.

Impact: bob-cli never publishes/drains/reconciles; blocks its artifact-link pipeline every tick.

---

\## Bug

- **Location:** `gh_bobs-org__bob-cli artifact-link event store`

Run artifact_link_backfill chop; observe operation_id de29d2e25c1cfb4381f223c44d576f8c reuse error on every tick

## Notes

[2026-10-05T14:23:05Z · sase-1fs.land] Supplementary evidence from the sase-1fs landing on 2026-10-05, not a fresh reproduction of the operation_id collision. `sase agent sync -p bob-cli --check --refresh` returned state ready, ahead 0, behind 2, and no quarantine diagnostics. Apollo's agents-publication-outbox.json has zero items. Remote agents main 68c0b39 includes later sync commits from Apollo and Athena, so agent-page publication is flowing. artifact_link_backfill was not re-run, so this does not show that operation_id de29d2e25c1cfb4381f223c44d576f8c is gone. The Oct 3 recovery still recorded that collision (sase-1fs.3). The same store failure is already a DISCOVERED ISSUE on sase-yy.8.6.

[2026-10-26T17:48:45Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. No longer occurring. Parsing ~/.sase/axe/lumberjacks/housekeeping/logs/output.log (ANSI stripped) shows the operation_id de29d2e25c1cfb4381f223c44d576f8c reuse error 1,842 times, last at 2026-10-07 14:16:30, and none in the 19 days since; bob-cli now completes publication_retry/drain/reconcile every tick (e.g. 2026-10-26 12:58 "bob-cli: done in 33.93s"). I could not pin a single fix commit (candidate: 545caa7abd outbox append rewrite, 2026-10-06).

## Lineage

```mermaid
flowchart TD
    n0["sase-1c4: bob-cli artifact-link event store invalid: operation_id reuse blocks publication/drain/reconcile [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1fs.land][1] | Need whether follow-ups are already tracked and still open | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.land/README.md

<!-- sase:referenced-by:end -->
