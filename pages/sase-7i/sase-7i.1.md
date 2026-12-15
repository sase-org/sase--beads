# Bead: sase-7i.1 — Once-per key release in the Rust chop engine

[Bead Pages](../README.md) / [sase-7i](README.md) / sase-7i.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7i.1`
**Created:** 2026-07-19 13:20:02 EDT
**Plan:** [202607/fix\_toobig\_split\_chop\_dedupe.md](https://github.com/sase-org/sase--plans/blob/main/202607/fix_toobig_split_chop_dedupe.md)

## Description

'Once-per key release in the Rust chop engine' section: add a release_chop_once_per engine operation to sase-core with a pyo3 binding and a thin axe_chop_facade wrapper so the runner can remove recorded once-per keys from the seen document.

## Notes

[2026-07-19T17:46:32Z · bryanbugyi34@gmail.com] COMMIT: 344d4ab42

[2026-07-30T22:08:23Z · bryanbugyi34@gmail.com] [2026-07-19T17:42:41Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented release_chop_once_per in sase-core with typed wire request/result, shared seen-document validation, exact/idempotent key removal, PyO3 export, Python facade, and locked atomic seen-store persistence helper. Added Rust engine/schema tests and Python facade/policy contract coverage. Verification: focused Python tests passed (14); sase-core cargo fmt, clippy -D warnings, and full workspace tests passed. SASE just check passed all format/lint/validation stages and 19,271 tests; its full test lane has two unrelated reproducible baseline failures in the stale Git-lock mock and epic clan PNG snapshot.

## Dependencies

- **Blocks:** [sase-7i.3](sase-7i.3.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7i.5](sase-7i.5.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7i.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7i.1/README.md) | [sase-7i.1](sase-7i.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@72969c1`](https://github.com/sase-org/sase-core/commit/72969c1aa06a8c84bf38fc85e5d1c40d24928649) | feat(axe): support releasing chop once-per keys (sase-7i.1) | [sase-7i.1](sase-7i.1.md) | 2026-07-19 13:46:01 EDT |
| sase | [`05c9c1c`](https://github.com/sase-org/sase/commit/05c9c1ccab5c9e8cf4769a09d8a1398aad718626) | feat(axe): persist released chop once-per keys (sase-7i.1) | [sase-7i.1](sase-7i.1.md) | 2026-07-19 13:46:42 EDT |
