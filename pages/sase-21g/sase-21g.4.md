# Bead: sase-21g.4 — Preserve current decisions and worker evidence after plan approval

[Bead Pages](../README.md) / [sase-21g](README.md) / sase-21g.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21g.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.land.md) · **Assignee:** `sase-21g.4.land`
**Created:** 2026-12-19 13:44:39 EST · **Closed:** 2026-12-19 17:39:30 EST
**Plan:** [202612/repair\_approval\_observations.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_approval_observations.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/repair_approval_observations.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/repair_approval_observations.md

<!-- sase:links:end -->

## Description

Retire answered approvals on reliable evidence while preserving real questions and reporting only verified work.

## Notes

[2026-12-19T22:07:38Z · sase-21g.4.land] Follow-up triage via /sase_new_task for sase-21g.4.2 note #1. Reproduced six sase_api.py errors on Bob d22efce with SASE 0.18.1, including include_dead and approved_launch. The seventh store.py report on 8f0f5f2 no longer reproduces after 960159a moved TaskImageSourceProvenance. Recorded +1 on the exact dependency-floor duplicate sase-219, so no separate task. Source SASE resolves the reported API errors. The active plugin-floor phase sase-1i5.9.1.4 concerns other plugins and did not cause this. No other proposals or NO COMMIT notes in the four phases. Rechecked earlier sase-21g.3 outcomes: the research failures already have a +1 on sase-20u and the attachment fixture was fixed at 8f0f5f2 and recorded on sase-20v.1. The research and attachment tests pass with the source provider loaded.

[2026-12-19T22:08:49Z · sase-21g.4.land] Landing audit suspended for a medium Bob repair tale. All four phases closed with commits (core b8e25f7b, Bob d65aeda and d22efce, SASE bddc624aa0). Checked all five notes and the parent plan, its two notes, three original phases and their six notes. Pin b8e25f7b includes 2ac03224, 98356c9e and 76866ad8. Reviewed drift through host 981597b3f1, core 98f2474e and Bob d22efce including d99086d sponsor cancellation, 7555289 recycled names and claim updates, 960159a attachments, host launch segmentation and core editor changes. No separate integration edits needed. 34 real host tests, 300 Bob harvest/grant/API/gateway tests including both sase-20w live workers, and Bob mypy on 40 files passed with source SASE. Six interrupted terminal writes passed on ledger reopen (plan and direct, failure/delivery/commit only, including stale generation refusal). Both epic-symbol lists empty and plan links valid. Replayed new blockers using test_harvest.Harness in temporary ledgers. At d22efce a waiting phase hides a confirmed failed parent launch, a sibling wait, sibling progress or old parent failure can erase a question on a missing phase poll, an open lander's own wait can leave its question stuck, and a replacement child with identical 0/1 progress inherits the old question. A matching pending_question.json with a kindless needs_you session still reads plan approval. Preserve Queued and Declined decisions. Both plans must remain open until corrected and retested.

[2026-12-19T22:39:30Z · sase-21g.4.land--code] Close sase-21g.4 after preserve_worker_questions repairs. Core pin b8e25f7b, host bddc624aa0, Bob base d65aeda/d22efce plus working tree with ledger v9 plan_question and per-worker harvest retention (sibling wait/running/closing gaps with progress update without timestamp refresh, parent failure suppression, unknown/gated retention, land wait clearing with phase preservation, unique notification rule, child_execution wait separation, takeover suppression, kindless pending_question proven, replacement child isolation). Verified: test_harvest 206 passed (195 existing +11 new), test_ledger 112 passed including v9 migration, grant/gateway/api/client 125 passed, sase tool run check succeeded (ruff, format, mypy, pytest). Recorded sase-21g.4.2 proposal outcome with +1 on dependency-floor duplicate sase-219 for six reproduced SASE 0.18.1 errors; seventh vanished after 960159a. No new task or NO COMMIT case. Both epic-symbol lists empty, plan links valid (SDD validation passed). just symvision in SASE fails pre-existing on clean tree (unused ace/tui functions, unrelated to Bob). Plans 202612/repair_approval_observations.md status done.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21g.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.4.land.md) | [sase-21g.4](sase-21g.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@7072cfc`](https://github.com/bobs-org/sase-bob/commit/7072cfc6acbb49535b182dc98f36db8dbf20feb7) | fix(bob-harvest): preserve worker questions across gaps with v9 retention | [sase-21g.4](sase-21g.4.md) | 2026-12-19 17:46:21 EST |
| sase--plans | [`sase--plans@3e155bf`](https://github.com/sase-org/sase--plans/commit/3e155bf0ae5ce378130f9fe16b20ae9f27785e30) | chore(plans): mark preserve\_worker\_questions landings done | [sase-21g.4](sase-21g.4.md) | 2026-12-19 17:48:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21g.4.2][1] | Need child epic decisions and harvest scope | 2 |
| read-by | [agent:sase-21g.4.4][2] | Check parent epic DECISIONS, notes, and context | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.4/README.md

<!-- sase:referenced-by:end -->
