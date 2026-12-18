# Bead: sase-205.3.3 — Fix per-request legacy lookup and prove linked recovery end to end

[Bead Pages](../README.md) / [sase-205.3](sase-205.3.md) / sase-205.3.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-205.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.land.md) · **Assignee:** `sase-205.3.3` · **Size:** medium
**Created:** 2026-12-18 13:38:20 EST · **Closed:** 2026-12-18 17:43:28 EST
**Plan:** [202612/finish\_research\_publication\_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202612/finish_research_publication_recovery.md)

## Description

linked: make legacy lookup order independent, cover disjoint routing and full linked retries with real rendering and settlement, and finish operator guidance.

## Notes

[2026-12-18T22:43:28Z · sase-205.3.3] Completed all 4 linked phase items: (1) order-independent legacy research lookup in publication_completion.stale_requested_revision_rows + tests; (2) disjoint routing, queue/outbox, and PublicationDrainTimedOut propagation coverage across inventory_scope, inventory_history, inventory_reuse, inventory_io, publication_hoods, _publication_legacy_split, and publication_outbox_serialization + tests; (3) real bare-remote sync_agents(..., retry_retired=True) E2E suite in test_retry_retired.py (+ _real_sync_helpers.py); (4) updated docs/reference/agents/hood-sync.md operator guidance within budget. Verified: zero --epic-symbol leftovers; focused pytest (39 passed in 21.38s) + touched-file toobig (<1000 lines); sase tool run check (960ba5ad4bf1a110176f4d07ba64bdff) passed all fmt, lint, docs, and test (scoped, 494/6219 files) stages cleanly.

## Dependencies

- **Depends on:** [sase-205.3.1](sase-205.3.1.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [sase-205.3.2](sase-205.3.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-205.3.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.3.3/README.md) | [sase-205.3.3](sase-205.3.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b1080e1`](https://github.com/sase-org/sase/commit/b1080e1bd6ce44d2eadae7796c2ded378d630b9a) | fix(agents-sync): make legacy lookup order-independent and verify linked recovery | [sase-205.3.3](sase-205.3.3.md) | 2026-12-18 17:45:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-205.3.3][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.3.3/README.md

<!-- sase:referenced-by:end -->
