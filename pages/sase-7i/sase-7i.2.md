# Bead: sase-7i.2 — Relink wait\_on chains across dedupe-skipped proposals

[Bead Pages](../README.md) / [sase-7i](README.md) / sase-7i.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7i.2`
**Created:** 2026-07-19 13:20:08 EDT
**Plan:** [202607/fix\_toobig\_split\_chop\_dedupe.md](https://github.com/sase-org/sase--plans/blob/main/202607/fix_toobig_split_chop_dedupe.md)

## Description

'Relink wait_on chains across dedupe-skipped proposals' section: change apply_chop_once_per so a proposal whose wait_on dependency was skipped as a once-per duplicate is relinked to its nearest accepted ancestor instead of being skipped, with launch and preview plumbing for the remapped waits.

## Notes

[2026-07-19T17:42:59Z · bryanbugyi34@gmail.com] COMMIT: 7ef34829e

[2026-07-30T22:08:27Z · bryanbugyi34@gmail.com] [2026-07-19T17:39:04Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented transitive once-per wait_on relinking with effective wait mappings carried through proposal previews and launch dataclasses. Added policy coverage for duplicate chain heads, middle links, consecutive duplicates, ID/index references, and no surviving ancestor, plus runner coverage for emitted %wait directives. Focused suites: 18 passed; new tests after formatting: 4 passed. just check cleared all non-test gates; full tests reached 19,271 passed/7 skipped with four unrelated failures, two of which passed on rerun; persistent baseline failures were an obsolete _git_lock_retry_delays test patch target and a 107-pixel TUI golden drift.

[2026-07-30T22:08:31Z · bryanbugyi34@gmail.com] [2026-07-19T17:41:30Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 232558d9e

## Dependencies

- **Blocks:** [sase-7i.5](sase-7i.5.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7i.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7i.2/README.md) | [sase-7i.2](sase-7i.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7ef3482`](https://github.com/sase-org/sase/commit/7ef34829ef0a31143a358bab6e6ccb85006046dc) | fix(axe): relink waits across deduped chop proposals (sase-7i.2) | [sase-7i.2](sase-7i.2.md) | 2026-07-19 13:42:53 EDT |
