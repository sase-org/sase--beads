# Bead: sase-229.4 — Show sections in bead detail, modals, pages, gates and mobile

[Bead Pages](../README.md) / [sase-229](README.md) / sase-229.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.a0.plan.md) · **Assignee:** `sase-229.4` · **Size:** medium
**Created:** 2026-12-21 15:41:20 EST · **Closed:** 2026-12-21 22:17:19 EST
**Plan:** [202612/bob\_task\_section.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_section.md)

## Description

detail-surfaces: in sase, render promoted sections above Description in the Artifacts detail, preview and editor modals, issue seeding, bead pages, gate previews, TUI filter and mobile helper.

## Notes

[2026-12-22T03:14:42Z · sase-229.4] PROPOSED FOLLOW-UP: Flaky test_prepare_workspace_clears_stale_lock_before_clean — tests/test_axe_runner_utils_workspace.py left the aged index.lock in place once in the loaded full test lane (ToolRun 347c0482b38ebeaabc366c835975ad26, triage NEW, no owner) and passed 7/7 when run alone on the same tree. The sase-229.4 diff does not touch workspace preparation or lock recovery. No bead tracks this node.

[2026-12-22T03:14:51Z · sase-229.4] PROPOSED FOLLOW-UP: Commit tests for the cli-and-agents section output — commit 40e4faf16f added section rendering to bead show, read, JSON, compact search and swarm briefs but changed no test files. sase-229.4 added tests for the shared adapter, Markdown helper and search text only, so the plain-versus-fenced CLI output, the task_type_sections JSON key and the fenced swarm brief have no committed regression test.

[2026-12-22T03:15:01Z · sase-229.4] Check evidence: ToolRun 347c0482b38ebeaabc366c835975ad26 passed every lint gate and 68633 tests with 5 failures, none from this phase. test_lean_waiter_import_firewall and test_ready_marker_leaf_is_stdlib_only fail identically on the clean base tree (sase-21k). test_admitted_run_executes_its_child_once passed alone (sase-1xh). test_bump_microbench_stays_within_two_microseconds is intermittent at 2.01-2.79 us against a 2.0 us limit (triage KNOWN, possible owner sase-21l). test_prepare_workspace_clears_stale_lock_before_clean passed 7/7 alone (follow-up above).

[2026-12-22T03:17:19Z · sase-229.4] Promoted sections now lead Description in the Artifacts detail and its copied Markdown, the preview card, the bead editor (read-only), Create Issue seeding, bead pages, and triage and snooze gate previews. The Beads filter matches the same typed values as sase bead search, and the mobile helper emits task_type_sections. The shared Markdown helper now writes hard breaks, because Textual and hosted Markdown fold single newlines. Fixed on the way: the mobile helper sent task_type_fields null for untyped beads, which the gateway wire type rejects since the core-sections phase; empty values are now omitted. Verified: new tests cover every surface, including gate round trips for a task containing its own Description and Notes headings; 16 existing bead goldens unchanged and 2 new ones inspected and stable under UTC and local time; all lint gates pass; 5 unrelated full-lane failures are recorded in the notes.

## Dependencies

- **Depends on:** [sase-229.2](sase-229.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-229.6](sase-229.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-229.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.4/README.md) | [sase-229.4](sase-229.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`928d010`](https://github.com/sase-org/sase/commit/928d0100e74b4540a2245581dc379f1d03a01a15) | feat(beads): show task-type sections in detail, modals, pages, gates and mobile | [sase-229.4](sase-229.4.md) | 2026-12-21 22:19:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-229.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-229.6][2] | Prior phase notes for the writer phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.6/README.md

<!-- sase:referenced-by:end -->
