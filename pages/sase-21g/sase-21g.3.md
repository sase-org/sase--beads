# Bead: sase-21g.3 — Clear Needs you after plan approval across all plan, epic, and direct flows in sase-bob

[Bead Pages](../README.md) / [sase-21g](README.md) / sase-21g.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1om--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1om.md) · **Assignee:** `sase-21g.3` · **Size:** medium
**Created:** 2026-12-19 10:11:02 EST · **Closed:** 2026-12-19 13:31:49 EST
**Plan:** [202612/fix\_needs\_review\_after\_plan\_approval.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_needs_review_after_plan_approval.md)

## Description

bridge: use the host verdict and child epic to update plan and enforced direct requests on the next harvest, retire stale approval IDs, retry failed note writes and verify transitions against real Bob notes in isolation.

## Notes

[2026-12-19T18:19:05Z · sase-21g.3] PROPOSED FOLLOW-UP: Fix clean-base failures in tests/test_harvest.py::test_research_harvest_grant_proof_and_declined_via_tick and tests/test_sase_api.py::test_a_draft_with_attachments_creates_one_note_with_manifest; both reproduce on Bob HEAD 6b452e7 under Python 3.14.7 (empty claimed queue; initial note loses trailing newline).

[2026-12-19T18:31:37Z · sase-21g.3--1] PROPOSED FOLLOW-UP: Make the six existing research-mode tests independent of the runners installed

[2026-12-19T18:31:49Z · sase-21g.3--1] Verified plan and gateway real-SASE E2E commands and builds passed; focused harvest/API suites passed (200 passed, 2 clean-base failures excluded), Bob check lint/format/mypy passed, and epic-symbol check is clear. Recorded the macro-dependent research test failures and two previously known clean-base failures as proposed follow-ups.

## Dependencies

- **Depends on:** [sase-21g.2](sase-21g.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21g.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.3.md) | [sase-21g.3](sase-21g.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@e58116d`](https://github.com/bobs-org/sase-bob/commit/e58116db5d075940f874ae26090ef4e0694319a8) | fix(dispatch): clear approval waits after plan handoff | [sase-21g.3](sase-21g.3.md) | 2026-12-19 13:22:55 EST |
