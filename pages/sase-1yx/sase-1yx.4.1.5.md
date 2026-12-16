# Bead: sase-1yx.4.1.5 — bob-cli · bob agents refuse and the marker-parameterized warning row

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.5` · **Size:** medium
**Created:** 2026-12-15 16:20:19 EST · **Closed:** 2026-12-15 22:55:25 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

bob-refuse: parameterize the Gmail route warning helper by marker and add writer-pinned `bob agents refuse --task --reason --fix [--clear]` that writes one self-clearing ⚠️ AGENT row.

## Notes

[2026-12-16T03:54:38Z · sase-1yx.4.1.5] PROPOSED FOLLOW-UP: [flake] bob-cli lib suite flakes still fail just check under load — native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time (name_busy on relock; already proposed on sase-1yx.4.1.1, reproduced there on clean base 9afe5a6b) failed in 2 of 3 full sase tool run check runs here and passes alone; highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width and swap_preserves_identifier_and_drops_source_in_native (dev-4) failed once in a 16-thread lib run and passed on the immediate rerun of the unchanged tree. Neither touches agents or task_warning_row code.

[2026-12-16T03:54:57Z · sase-1yx.4.1.5] PROPOSED FOLLOW-UP: sase-bob tick (sase-1yx.4.1.7) cannot self-clear a refusal row once the tag is removed — a refused request is usually not anchored yet, so its locator is the id-less stable key path@hex8[~N], which hashes the task description including #agent; after Bryan removes the tag the key no longer resolves and bob agents refuse --clear exits 2 task_not_found. Likewise refuse (incl. --clear) refuses a Done/Cancelled task per plan, so a row on a task closed while refused stays until archive. Options: anchor before refusing, re-resolve the old key by intent_digest minus family tags, or add a bob-cli sweep that clears ⚠️ AGENT rows under tasks that are no longer tagged or open.

[2026-12-16T03:55:03Z · sase-1yx.4.1.5] PROPOSED FOLLOW-UP: bob-cli task layout treats managed warning rows (⚠️ AGENT: and ⚠️ **GMAIL ROUTE:**) as authored loose notes — task_children/task_block_layout never classify them, so a first-req scoop can file a refusal row into a NOTES drawer; refuse only matches direct children, so it would then add a second row and leave the scooped one stale. Classify both markers as managed children that tidy and scoops leave in place.

[2026-12-16T03:55:09Z · sase-1yx.4.1.5] PROPOSED FOLLOW-UP: mention bob agents refuse in the agents contract summary (docs/agents.md frontmatter description, docs/_meta/contracts.yml, regenerated docs/README.md and docs/develop/contracts.md table, tools/docs/tests/test_contracts.py README_TABLE_SHA256) — left unchanged in bob-refuse to avoid a five-file conflict with the concurrent bob-claim phase; land agent can fold it in with claim wording.

[2026-12-16T03:55:25Z · sase-1yx.4.1.5] bob-refuse landed in bob-cli (on origin/master c8a1ebc9; committed by this turn's finalizer). Delivered: (1) src/native/task_warning_row.rs — marker-parameterized warning_child(indent, marker, body), existing_warning/apply_warning_edit(contents, task_line, marker, …) and edit_rows (exactly one row or none). Gmail's route_warning_child/existing_warning/apply_warning_edit in gmail/sync/health.rs are now thin wrappers binding ⚠️ **GMAIL ROUTE:**; their existing tests are unchanged and pass, and a new test proves byte identity through the shared helper. (2) bob agents refuse -t LOCATOR -r REASON -F FIX -o dispatch [-c] [-f json]: writer-pinned via require_dispatch_writer, planned under lock_vault, stale_note guard plus atomic write; one direct-child '- ⚠️ AGENT: <reason> · <fix>' row (requests::AGENT_REFUSAL_MARKER/is_refusal_row) inserted under the task line with the task's child indent, replaced in place with duplicates deleted, --clear deletes; rows under nested subtasks untouched; task line/tags/lane untouched; closed task exits 2 task_closed; empty text exits 2 invalid_value; reason/fix through gmail inert_single_line. JSON: changed, action (added|replaced|cleared|unchanged), locator, path, line, row, digest, intent_digest, note_revision. Wired in runner/native/completion/catalog exclusions; docs/agents.md #refuse section + JSON + error rows; regenerated docs/reference/cli. Tests: 9 unit (add/replace/clear/replay, intent_digest stable across all three with digest moving, Gmail and agent rows never touch each other, inert #tag/[[…]]/[k:: v]/<% %>/^id, exactly-one + nested rows, indentation and CRLF, closed/empty/missing refusals, stale install) + 4 CLI (pin unset/other/match, full cycle with requests intent_digest, refusals, help order). Verified: cargo fmt + clippy clean; just docs-check passes; full sase tool run check green on every target except the bob-obsidian lib target, whose only failure in a captured full-workspace run was the known load flake highlights_ref::queued_names::one_stem_is_named_by_one_print_at_a_time (10119 other lib tests passed; a separate 16-thread lib rerun passed all 10106 tests). Flakes and follow-ups are recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [sase-1yx.4.1.1](sase-1yx.4.1.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.4.1.7](sase-1yx.4.1.7.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.5/README.md) | [sase-1yx.4.1.5](sase-1yx.4.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.1][1] | check sibling phase status to avoid conflicts | 1 |
| read-by | [agent:sase-1yx.4.1.4][2] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.5][3] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-1yx.4.1.land][4] | Need exact note text for the verbatim rollup to sase-1yx.4 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->
