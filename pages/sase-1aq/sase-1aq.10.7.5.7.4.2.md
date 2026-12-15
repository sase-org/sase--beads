# Bead: sase-1aq.10.7.5.7.4.2 — Reconverge both hosts on the fixed build and recheck fresh-row visibility

[Bead Pages](../README.md) / [sase-1aq.10.7.5.7.4](sase-1aq.10.7.5.7.4.md) / sase-1aq.10.7.5.7.4.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.7.land` · **Assignee:** `sase-1aq.10.7.5.7.4.2` · **Size:** medium
**Created:** 2026-09-27 05:04:21 EDT · **Closed:** 2026-09-27 06:12:38 EDT
**Plan:** [202609/1aq\_land\_claims\_cache\_fix\_and\_reconverge.md](https://github.com/sase-org/sase--plans/blob/main/202609/1aq_land_claims_cache_fix_and_reconverge.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:57ab136da98adf4847356be3 | attached via sase artifact create --bead |
| related | file:explicit:7f4e8a801128a92ee9a0acac | attached via sase artifact create --bead |

<!-- sase:links:end -->

## Description

reconverge_deploy: reconcile the dirty Apollo primary sase-core checkout against the landed fix, run the supported sase update on Apollo and Athena, restart the gateway stack, confirm matched builds and health, and prove from Athena that a fresh running Apollo dispatch is served while it runs.

## Notes

[2026-09-27T10:11:43Z · sase-1aq.10.7.5.7.4.2] Reconverge complete: both hosts sase 0.17.1+1586.gee40b1444 + sase-core-rs 0.34.73+52.g953f08e23 (sase-core 953f08e incl. da93d01 fix); update -n clean both. Apollo .so built 09:36:47Z, gateway pid 668843 from 09:40:12Z. Athena .so built 09:39:16Z, gateway pid 1541439 from 09:39:45Z. Pre-reconverge diff backup file:explicit:7f4e8a801128a92ee9a0acac; stash pre-reconverge 20260927T092612Z kept. Health: apollo pinned, machine status ok (gateway 0.34.73, schema v6), dispatch.config OK, both indexes clean; 3 pre-existing doctor ERRORs recorded as-is. Live: probe1 RUNNING served x3 rebuilds; probe3 exact stop mutate-26c9e58f settled/applied in ~10s. Evidence file:explicit:57ab136da98adf4847356be3.

[2026-09-27T10:12:38Z · sase-1aq.10.7.5.7.4.2] Reconverge verified: matched builds sase 0.17.1+1586.gee40b1444 / core-rs 0.34.73+52.g953f08e23 both hosts, update -n clean, gateways restarted post-build, machine status ok schema v6, dispatch.config OK, indexes clean. Live: fresh RUNNING rows served mid-run across rebuilds; exact stop mutate-26c9e58f settled/applied in ~10s. Evidence file:explicit:57ab136da98adf4847356be3; pre-reconverge diff backup file:explicit:7f4e8a801128a92ee9a0acac. No epic-symbol leftovers.

## Dependencies

- **Depends on:** [sase-1aq.10.7.5.7.4.1](sase-1aq.10.7.5.7.4.1.md) ✓ · ⧖ 2026-09-27
