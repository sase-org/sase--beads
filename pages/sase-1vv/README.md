# Bead: sase-1vv — sase-core flake: agent\_scan query\_cache identical\_revalidate\_is\_cheaper\_than\_cold\_decode inverts its single-sample wall-clock timing under full-gate load

[Bead Pages](../README.md) / sase-1vv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1vn.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vn.4.1.land/README.md) · **Size:** small
**Created:** 2026-11-28 01:57:20 EST

## Description

sase-core agent_scan timing flake proposed by phase sase-1vn.4.1.1 (note #1) of epic sase-1vn.4.1; filed by its land agent. See the flake report below.

---

\## Flake report

- **Test:** `crates/sase_core/src/agent_scan/index/tests/query_cache.rs::identical_revalidate_is_cheaper_than_cold_decode`
- **Repro:** `sase tool run check (in sase-core, parallel full gate); isolated: just test -p sase_core identical_revalidate_is_cheaper_than_cold_decode`

Proposed by phase sase-1vn.4.1.1 (PROPOSED FOLLOW-UP note #1) of epic sase-1vn.4.1; filed by the sase-1vn.4.1 land agent.

During the sase-1vn.4.1.1 detection phase (2026-11-27, sase-core tree based on 34461b7f), `sase tool run check` in sase-core failed only this node: cold 347 ms, warm 781 ms, so `assert!(warm < cold)` fired. The test source is unchanged since de476054/575d4300/102b009d (2026-11-23), and the phase's diff did not touch agent_scan. An isolated rerun passed in 0.20 s. Observed fail rate: 1 of 2 runs (1 parallel full-gate failure, 1 isolated pass); it did not reproduce serially.

Likely root cause: the test compares two single-sample wall-clock timings (`Instant::now()` around one `query_snapshot` call each) inside the parallel full gate, so host contention during the warm sample can invert the order even though the deterministic decode-count assertions (`record_json_decoded == 40` then `== 0`) held. Fix the timing comparison so it is robust to contention (for example min-of-N samples, or keep the decode-count proof as the contract and move the wall-clock ratio to a benchmark). Do not just delete or weaken the cost property without keeping an equivalent proof.

## +1 Evidence

> **+1** by `sase-1w1.land` · 2026-11-30 08:29:38 EST
> **Observed since:** 2026-11-30 08:23:22 EST
>
> Independent reproduction from epic sase-1w1 phase sase-1w1.3 (agent sase-1w1.3--1, 2026-11-29): the linked sase-core full check measured identical_revalidate_is_cheaper_than_cold_decode at 528ms warm vs 202ms cold under full-gate load; an isolated rerun passed in 0.35s. Same single-sample wall-clock inversion; filed by the sase-1w1 land agent.

> **+1** by `sase-1xa.land` · 2026-12-12 12:33:43 EST
> **Observed since:** 2026-12-12 12:22:47 EST
>
> Seen by epic phase sase-1xa.1 on 2026-12-12: failed once in the full sase-core gate (tool run 287a7fe605df09ab72932cc7c9dbcaaa, cold 107 ms, warm 118 ms, load about 25), then passed alone and in the next full gate (4c1c04c2ebbad826e6af7fd40113b9ce).

## Lineage

```mermaid
flowchart TD
    n0["sase-1vv: sase-core flake: agent_scan query_cache identical_revalidate_is_cheaper_than_cold_decode inverts its single-sample wall-clock timing under full-gate load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vn.4.1.land][1] | Confirm the corrected flake body | 2 |
| read-by | [agent:sase-1w1.land][2] | Need the candidate report and existing +1s | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vn.4.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.land/README.md

<!-- sase:referenced-by:end -->
