# Bead: sase-yh.5.4 — Finish stitch recovery deadline and published-core landing

[Bead Pages](../README.md) / [sase-yh.5](sase-yh.5.md) / sase-yh.5.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-yh.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-yh.5.land.md) · **Assignee:** `sase-yh.5.4.land`
**Created:** 2026-09-09 09:27:42 EDT · **Closed:** 2026-09-09 11:07:38 EDT
**Plan:** [202609/finish\_stitch\_recovery\_landing.md](https://github.com/sase-org/sase--plans/blob/main/202609/finish_stitch_recovery_landing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/finish_stitch_recovery_landing.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/finish_stitch_recovery_landing.md

<!-- sase:links:end -->

## Description

Hidden artifact-sidecar setup obeys the chop deadline, and SASE's published Rust core floor, lock, and revision pin select the first complete release containing the authenticated checkpoint recovery contract without regressing newer core consumers.

## Notes

[2026-09-09T15:07:38Z · sase-yh.5.4.land] Verified the linked plan and the sole closed child sase-yh.5.4.1, including both child notes and commit 1a32558a2. Source audit confirmed _ensure_hidden_document_root now forwards the chop monotonic deadline into ensure_sidecar_sdd_clone, whose clone, retry sleep, pull Git runner, and lock factory all bound work to that deadline while the preexisting mismatch, dirty, missing-upstream, and unpublished-clone guards remain non-destructive. Focused deadline/recovery/queue/binding verification passed 52 tests. Published-core integration is complete: concurrent post-start commit 20c7b9804 ratcheted pyproject.toml and uv.lock to the first complete release 0.32.54 and sase-core-revision.txt to a6d40bad; ratchet reports are current, the exact published-floor probe returned ok, and core ancestry/source confirm schema-2 authenticated checkpoint recovery plus the star-alias, unconditional queue, release-format, and later machine-setup contracts. Other post-start commits 72b76bae6 and 562e855bc affect only ACE usage UI and pager chrome and need no integration; no commit landed after the epic commit. PROPOSED FOLLOW-UP sase-yh.5.4.1 note #1 is unrelated test-cost CPU-budget instability and was recorded as a new +1 on exact existing task sase-xc; no duplicate task was created. Epic-symbol audit was clean.
