# Bead: sase-12y — Keep artifact-link bead projection within the housekeeping deadline

[Bead Pages](../README.md) / sase-12y

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.0k` · **Assignee:** `sase-12y.land`
**Created:** 2026-09-18 09:47:57 EDT
**Plan:** [202609/artifact\_link\_projection\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_projection_timeout.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/artifact_link_projection_timeout.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_projection_timeout.md

<!-- sase:links:end -->

## Description

The artifact_link_backfill chop projects complete event truth into beads through bounded bulk mutations, preserves durable receipts and hidden-clone safety, and exits normally before Axe's 300-second timeout.

## Notes

[2026-09-19T14:10:34Z · 0nr] DISCOVERED ISSUE: After phases 1-3 landed, housekeeping/artifact_link_backfill still hits Axe's 300s SIGKILL on this host (runs 20260919T015631_092761, 20260919T081246_437622, 20260919T090630_543072, 20260919T094258_849096; digest_20260919_094259.txt). The log now gets past starting and dies in gh_sase-org__sase reconcile (reconcile_repair 213-255s on the successes that finish). Root cause is not bead projection: preview_reconciled_aggregate still walks every primary-checkout clone (33 on this host) and _iter_reconciliation_bead_rows calls list_issues() per clone (compatibility_total=230.88s, 21861 extra mostly-duplicate bead rows). The 240s chop budget cannot interrupt that loop. Remaining sase-12y.4 (core wheel floor) does not address this. A separate tale plan is being proposed to stop scanning ephemeral workspace clones during machine-lane reconcile.

[2026-10-20T14:38:56Z · 12g] DISCOVERED ISSUE: The athena/apollo log audit independently confirms the missing-endpoint projection failure tracked by sase-1c5. Canonical logs retained since Oct 13 contain 198 athena occurrences naming sase-164, 197 naming sase-102, 76 naming bob-cli-8s, one naming bob-cli-87.3.1, and 165 apollo occurrences naming bob-cli-5z. apply_events_to_beads submits selected chunks to one beads directory; an invalid endpoint fails the receipt and is retried. Athena reported 1310 unswept documents at Oct 20 09:37:25 EDT despite failed_projects=0; apollo reported sweep_remaining=0 alongside the missing-endpoint diagnostic. Any ownership-aware routing and truthful per-owner receipt repair must account for the bulk projection implemented by sase-12y.2, preserve unresolved evidence, and allow demonstrably independent valid work. Snapshot file:explicit:ad1e7ce90193b27acc2942c4 section 5 documents precise limits and acceptance criteria.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-12y.1](sase-12y.1.md) | Add an atomic bulk bead-projection core API | ✓ closed | medium | 2026-09-18 | 1 | 1 |
| [sase-12y.2](sase-12y.2.md) | Batch and bound artifact-link projection in SASE | ✓ closed | medium | 2026-09-18 | 1 | 1 |
| [sase-12y.3](sase-12y.3.md) | Prove convergence and scheduled-job completion | ✓ closed | small | 2026-09-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-12y: Keep artifact-link bead projection within the housekeeping deadline [in_progress]"]
    n1["sase-12y.1: Add an atomic bulk bead-projection core API [closed]"]
    n2["sase-12y.2: Batch and bound artifact-link projection in SASE [closed]"]
    n3["sase-12y.3: Prove convergence and scheduled-job completion [closed]"]
    n4["sase-12y.4: Ratchet the core wheel floor for bulk artifact-link projection [in_progress]"]
    n5["sase-12y.4.1: Reconcile the published core wheel floor [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-12y.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-12y.1/README.md) | [sase-12y.1](sase-12y.1.md) | 1 |
| [bbugyi200.apollo.sase-12y.2](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-12y.2.md) | [sase-12y.2](sase-12y.2.md) | 1 |
| [bbugyi200.apollo.sase-12y.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-12y.3.md) | [sase-12y.3](sase-12y.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d32591f`](https://github.com/sase-org/sase-core/commit/d32591f6963247b81664772e55a8543c5912ec6a) | feat(bead): add atomic bulk link-projection mutation | [sase-12y.1](sase-12y.1.md) | 2026-09-18 10:29:48 EDT |
| sase | [`2d46e2c`](https://github.com/sase-org/sase/commit/2d46e2cf40344859990dab39b094cad78b24640d) | feat(sdd): bound artifact-link projection with deadline-aware batches | [sase-12y.2](sase-12y.2.md) | 2026-09-18 14:35:31 EDT |
| sase | [`01f5cb9`](https://github.com/sase-org/sase/commit/01f5cb9e3e0f231cd29440dc10fa1017fac2c04c) | fix(sdd): accept unborn clones of empty remotes | [sase-12y.3](sase-12y.3.md) | 2026-09-18 18:11:07 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:12g][1] | Verify the corrected audit note after editing | 3 |
| read-by | [agent:1hb--code][2] | Need whether bead-projection deadline epic already covers outbox/admission/reconcile/sweep cost | 1 |
| read-by | [agent:9b][3] | Check status of existing beads the athena/apollo operational log audit routed evidence to | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md

<!-- sase:referenced-by:end -->
