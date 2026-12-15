# Bead: sase-1ha — Check-run failure triage attaches no possible owners on athena, even for exact node\_id matches

[Bead Pages](../README.md) / sase-1ha

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.3y.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.final/README.md) · **Size:** large
**Created:** 2026-10-07 13:20:07 EDT · **Closed:** 2026-11-19 15:37:24 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18j.10][1] | Closed plan that was meant to fix owner matching and prove it on athena; this bead shows it is not attaching owners |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18j/sase-18j.10.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/tool/executor_triage.py owner_candidates -> tool_run_triage_settle (sase-core possible-owner matching)`

Observed on athena while auditing task beads (lead research, 2026-10-07):

1. `sase tool runs -t check -n 1000 -j`, then `sase tool show -j <run>` for every check run created 2026-10-05T16:25Z..2026-10-07T16:25Z (117 runs: 111 failed, 6 signaled).
2. Across all 897 triage items in those runs, `label.possible_owners` is empty for every item, including failures whose open task bead's `node_id` names exactly the same file as the item's `locator_paths`:
   - `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget` (15 runs; owner sase-13p; classified `new` in 7, `known` in 8)
   - `tests/tool/test_demand_runs.py::test_foreground_run_records_context_usage_and_grant` (4 runs; owner sase-1f0)
   - `tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_block_spread_bracket_top_aligns` (2 runs; owner sase-1br)
   - symvision `_runs` findings (65 runs; owner sase-1h6, whose node_id is a stage label, so it may need a different locator)
3. Run diagnostics: 29/117 `triage owner candidates timed out`, 5/117 `bead store unavailable for owner candidates`; the other 83 runs gathered candidates and still matched none.
4. Calling `gather_owner_candidates(Path('.'))` directly in a workspace returns 327 candidates in ~0.75 s, including sase-13p/sase-1f0/sase-1br with the right `location`, so the input side works and the loss is in settle/matching (the core matcher behind `tool_run_triage_settle`) or in the timeout path.
5. `sase tool failures -d 14 -j -n 1000`: only 3 of ~1000 signature groups have non-empty `newest_owners` (the last was a sase-1fy location match on 2026-10-04).


Plan sase-18j.10 (closed 2026-09-26) was meant to make owner matching work and prove it on athena, but in practice the triage footer almost never names the owning task bead. Consequences: a reopened deterministic failure (sase-13p) is labeled NEW with no owner, so agents are invited to treat it as their own regression; agents spend audited duplicate-triage reads (sase-14o, sase-1fy and sase-10d each drew 9-13 read-by checks) and +1s to rediscover owners the ledger already has; and KNOWN failures without owners are left without the pointer that would route them to the existing fix.

## Notes

[2026-11-19T20:37:24Z · sase-1tc.land] Fixed by epic sase-1tc phase sase-1tc.5 (child epic sase-1tc.5.1): primary d9cb9cf4a3 + 179495b93a and sase-core a06bdae7 + cb76eb28 (= current pin). Root cause: triage_stage wrote ownerless labels and settle only classified unlabeled rows, so staged failures never gained owners. Now settle enriches only empty possible_owners in an IMMEDIATE transaction without rewriting class/decision/exit code, and candidate loading is a Rust indexed projection (warm 0.146s vs 0.25-0.27s). Evidence (sase-1tc.5.1 land note): isolated CLI acceptance runs 3ce7c0e8.../6615bbcd... show the location owner in possible_owners and newest_owners with exit unchanged; real check 203b10da45bc5567b16d396fbb323c64 has persisted owners. Lander sase-1tc.land: sase tool failures -d 1 at afb070580a shows 3 of 100 groups with newest_owners (sase-1hr, sase-1ps, sase-1ry), versus 0 of 500 before.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ha: Check-run failure triage attaches no possible owners on athena, even for exact node_id matches [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Check dependencies, active epic coverage, and alternatives to the leading task candidates | 1 |
| read-by | [agent:research.4a.cdx][2] | Compare data-integrity and systemic throughput alternatives against the priority shortlist | 1 |
| read-by | [agent:research.4a.final][3] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.grk][4] | Need full candidate descriptions to rank unowned post-1ra work | 3 |
| read-by | [agent:sase-1tc.5.1.land][5] | Verify parent task acceptance and original scope before declaring it resolved | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md

<!-- sase:referenced-by:end -->
