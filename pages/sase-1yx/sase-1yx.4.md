# Bead: sase-1yx.4 — Epic 2 · #agent dispatch: one tag becomes one named, gated worker

[Bead Pages](../README.md) / [sase-1yx](README.md) / sase-1yx.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.4` · **Size:** xlarge
**Created:** 2026-12-15 15:40:21 EST · **Closed:** 2026-12-16 10:10:27 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

## Description

dispatch: plan and land loop epic 2 as a child epic in bob-cli, sase-bob, bob-plugins, and chezmoi only; anchored identity, claim-before-launch, a human launch gate per request, harvest, inline refusals, view-only card.

## Notes

[2026-12-16T15:05:17Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: bob-cli prose_rules proptest counterexample still reproduces (dev-5) — native::albums::prose_rules::tests::an_accepted_write_breaks_nothing failed on a random seed during this phase's just check; the persisted seed fails identically on the clean base 9afe5a6b. The proptest-regressions file it wrote was deleted, not committed, so the failure stays intermittent. [from sase-1yx.4.1.1]

[2026-12-16T15:05:23Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: [flake] bob-cli highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — under full parallel lib-suite load the relock after dropping the held lock returns name_busy ("free again once the first print installs"); passes alone and on rerun, and also failed once on the clean-base 9afe5a6b build. Likely a flock fd briefly inherited by a child another test thread forked. [from sase-1yx.4.1.1]

[2026-12-16T15:05:29Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: [flake] bob-cli dataview::tasks::index::tests::warm_task_facts_rehydrate_clock_and_dependency_state — failed once (assertion !second_dependent.is_blocked) in a full lib run on a heavily loaded host, then passed alone and in the next two full runs on the unchanged tree. [from sase-1yx.4.1.1]

[2026-12-16T15:05:36Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: list agents.writer in bob-cli docs/reference/configuration.md once that page has word headroom (dev-b) — it sits at about 5999/6000 words, so even a 5-word mention fails the docs-check budget lint; the key is documented in docs/agents.md#writer-pin (an exempt contract page) for now. [from sase-1yx.4.1.1]

[2026-12-16T15:05:42Z · sase-1yx.4.1.land] DEV-CLOSE: dev-a · bob-cli commit for sase-1yx.4.1.2 (SASE_BEAD trailer, committed at this turn's finalize) · writers covered: shared vault_rewrite::run (themes rename/split/migrate, relations rename/reverse, prose convert, periods ensure/migrate) and host_catalog::txn::apply_and_commit (task tidy, rename-drawer, albums, notebooks, areas, projects sync, records tidy, bank) at the transaction boundary; gaps note + gaps sync (commit_note); capture-pomodoro-name (day note + retypes); periods update (whole note; fields are frontmatter so defense-in-depth) and periods draft (period Review body, found by re-verify); gcal sync/gcal note (sync_day; titles/descriptions are already escaped, guard is defense-in-depth); gkeep pull (target note, dry run + CAS replan); task restore --reopen via a new open-task count in the shared FamilyTagCounts scan (reopening a closed tagged task now counts as an add at every guarded boundary), with task move/restore surfacing agent_request_refused in dry runs and live runs. Removing a family tag stays allowed everywhere; each writer has both-direction tests. [from sase-1yx.4.1.2]

[2026-12-16T15:05:48Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: bob-cli · guard Gmail vault writers against #agent family adds — gmail save/sync/link and compose new/reply/draft/send (src/native/gmail/save.rs, link.rs, compose/mod.rs, compose/finalize.rs) write subject/body text into vault Markdown with no agent-signature refusal; prove escaping or route them through agent_tags::refuse_added_for_agent. [from sase-1yx.4.1.2]

[2026-12-16T15:05:55Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: bob-cli · guard refs writers and the queued ref-job fallback — highlights_ref sync/create/meet/overwrite and ref_tasks::insert write external titles/annotations unguarded; ref_jobs/fallback.rs later writes the captured line from the worker, outside capture's batch_text_files check (gkeep's clip pre-pass also reaches these); refuse at capture time for text a queued ref job will write. [from sase-1yx.4.1.2]

[2026-12-16T15:06:01Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: bob-cli · surface agent_request_refused from every apply_plan consumer — task merge, task relate, randomize, collect_done and ref reparent report ReasonCode::AgentRequestRefused under generic codes (e.g. guarded_write_failed); map it to agent_request_refused as task move/restore now do. [from sase-1yx.4.1.2]

[2026-12-16T15:06:07Z · sase-1yx.4.1.land] DEV-CLOSE: dev-c · bob-cli bob-claim commit on base 3626fcb8 (landed by this phase finalizer) · facts now true at the bob layer: a claim records no host and no launched_at (unknown until the host reports); update -H/-M/-p correct host, model and project (empty clears); -l/-d set launched_at/ended_at from host-attested values, and an implicit ended_at is stamped only for a launched run and never overwrites an attested one; generations on dispatch notes are ordered by request, so a newer worker run is no longer treated as older (manual-bind notes keep the run comparison); review vs review_thin stays the caller choice and host_commits/host_artifacts are recorded exactly as given. Remaining part for phase harvest: actually supplying the real values (host/model/launched_at from agent_meta.json, ended_at and host_* from done.json) on every tick, for dispatch and manual-bind notes alike — close that part from harvest. [from sase-1yx.4.1.4]

[2026-12-16T15:06:14Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: [flake] bob-cli highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — corroboration of the sase-1yx.4.1.1 note: failed again (name_busy "free again once the first print installs") in this phase first full lib run under parallel load, then passed alone 3/3 and in the next full just check on the same tree; unrelated to agents code. [from sase-1yx.4.1.4]

[2026-12-16T15:06:20Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: [flake] bob-cli lib suite flakes still fail just check under load — native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time (name_busy on relock; already proposed on sase-1yx.4.1.1, reproduced there on clean base 9afe5a6b) failed in 2 of 3 full sase tool run check runs here and passes alone; highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width and swap_preserves_identifier_and_drops_source_in_native (dev-4) failed once in a 16-thread lib run and passed on the immediate rerun of the unchanged tree. Neither touches agents or task_warning_row code. [from sase-1yx.4.1.5]

[2026-12-16T15:06:26Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: sase-bob tick (sase-1yx.4.1.7) cannot self-clear a refusal row once the tag is removed — a refused request is usually not anchored yet, so its locator is the id-less stable key path@hex8[~N], which hashes the task description including #agent; after Bryan removes the tag the key no longer resolves and bob agents refuse --clear exits 2 task_not_found. Likewise refuse (incl. --clear) refuses a Done/Cancelled task per plan, so a row on a task closed while refused stays until archive. Options: anchor before refusing, re-resolve the old key by intent_digest minus family tags, or add a bob-cli sweep that clears ⚠️ AGENT rows under tasks that are no longer tagged or open. [from sase-1yx.4.1.5]

[2026-12-16T15:06:33Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: bob-cli task layout treats managed warning rows (⚠️ AGENT: and ⚠️ **GMAIL ROUTE:**) as authored loose notes — task_children/task_block_layout never classify them, so a first-req scoop can file a refusal row into a NOTES drawer; refuse only matches direct children, so it would then add a second row and leave the scooped one stale. Classify both markers as managed children that tidy and scoops leave in place. [from sase-1yx.4.1.5]

[2026-12-16T15:06:39Z · sase-1yx.4.1.land] PROPOSED FOLLOW-UP: mention bob agents refuse in the agents contract summary (docs/agents.md frontmatter description, docs/_meta/contracts.yml, regenerated docs/README.md and docs/develop/contracts.md table, tools/docs/tests/test_contracts.py README_TABLE_SHA256) — left unchanged in bob-refuse to avoid a five-file conflict with the concurrent bob-claim phase; land agent can fold it in with claim wording. [from sase-1yx.4.1.5]

[2026-12-16T15:06:46Z · sase-1yx.4.1.land] DEV-CLOSE: dev-d · bob-plugins chip-states commit on base 2d0f6b3b (landed by this phase finalizer) · new scripts/bob-cli-checkout.cjs resolves bob-cli as BOB_CLI_DIR (never falls through) else the nested layout five levels above scripts/, and exports one skip message. The re-verified list is 9 files, not 7: the 7 named plus test-ledger-tools-planned-today.cjs and test-ledger-tools-snooze-definition-marks.cjs (the clean-base npm test:unit from this external checkout failed 12 tests in exactly those 9 files). Every test that reads a bob-cli file now skips with that one message; snooze-model-vectors.cjs and gap-notes-model-vectors.cjs honor BOB_CLI_DIR; the block-id-prompt prose replay was split from its byte check so the replay still runs; woken-pills reads canonical lazily and seeds its interaction tests from the pinned plugin copy. Outside the layout: 13 SKIP, 0 fail. With BOB_CLI_DIR=<bob-cli master a53c7b6e>: the 9 files run 121 tests, 0 skipped, 0 fail (copies still byte-identical). An invalid BOB_CLI_DIR fails loudly (ENOENT), never skips. [from sase-1yx.4.1.6]

[2026-12-16T15:06:52Z · sase-1yx.4.1.land] DEV-CLOSE: dev-g · bob-plugins chip-states commit on base 2d0f6b3b (landed by this phase finalizer) · task-status-cycler now carries the byte-identical stripAgentLinks twin (014a-agent-links-twin.js, header updated in all four copies) and 218-agent-links-exports.js; pomodoroClockTaskLabel strips first (so the pomodoro_clock_mixed notice reads "it also links Fix the parser", not the alias tail), and successorDisplayText strips before cleanDescription on the raw-line path and on the task.text fallback (trimmed only when a link was removed). Checked bob-project-tasks (snapshot commands only), bob-chips (labels come from fence info, never a task line) and bob-mail (labels from mail frontmatter; hop targets are links, not titles): none derives a task title, so nothing to strip there. test-agent-links-strip.cjs now covers four twins and asserts every plugin carryi

… and 16169 more characters

## Dependencies

- **Depends on:** [sase-1yx.1](sase-1yx.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.5](sase-1yx.5.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.6](sase-1yx.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) | [sase-1yx.4](sase-1yx.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1nm][1] | Inspect Epic 2 (#agent dispatch) bead and child plan/notes | 1 |
| read-by | [agent:research.78.cdx][2] | Verify an xlarge phase's child epic ID and resolution | 2 |
| read-by | [agent:research.78.gem][3] | Inspect how xlarge phases spawn child epics under sase-1yx | 1 |
| read-by | [agent:sase-1yx.4.1.land][4] | Verify the manifest note text landed verbatim | 2 |
| read-by | [agent:sase-1yx.5--1][5] | Need exact revision floors, approved config and go-live tests in note 40 | 4 |
| read-by | [agent:sase-1yx.5--3][5] | Need dispatch rollout manifest and pre-enable settings before reverting the approved config diff | 1 |
| read-by | [agent:sase-1yx.6.1.land][6] | Check epic 2 ROLLOUT MANIFEST note format as reference for epic 3 manifest | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nm/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.78.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.78.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.5.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->
