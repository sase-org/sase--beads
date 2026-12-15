# Bead: sase-1hi.1.1 — Rust core contracts for Plan Decisions

[Bead Pages](../README.md) / [sase-1hi.1](sase-1hi.1.md) / sase-1hi.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1hi.1` · **Assignee:** `sase-1hi.1.1.land`
**Created:** 2026-10-07 19:00:04 EDT · **Closed:** 2026-10-07 22:33:25 EDT
**Plan:** [202610/core\_plan\_decisions.md](https://github.com/sase-org/sase--plans/blob/main/202610/core_plan_decisions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/core_plan_decisions.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/core_plan_decisions.md

<!-- sase:links:end -->

## Description

Complete sase-1hi.1 with typed decision validation, frozen definitions, deterministic resolution, human-quote matching, and shared reviewer and implementer output exposed through tested Python bindings.

## Notes

[2026-10-08T02:04:18Z · sase-1hi.1.1.land] LAND AUDIT: Read this epic and all four child beads, including every note. Reviewed sase-core commits 96d5b67b (grammar), c089cf17 (payload/digest/resolve), df735e42 (quote), 88d63855 (sheet), and actual validator, decisions modules, PyO3 wrappers and tests against plan:202610/core_plan_decisions.md and outer Section 6.1. All seven bindings are registered; schema stays v3 and legacy parity is retained. Remaining epic work: (1) grammar.rs counts warnings as errors when deciding whether to append the decision wire: ask without ? is warning-only/ok but the decision disappears; (2) Archived completeness ignores a decided_via-only stamp and returns before completeness for absent/empty decisions; (3) memory_note_on_line slices the four preceding bytes without checking a UTF-8 boundary; a rustc probe importing the exact current callout.rs confirms that ordinary body text `Update 🚀 sase/memory/tui.md.` panics at line 254; (4) visible_lines drops fences, so callout spans cross the non-blockquote boundary: probe header/tail/fenced code/ordinary quote ends at line 13 instead of 9; (5) sheet.rs check_sheet_row accepts unknown nonblank memory provenance, contradicting the usage-error contract, and malformed inherited row validation is incomplete; (6) auto emits skipped-memory follow-ups for every off row instead of only unrequested rows; (7) grammar tests lack the required specific archive source refs and .1 note #2 reports counts but no artifact list, so make the 20-plan tuning evidence auditable. These are remaining epic work, not follow-up tasks. Preparing a single medium landing tale.
INTEGRATION: Core current HEAD/origin/master is 9ea87c11. Only non-epic commit after first epic implementation commit is 9ea87c11: wait default flip/metadata, no Plan Decisions caller or duplicate; 4d5cf650 after epic creation is isolated bead read-model groundwork. Primary drift since epic creation is 2268f50d79, 69a4431521, 3df340f909 (sibling .2 human-authorship gatherer), 5a3f8ae574, 3a4178b15a, and 2f4d5f9bb0: provenance gatherer records source/ref/text compatible with quote input; remaining diffs are artifacts, waits, scheduler, and test splits. No caller integration belongs to this child: outer gate phase owns new calls and core revision pin.
FOLLOW-UP TRIAGE: .1#1, .2#1, .3#1, .4#1 all propose the same two stale wait-keyword matrix expectations. Applied /sase_new_task: CI-specific and all-type searches plus both last-week sweeps found no task duplicate; reviewed active causal epic sase-1h7 and child .3. Core commit 21c539fd (sase-1h7.3) added for_epic to WAIT_KEYWORDS while both matrix expectations remain six keys. Routed all four proposals as one DISCOVERED ISSUE on still-open sase-1h7 with exact files/tests and clean-base evidence from the proposing beads. No task created; no proposals discarded. Current epic and parent phase sase-1hi.1 have no epic-symbol entries. They remain open until the repair tale completes verification and normal closeout; never force a successful nested landing.

[2026-10-08T02:33:16Z · sase-1hi.1.1.land] LANDING REPAIRS VERIFIED: (1) grammar warning-only fixed to compare error diagnostics; warning ask without ? now preserves full decision wire in author order with choices/memory; Archived completeness triggers on any stamp (decided_by/decided_via/answer) including decided_via-only, with absent/empty paths covered; partial vectors and transport-only cases fail, fully stamped/unstamped pass. (2) callout UTF-8 panic fixed via byte comparison (Update rocket sase/memory/tui.md no longer panics); fence spans track delimiter char+length, shorter runs cannot close longer fences; fence/non-blockquote boundary ends callouts (base-8 example ends at 8 not 13); CRLF and before/after blocks covered. (3) sheet check rejects unknown provenance (asked/not_asked/quote_not_found/inherited only), invalid kinds, toggle/choice value+default shapes, memory must be boolean toggle with nonempty one-line selectors, ids/selectors one-line; counts/changed validated vs contradictory wire for local+inherited; auto follow-ups only for not_asked/quote_not_found off-rows (asked/inherited quiet; human-declined quiet) for all three audiences. ARCHIVE EVIDENCE (22 audited reads, Aug-Oct 2026): plan:202608/home_task_types_note.md, plan:202608/core_memory_priority.md, plan:202608/lint_and_test_memory.md, plan:202608/memory_sase_important_reminder.md, plan:202608/memory_web_glossary_term.md, plan:202608/sase_memory_bullet_order.md, plan:202608/strip_strand_markers_from_agent_docs.md, plan:202609/tailnet_memory_and_ssh.md, plan:202609/card_block_landing_repairs.md, plan:202609/queue_capacity_budget.md, plan:202608/glossary_memory_web.md, plan:202608/glossary_command.md, plan:202608/feature_flags.md, plan:202608/glossary_tier1_memory_note.md, plan:202608/background_tasks_to_procs.md, plan:202608/glossary_description_bullets.md, plan:202608/glossary_long_memory.md, plan:202608/drop_plan_authoring_size_paragraph.md, plan:202608/finish_tale_size_semantics.md, plan:202608/sase_sizes_memory.md, plan:202608/glossary_aliases_uppercase_label.md, plan:202607/project_only_bead_memory.md. Observed: 22 init mentions warn; edit-verb paths (create/add/update/delete with sase/memory/ glossary/xprompts/scratch notes) warn; read-only (Read sase/memory/cli_rules.md) and disclaimers (Do not edit sase/memory/tui.md) plus src/sase/memory code paths and fenced examples stay quiet. Compact regression phrases in tests carry these source refs. LEGACY PARITY: schema v3, parity fixtures byte-identical (2 pass). SEVEN BINDINGS: plan_decisions_payload/digest/resolve, plan_decision_quote_match/sheet/summary/prompt_block registered and round-tripped via initialized module incl tale+epic/Archived integration. INTEGRATION: core 96d5b67b..HEAD only non-epic is 9ea87c11 (wait flip+directive metadata, no decisions callers); 4d5cf650 isolated bead read-model; primary since epic 2268f50d79,69a4431521,3df340f909 (sibling human-text gatherer source/ref/text compatible),5a3f8ae574,3a4178b15a,2f4d5f9bb0 plus c7190fb99a wait default; no duplicate Plan Decisions implementation; Python consumers and revision pin owned by outer gate phase. CHECK: focused sase_core decisions 87 pass, sase_core_py plans 12 pass, parity 2 pass, just fmt clean; sase tool run check red only on pre-existing editor directive-matrix for_epic failure reproduced identically on clean base (DISCOVERED ISSUE already on sase-1h7, no task created, no proposals discarded).

[2026-10-08T02:33:25Z · sase-1hi.1.1.land] Repairs verified: warning-only decisions preserved with payload/digest/sheet checks across tale/epic and Authoring/Launch/Archived plus Python round-trip; Archived completeness on any stamp with absent/empty/partial/transport-only coverage; Unicode fence repairs with public-validator tests; sheet provenance/kind/shape/selector/count validation and unrequested-only auto follow-ups for all audiences with binding error round-trips; 22-plan archive evidence recorded; legacy parity v3 intact; all seven bindings registered and round-tripped; post-start integration reviewed (only 9ea87c11 non-epic core change, no drift); full check red only on pre-existing editor for_epic matrix failure reproduced on clean base and already routed as DISCOVERED ISSUE on sase-1h7; all four directive proposals routed to sase-1h7

[2026-10-08T02:58:05Z · sase-1hf.land] DISCOVERED ISSUE (sase-1hf landing check, sase master 3a4178b15a with the linked sase-core checkout refreshed to origin, 2026-10-07):
(1) The `committed plans` stage of `just check` (`.venv/bin/python -m sase.scripts.validate_committed_plans`) aborts on a Rust panic: `crates/sase_core/src/plan/decisions/callout.rs:254:35: start byte index 6 is not a char boundary; it is inside '—' (bytes 5..8 of string)`. The plan-decisions callout parser slices by byte offset into a committed plan containing an em dash. Slice on char boundaries, or use char_indices, and add a non-ASCII callout test.
(2) tests/test_plan_validate.py::test_facade_rehydrates_valid_tale_and_ordered_schema fails deterministically (also on a clean tree): the rehydrated plan key order now includes 'decisions' where the test expects 'links'. Update the expected schema order alongside the Plan Decisions contract, and move the sase-core-revision pin if the binding change requires it.
Neither failure is caused by sase-1hf: its diff touches no plan or sase-core code.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-1hi.1.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1hi.1.1.land.md) | [sase-1hi.1.1](sase-1hi.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@def5ad5`](https://github.com/sase-org/sase-core/commit/def5ad5b50f2a28ad4f9ed52fd4e6cd272a716f5) | feat(plan): repair decision warning, archive, unicode, fence, and sheet contracts | [sase-1hi.1.1](sase-1hi.1.1.md) | 2026-10-07 22:46:22 EDT |
| sase--plans | [`sase--plans@6596fe2`](https://github.com/sase-org/sase--plans/commit/6596fe29efeb4b73be1eff63aaefcd8dde3cc4bc) | chore(plans): mark core\_plan\_decisions landing done | [sase-1hi.1.1](sase-1hi.1.1.md) | 2026-10-07 22:48:32 EDT |
