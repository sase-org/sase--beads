# Bead: sase-7i.4 — Consult dismissed bundles before fail-closing chop completions

[Bead Pages](../README.md) / [sase-7i](README.md) / sase-7i.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7i.4`
**Created:** 2026-07-19 13:20:17 EDT
**Plan:** [202607/fix\_toobig\_split\_chop\_dedupe.md](https://github.com/sase-org/sase--plans/blob/main/202607/fix_toobig_split_chop_dedupe.md)

## Description

'Consult dismissed bundles before fail-closing chop completions' section: make the chop lifecycle's _agent_completion fall back to the dismissed-bundle archive when done.json is missing, so dismissed successful agents finalize as action_succeeded.

## Notes

[2026-07-19T17:39:29Z · bryanbugyi34@gmail.com] COMMIT: 0d2d48e64

[2026-07-30T22:08:34Z · bryanbugyi34@gmail.com] [2026-07-19T17:37:47Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented exact-artifact-timestamp dismissed-bundle fallback in chop lifecycle: top-level DONE bundles now prove success; FAILED, KILLED, unknown, and missing bundles remain fail-closed. Added root-versus-step and failure-state coverage. Focused lifecycle tests: 5 passed. just check formatting, lint, mypy, symvision, validation passed; full pytest had unrelated concurrent-suite failures, and serial rerun left only the pre-existing stale-lock test patching removed _git_lock_retry_delays.

## Dependencies

- **Blocks:** [sase-7i.5](sase-7i.5.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7i.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7i.4/README.md) | [sase-7i.4](sase-7i.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`807ece1`](https://github.com/sase-org/sase/commit/807ece1d0eef6401290a4d1c7108d44a13285885) | fix(axe): recover dismissed chop completions (sase-7i.4) | [sase-7i.4](sase-7i.4.md) | 2026-07-19 13:39:38 EDT |
