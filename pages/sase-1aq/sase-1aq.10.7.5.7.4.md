# Bead: sase-1aq.10.7.5.7.4 — Land the fleet claims-cache fix and reconverge Apollo and Athena builds

[Bead Pages](../README.md) / [sase-1aq.10.7.5.7](sase-1aq.10.7.5.7.md) / sase-1aq.10.7.5.7.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.7.land` · **Assignee:** `sase-1aq.10.7.5.7.4.land`
**Created:** 2026-09-27 05:04:18 EDT · **Closed:** 2026-09-27 06:26:40 EDT
**Plan:** [202609/1aq\_land\_claims\_cache\_fix\_and\_reconverge.md](https://github.com/sase-org/sase--plans/blob/main/202609/1aq_land_claims_cache_fix_and_reconverge.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/1aq_land_claims_cache_fix_and_reconverge.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/1aq_land_claims_cache_fix_and_reconverge.md

<!-- sase:links:end -->

## Description

The sase-core claims-cache fix that the receipt live proof deployed only to Apollo is committed on sase-core master, both hosts run the same sase and sase-core build containing it, and fresh remote rows stay visible from Athena while they run.

## Notes

[2026-09-27T10:26:40Z · sase-1aq.10.7.5.7.4.land] Land audit: both phases are done and the epic goal holds.

Verified sase-1aq.10.7.5.7.4.1. sase-core da93d014c1d16cacdaa7e5acac53cbb38c259dcf is on origin/master (HEAD f4f2e96 contains it) and touches only crates/sase_core/src/host_liveness.rs. FilesystemRecordIdentityProbe re-reads on a cached Mismatch via refresh_claims/read_claims and keeps Mismatch when the refresh fails. Regression filesystem_probe_rechecks_stale_claims_before_mismatch covers a stale cache staying IdentityMismatch and a post-cache claim becoming Alive. v0.35.0 changelog lists the fix. Phase notes match that commit.

Verified sase-1aq.10.7.5.7.4.2. Both hosts were reconverged onto sase 0.17.1+1586.gee40b1444 and sase-core-rs 0.34.73+52.g953f08e23 (953f08e, which contains da93d01), with update -n clean, gateways restarted after the rebuild, and a live Athena proof that a fresh Apollo RUNNING row stayed served across snapshot rebuilds and an exact stop settled applied (mutate-26c9e58f). Evidence file:explicit:57ab136da98adf4847356be3; pre-reconverge diff file:explicit:7f4e8a801128a92ee9a0acac. The required note is on sase-1aq.10.7.5.7.3 #5.

Integration. Commits after da93d01 do not use, duplicate, or conflict with the recheck: 953f08e only drops a test mutex guard before await, fe1e065 is the v0.35.0 release (changelog already names the fix), and f4f2e96 (sase-1b2.1) is agent-scan finalizer_status plus an index schema 33->34 migration. sase commits since the epic (1ec4569d87 docs, ee40b14447 agent-tree split) do not touch fleet claims. No code change. Hosts remain the matched pair that contains the fix; they are not at the later unrelated master commits, and that is outside this goal.

Follow-up from .4.1 note #2 (clippy -D warnings red on nonminimal_bool / manual_range_contains, including receipt.rs). Declined as new work. Same gate as ready task sase-1an. Not caused by this epic: da93d01 does not touch the named files, and git log b57cd21..HEAD is empty for them. Not +1'd: sase-core CI run 36310766989 on fe1e065 passed cargo clippy --workspace --all-targets -- -D warnings on ubuntu-latest and macos-latest while those files are unchanged, so this landing did not reproduce a red gate.

No epic notes of its own. No --epic-symbol entries.
