# Bead: sase-1aq.10.7.5.7 — Deploy the settled-receipt contract to both hosts and prove it live

[Bead Pages](../README.md) / [sase-1aq.10.7.5](sase-1aq.10.7.5.md) / sase-1aq.10.7.5.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.land` · **Assignee:** `sase-1aq.10.7.5.7.land`
**Created:** 2026-09-27 02:20:32 EDT · **Closed:** 2026-09-27 06:33:53 EDT
**Plan:** [202609/1aq\_receipts\_matched\_live\_proof.md](https://github.com/sase-org/sase--plans/blob/main/202609/1aq_receipts_matched_live_proof.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/1aq_receipts_matched_live_proof.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:b02a5484229526d3fdf7cb20 | attached via sase artifact create --bead |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/1aq_receipts_matched_live_proof.md

<!-- sase:links:end -->

## Description

Apollo and Athena run the same sase and sase-core build, one that contains the exact_ops_receipts contract. From Athena, a live exact stop and retry against Apollo settle certainly, a fresh dispatch can be stopped before the owner snapshot rebuilds, and a killed row keeps its retry context.

## Notes

[2026-09-27T09:02:54Z · sase-1aq.10.7.5.7.land] LAND AUDIT (interrupted, resumes after child plan): phases .1-.3 verified. .1: 48c3e0ddc5 matches plan (acceptance_window before request, timeout_seconds passed, TypeError fallback gone, fakes take retain_for_retry). .2/.3 notes + evidence file:explicit:1b071b131efc527dce16b7a1 reviewed. REMAINING EPIC WORK: .3 left a sase-core host_liveness.rs claims-cache fix UNCOMMITTED in Apollo's primary sase-core checkout and deployed only to Apollo's .so, so hosts no longer run the same build (violates epic goal) and Apollo's dirty sase-core checkout will block sase update. Diff backed up as file:explicit:b02a5484229526d3fdf7cb20; child epic plan lands it and reconverges both hosts. Integration: post-epic commits 90d6138504/06265d377e/8b877f99f9/faaf69757b are docs/TUI refactors; none duplicate or conflict. FOLLOW-UP ROUTING: .1#1 clean-base reds declined (already owned by sase-19i.7.3.3.3.3, sase-1ab, sase-1ay per plan); .2#2 index version-ahead crash -> new task sase-1az; .2#3 Athena artifact_links_aggregate stale -> +1 sase-ua (same defect); .3#1 land claims-cache fix -> epic work, child plan; .3#2 precondition refusals surface uncertain -> +1 sase-zz (same defect); .3#3 index row at launch-accept -> new task sase-1b0. epic-symbols: none.

[2026-09-27T10:33:53Z · sase-1aq.10.7.5.7.4.land] Rechecked after child sase-1aq.10.7.5.7.4 closed. The interrupted land audit's only remaining epic work was the uncommitted Apollo-only host_liveness claims-cache fix and the resulting build skew. That child landed da93d01 on sase-core master, reconverged Apollo and Athena onto the same build that contains it (sase ee40b1444 / sase-core-rs 0.34.73+52.g953f08e23), and re-proved fresh RUNNING rows from Athena. Evidence file:explicit:57ab136da98adf4847356be3. Note on .3 #5 records the deploy.

Phases .1-.3 stay closed and their notes still match the tree. 48c3e0ddc5 still computes acceptance_window before the mutation request and passes it as timeout_seconds. kill_named_agent in _mobile_agent_deps.py takes retain_for_retry and has no TypeError fallback. Live proof notes and file:explicit:1b071b131efc527dce16b7a1 still cover settled stop, fresh-row stop, and retry-after-kill; the claims-cache hole those notes left is the child that just closed.

Post-child drift does not duplicate or conflict: sase 1ec4569d87 and ee40b14447 are docs and an agent-tree split; sase-core 953f08e is a test lock drop, fe1e065 is the v0.35.0 release (changelog names the claims recheck), and f4f2e96 is agent-scan finalizer_status. Hosts remain the matched pair that contains the receipt contract and the claims fix. They are not on those later unrelated commits.

Follow-ups were already routed by the prior land note (.1 clean-base reds declined as owned by sase-19i.7.3.3.3.3, sase-1ab, and sase-1ay; .2 index version-ahead is sase-1az; .2 artifact_links is +1 sase-ua; .3 uncertain refusals is +1 sase-zz; .3 launch-accept index row is sase-1b0; .3 claims-cache landing was this child). The child's own clippy proposal was declined on its close note: same gate as sase-1an, and sase-core CI 36310766989 passed clippy -D warnings on fe1e065. No --epic-symbol entries. Plan links validate was quiet.
