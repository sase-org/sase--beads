# Bead: sase-1xe.8 — Sudo runs settle when output looks like a credential (sase-1nl)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.8` · **Size:** medium
**Created:** 2026-12-12 10:09:03 EST · **Closed:** 2026-12-12 20:20:16 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

sudo_receipt: sanitize credential-shaped text in sudo command output before the ledger is fitted and stored, while still refusing credential-shaped request data and receipt fields (sase-1nl).

## Notes

[2026-12-13T01:20:01Z · sase-1xe.8--1] PROPOSED FOLLOW-UP: Revalidate the already-closed sase-10p failure: check reported tests/turns/test_turns_substrate.py::test_shell_done_marker_writers_stamp_finished_at_through_shared_helper as KNOWN (witness e0827017d6a7de32ef37ddb7b072e856); sase-10p records clean-stash reproduction but was later closed as fixed on HEAD. This is outside the sudo receipt change.

[2026-12-13T01:20:16Z · sase-1xe.8--1] Implemented sudo output and diagnostic redaction before fitting/validation; retained rejection of credential-shaped keys and other fields. just fmt, all four requested focused selections, Symvision, and all new check stages pass. sase tool run check reported no_new_failures with one KNOWN unrelated failure documented in the proposed follow-up; epic-symbol check is clear.

## Dependencies

- **Depends on:** [sase-1xe.7](sase-1xe.7.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1xe.9](sase-1xe.9.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.8.md) | [sase-1xe.8](sase-1xe.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`335ada5`](https://github.com/sase-org/sase/commit/335ada5f529c2b7efddcf004c823599998184511) | fix(sudo): redact credential values from run receipts | [sase-1xe.8](sase-1xe.8.md) | 2026-12-12 20:22:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xe.8--1][1] | Resume phase after monitored environment rebuild; confirm scope, prior evidence, and close criteria | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.8.md

<!-- sase:referenced-by:end -->
