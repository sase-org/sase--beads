# Bead: sase-11o.2 — Recover the athena outbox and backfill unpublished hoods

[Bead Pages](../README.md) / [sase-11o](README.md) / sase-11o.2

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0lt](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0lt.md) · **Assignee:** `sase-11o.2` · **Size:** small
**Created:** 2026-09-16 09:17:29 EDT · **Closed:** 2026-10-20 14:03:47 EDT
**Plan:** [202609/agents\_sync\_manifest\_slim.md](https://github.com/sase-org/sase--plans/blob/main/202609/agents_sync_manifest_slim.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/finish_athena_agents_recovery.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/finish_athena_agents_recovery.md

<!-- sase:links:end -->

## Description

athena-recovery-backfill: with the fixed sase installed on athena, drop retired and retry quarantined publication outbox items, repair the owner manifest's missing on-disk hoods, run a full reconcile sync, and verify the sase-11l.2 agent page is live on GitHub and the manifest shrank.

## Notes

[2026-09-16T16:57:18Z · sase-11o.2] PROPOSED FOLLOW-UP: full agent-hood reconcile publish hard-fails at current scale (~2091 hoods, ~311.5 MB on-disk agents payload) with AgentsSyncFormatError "publication payload exceeds the byte limit" from apply_payload_atomic (src/sase/agents_sync/v2_io.py:79-85), because MAX_PAYLOAD_BYTES is a fixed 128 MiB (v2_validation.py:29) and reconcile_agent_hoods -> plan_hoods (publication_planning.py:78-109) unconditionally rebuilds and includes full payload bytes (snapshot + rendered pages) for EVERY eligible hood in one atomic commit -- including unchanged hoods -- with zero batching/chunking anywhere in that path. This is distinct from and NOT fixed by the slim_agents_manifest owner-manifest fix (sase-11o.1): that fixed the per-hood manifest-entry byte cost, but plan_hoods still assembles one giant all-hoods payload dict every full reconcile. Impact: (1) sase-11l cannot be backfilled -- its hood directory does not exist on disk in the sase--agents sidecar or in the owner manifest at all, and only a full reconcile creates a brand-new hood dir for a dormant hood with no actively-committing agent, so sase-11l.2 page publication stays blocked; (2) bare `sase agent sync` (no flags) fails identically for this owner/project going forward, since _integrate_export_pass (git_sync.py:322-344) calls reconcile_agent_hoods unconditionally on every normal sync pass, not gated behind --drop-retired/--retry-quarantined; (3) legacy fat manifest entries only convert to the new slim format when their own hood is individually republished, so the manifest stays well over its old 4 MiB shape until every hood gets touched one at a time. Needs a follow-up phase to add batching/chunking to plan_hoods/reconcile_agent_hoods (publish N hoods per commit) or otherwise bound per-commit payload size, then rerun `sase agent sync --repair-manifest` (already run, safe) + a full reconcile to backfill sase-11l.

[2026-09-16T16:57:54Z · sase-11o.2] Progress before hitting the blocker above: (1) updated athena installed sase via `sase update` to pick up phase-1 (slim_agents_manifest confirmed registered + ON in flag registry); (2) `sase agent sync --drop-retired -p sase` cleared all 71 terminal outbox items (verified terminal count 71->0 in agents-publication-outbox.json); (3) `sase agent sync --retry-quarantined -p sase` cleared quarantine on all outbox items (646->0 quarantined), giving them a fresh attempt budget for the bounded per-hood commit-triggered drain path; (4) `sase agent sync --repair-manifest -p sase` succeeded (exit 0, "synchronized"), recovering 47 previously-unreferenced on-disk hoods into the owner manifest, each written in the new slim shape (no `files` key) confirming the phase-1 writer works correctly in production; manifest hood count now matches on-disk hood-directory count (2091). Not yet achieved: full reconcile sync (blocked, see PROPOSED FOLLOW-UP note), sase-11l backfill (blocked on the same), manifest byte-size shrink (legacy fat entries only slim down as their own hood republishes), and clean verification that no outbox items are failing (current failures are lock contention "agents sync lock is busy" from heavy concurrent host activity, a separate pre-existing condition, not a manifest-byte error). Leaving this bead in_progress rather than closing since phase success criteria are unmet.

## Dependencies

- **Depends on:** [sase-11o.1](sase-11o.1.md) ✓ · ⧖ 2026-09-16

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9b][1] | Determine whether audit issues are already being addressed by existing epics/phases | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md

<!-- sase:referenced-by:end -->
