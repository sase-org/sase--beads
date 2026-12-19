# Bead: sase-20v.1.5 — Create complete, retryable Bob beads

[Bead Pages](../README.md) / [sase-20v.1](sase-20v.1.md) / sase-20v.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-20v](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20v.md) · **Assignee:** `sase-20v.1.5` · **Size:** medium
**Created:** 2026-12-19 08:37:46 EST · **Closed:** 2026-12-19 11:48:54 EST
**Plan:** [202612/bob\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md)

## Description

store: Integrate the SASE adapter with per-store visibility, draft creation, deduplication, upload recovery and redo lineage in sase-bob.

## Notes

[2026-12-19T16:48:09Z · sase-20v.1.5] PROPOSED FOLLOW-UP: test_research_mode_intake_draft_and_claim_default_and_linker fails on clean base (ValueError unpacking empty ledger.requests) — triage research draft/claim test setup

[2026-12-19T16:48:30Z · sase-20v.1.5] PROPOSED FOLLOW-UP: test_research_reclaim_recognizes_restored_research_tag fails on clean base (same empty ledger.requests unpack) — triage research reclaim fixture

[2026-12-19T16:48:37Z · sase-20v.1.5] PROPOSED FOLLOW-UP: test_qualify_exposure_and_recheck_destination_respect_mode_visibility fails on clean base (AssertionError at test_scan.py:995) — triage mode-visibility expectation

[2026-12-19T16:48:54Z · sase-20v.1.5] Store phase landed in sase-bob: BeadDraft/BeadRecord carry the frozen initial note and attachment manifest with name/digest/size/audience recovery comparison; draft_in_store creates with notes plus initial_attachments in one mutation; SaseDirectory.beads_store resolves the destination beads store freshly; new store.py adapter prepares/uploads/verifies outside the lock with transient retry and permanent holds; 19 new store tests plus a create-with-manifest contract test pass; ruff clean; pre-existing draft/scan failures recorded as follow-ups

## Dependencies

- **Depends on:** [sase-20v.1.3](sase-20v.1.3.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [sase-20v.1.4](sase-20v.1.4.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-20v.1.6](sase-20v.1.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20v.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.5/README.md) | [sase-20v.1.5](sase-20v.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@c315f98`](https://github.com/bobs-org/sase-bob/commit/c315f989b930bd78774c41d27bb74b39bb0e1c3b) | feat(bob): create complete, retryable Bob beads with image attachments | [sase-20v.1.5](sase-20v.1.5.md) | 2026-12-19 11:49:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20v.1.5][1] | Need full bead with notes | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.5/README.md

<!-- sase:referenced-by:end -->
