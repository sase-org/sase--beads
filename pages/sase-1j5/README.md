# Bead: sase-1j5 — Bead-scale gate ratio:ready can never pass: ready output grows with the corpus active set (41 to 171 rows, 1x to 4x), and the sase-1h8.14 pass verdict was load noise

[Bead Pages](../README.md) / sase-1j5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1io.7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1io.7.land.md) · **Size:** medium
**Created:** 2026-10-09 14:37:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1h8.14][1] | Added the bead-scale gate and recorded the load-noise ratio:ready pass verdict this task corrects |
| related | [bead:sase-1iu][2] | Sibling A1 known-miss owner on the same scaled corpus; active-set growth affects both |
| related | [bead:sase-1iw][3] | Sibling A1 known-miss owner on the same scaled corpus; active-set growth affects both |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1h8/sase-1h8.14.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1iu/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1iw/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `tests/perf/_bead_scale_gate.py (ratio:ready), tests/perf/_bead_corpus.py, sase-core crates/sase_core/src/bead/read_model/queries.rs (ready_ids_in, has_active_blocker_in)`

Found by the sase-1io.7 land agent (sase-1io.7.land) while working out why Full CI `perf-floors` stays red.

`just bead-perf-scale-gate` (added by sase-1h8.14 in 10385fe3c3, wired into Full CI `perf-floors`) blocks on one criterion, `ratio:ready` (ceiling 1.5 = 1 + tolerance 0.5). It has failed on every Full CI run since it landed:

- run 37947270619 (73f593a3a5, core pin 01b0ad73): ready p95 5.4ms @1x -> 15.5ms @4x, ratio 2.849
- run 37963193136 (4dec143bc2, core pin 844b6c1d): ready p95 4.5ms @1x -> 14.9ms @4x, ratio 3.329

Local reproduction (athena, sase-core-rs 0.37.2, load ~9): `bead_read_facade.ready` 30-run median 5.68ms @1x vs 13.92ms @4x. `.venv/bin/python tests/perf/bench_bead_scale.py --scale 1 --scale 4 --runs 3 --only ready --check-gate --gate-tolerance 0.5 ...` -> ratio:ready FAIL 1.793.

Root cause: the scaled synthetic corpus (tests/perf/_bead_corpus.py) multiplies the active set along with closed history (6,899 -> 27,807 beads, 561 -> 2,057 active). `bead_ready` returns 41 rows at 1x and 171 rows at 4x, so its per-row work (`ready_ids_in` / `has_active_blocker_in` / `load_ids_in` in sase-core `crates/sase_core/src/bead/read_model/queries.rs`, plus Python `issues_from_list` hydration) grows about 4.2x. strace of one warm call shows SQLite `pread64` going from 694 to 2,784, and no stat sweep. Closed history is not what moves it. No core change between pins 5c4033f6 and 01b0ad73 touched the read model, and the fail predates the sase-1io.7 cache-race fix (5c5bcdc4).

The `ratio:ready passes (1.03)` verdict in docs/perf_runbook.md came from load noise. Its own artifact sdd/plans/202610/perf_artifacts/bead_perf_gate.json (core 5c4033f6, load ~27) is non-monotonic: 34.9 / 59.5 / 62.5 / 38.5 ms median at 1x/2x/4x/8x, while the clean-window 1x probe was 4.1 ms.

Two possible fixes: (a) make the gate measure what A1 means (closed-history independence). For example, give the ratio corpora a fixed active set while closed history scales, or normalize ready by returned rows. Then take `ratio:ready` back off `--gate-allow`. (b) Bound or page ready serving the way sase-1iw proposes for list. Separately, `has_active_blocker_in` re-`prepare`s two statements per ready row and per dependency. `prepare_cached` or one JOIN would cut ready's per-row cost whichever fix is chosen.

Impact: until this is resolved, Full CI `perf-floors` is red on every run, which blocks `ci_watch` from merging release PRs (the sase 0.18.0 release, epic sase-1io.7). The sase-1io.7 remaining-work plan records `ratio:ready` as a known miss owned by this bead so the gate reports it without blocking.


Full CI perf-floors stays red, which blocks ci_watch release merges until the gate measures closed-history independence correctly.

## Notes

[2026-10-09T19:05:39Z · sase-1io.7.6.1] ready-gate (sase-1io.7.6.1) handled the CI side via the known_miss branch: ratio:ready added to --gate-allow in the bead-perf-scale-gate Justfile recipe, runbook verdict corrected to the measured miss (Full CI 2.849/3.329, local ~1.8-2.4x, 41->171 rows), just bead-perf-scale-gate exits 0 locally. Measurement fix stays owned by sase-1j5.

## Lineage

```mermaid
flowchart TD
    n0["sase-1j5: Bead-scale gate ratio:ready can never pass: ready output grows with the corpus active set (41 to 171 rows, 1x to 4x), and the sase-1h8.14 pass verdict was load noise [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1io.7.6.1][1] | need full analysis for ready-gate | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1io.7.6.1/README.md

<!-- sase:referenced-by:end -->
