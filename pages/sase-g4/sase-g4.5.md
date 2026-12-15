# Bead: sase-g4.5 — Land the plan-header validation epic

[Bead Pages](../README.md) / [sase-g4](README.md) / sase-g4.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.ty](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.ty/README.md) · **Assignee:** `sase-g4.5` · **Size:** small
**Created:** 2026-08-06 09:06:30 EDT · **Closed:** 2026-08-06 11:04:14 EDT
**Plan:** [202608/plan\_header\_validation.md](https://github.com/sase-org/sase--plans/blob/main/202608/plan_header_validation.md)

## Description

land: verify the combined tree end to end against a real malformed plan, run `just check-full` and `just symvision`, deploy the skill/explain text if it changed, file the collected follow-ups with /sase_new_task, and close the epic.

## Notes

[2026-08-06T15:03:42Z · sase-g4.5] PROPOSED FOLLOW-UP: approval-time plan archive has been failing silently since 2026-07-31 — every call raises ValueError: No workspace plugin detected a workflow type for '/home/bryan/.sase/projects/.sase' from get_workspace_directory (56 warnings in ~/.sase/logs/tui.log), and both call sites (plan_approval_actions.py:462, _notification_plan_background.py:54) swallow it into a log instead of surfacing it; unrelated root cause from this epic, deserves its own task bead.

[2026-08-06T15:03:57Z · sase-g4.5] PROPOSED FOLLOW-UP: `sase bead work --dry-run` prints `✓ Archived ... (preview; no files written)` from a destination computation (plan_archive_destination) without ever calling archive_plan_file, so the preview claims more than it checked; after this epic the specific failure it used to paper over (a malformed header block reaching archive) is impossible, but the preview line is still misleading for any other future archive-time failure.

[2026-08-06T15:04:14Z · sase-g4.5] Verified the combined tree end to end against a real malformed plan (trailing-text PARENT bullet): sase plan validate reports header-invalid with path/line/reason/remedy (exit 1); sase bead work --dry-run now fails at up-front validation instead of previewing a false-green archive; sase plan validate --explain shows the rewritten PLAN_HEADER_BLOCK_NOTE stating the rule. Ran the full targeted suite (tests/main/test_plan_links_validate_handler.py, test_plan_gates.py, test_bead/test_cli_work_from_plan.py, sdd/test_plan_archive.py, test_plan_validate.py — 92 passed) plus just check-full (fmt, keep-sorted, ruff, mypy, pyscripts, changelog, symvision, toobig, SASE validation, committed-plans, full test suite — all green; symvision is check-full's own lint step, no separate run needed). Rescanned the corpus: sase/repos/plans is 3138 canonical / 318 missing / 0 invalid, and ~/.sase/plans is 41 canonical / 1158 missing / 0 invalid (selection_soundness.md's PARENT bullet is already repaired). No skill source under src/sase/xprompts/skills/ references plan_explain.py or PLAN_HEADER_BLOCK_NOTE, so there is nothing to redeploy. Filed the two plan-listed proposed follow-ups (silent approval-time archive failure since 2026-07-31; misleading --dry-run archive preview) as notes on this bead for the epic land process to triage. Did not close the parent epic sase-g4.

## Dependencies

- **Depends on:** [sase-g4.1](sase-g4.1.md) ✓ · ⧖ 2026-08-06
- **Depends on:** [sase-g4.2](sase-g4.2.md) ✓ · ⧖ 2026-08-06
- **Depends on:** [sase-g4.3](sase-g4.3.md) ✓ · ⧖ 2026-08-06
- **Depends on:** [sase-g4.4](sase-g4.4.md) ✓ · ⧖ 2026-08-06
