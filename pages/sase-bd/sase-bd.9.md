# Bead: sase-bd.9 — Land bead close integrity — unblock the core release and finish the repair

[Bead Pages](../README.md) / [sase-bd](README.md) / sase-bd.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bd.9.land`
**Created:** 2026-07-30 16:13:37 EDT · **Closed:** 2026-07-30 18:55:26 EDT
**Plan:** [202607/bead\_close\_integrity\_landing.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_close_integrity_landing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/bead_close_integrity_landing.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/bead_close_integrity_landing.md

<!-- sase:links:end -->

## Description

The declared `sase-core-rs` floor names a published release that actually contains `note_appended` and `bead_doctor_report`, so an ordinary install can read the live bead store and the `published-core-minimum-smoke` CI lane is green; the beads still carrying dropped note revisions are either restored or explicitly declined by the user, with the decision recorded; and epic `sase-bd` is closed with its plan file marked done.

## Notes

[2026-07-30T22:55:26Z · sase-bd.9.land] Land verification for sase-bd.9. VERIFIED AGAINST SOURCE AND THE LIVE STORE, not agent self-reports. (1) core-clippy: commit 407965e is real in sase-core; crates/sase_core/src/bead/read.rs:232 now uses the '?' form and the hidden needless_borrow in the parity test is gone; sase-core master CI has been green since. (2) core-release: tag v0.15.0 -> 803ff81 exists and carries 160ff9e, 293ccb2, 81a82d5 and 6468cb9; v0.16.0 has since shipped on top of it. (3) floor-bump: the epic set >=0.15.0,<0.16.0 in f115e8f7a; a later unrelated epic (sase-bf, commit 2b95bd329) raised it to >=0.16.0,<0.17.0 and updated tests/test_sase_core_rs_telemetry_smoke_tool.py and uv.lock (locked 0.16.0) consistently, so the floor stayed honest and got stronger rather than regressing. The real acceptance test is independently green: CI job 'published-core-minimum-smoke' on master HEAD 668bf209d passed, meaning the exact declared minimum installed from PyPI with no source checkout or override exposes every required binding including bead_doctor_report. Core source confirms NoteAppended (events.rs:119/141) and first-close preservation (events.rs:755-757 only stamps closed_at when not already closed), and bead_doctor_report is exported at crates/sase_core_py/src/lib.rs:3496. (4) lost-notes: the restore genuinely ran under real user approval -- the phase agent raised gate custom-69fcbb88-1a72-4c3e-b8f0-6393c0c29fac and stopped without mutating anything while it was pending; the user approved it afterwards and the executor produced beads commit 44648af restoring 393 revisions across events/streams only. 'sase bead history --lost-notes' now reports none and 'sase bead doctor' shows no projection drift with the census unchanged at 450 redundant closes across 312 beads. GAP FOUND AND FIXED: the phase's own 'done when' -- record the outcome on sase-bd.8 -- was never met (sase-bd.9.4 closed with no note at all, the exact failure mode this epic exists to correct). I wrote that note on sase-bd.8 and backfilled an honest note on sase-bd.9.4. sase-b8.8 still projects its first close, 2026-07-30T16:10:17Z. (5) INTEGRATION: reviewed all nine commits landed since this epic started (84d47aa78..668bf209d). Only two touch this epic's surface: 2b95bd329 (floor bump, integrates correctly as above) and 3b6f58960 (refactor(cli): split bead parser registrations), which preserved every flag this epic depends on -- --force in parser_bead_lifecycle.py:35, --lost-notes/--restore/--yes in parser_bead_queries.py:58-72 -- with the honest close-outcome rows (Closed / Already closed / Noted) intact in cli_crud.py:234-258 and doctor repair still routed through core. No duplication or conflict found, and no stale references to the old 0.14.2/0.15.0 floor remain anywhere in src/, tools/, tests/, docs/ or .github/. NOT MINE, REPORTED NOT FIXED: 'just lint' fails on two stale --epic-symbol entries at Justfile:273-274 for the now-closed sase-bf epic (coerce_var_value, decode_var_value have no src/ callers); master also has an unrelated ACE TUI test failure and two SDD plan-link errors in the plans sidecar. All belong to sase-bf's landing, not to this epic; I did not delete another epic's just-shipped code.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bd.9.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.9.land/README.md) | [sase-bd.9](sase-bd.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@6a1d8ae`](https://github.com/sase-org/sase--plans/commit/6a1d8aedec49259f1c35a1b178042584b90674e9) | docs(plans): mark bead\_close\_integrity\_landing plan done | [sase-bd.9](sase-bd.9.md) | 2026-07-30 18:57:47 EDT |
