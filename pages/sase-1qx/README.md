# Bead: sase-1qx — Commit-stage finalizer latency still above 60s targets on installed publisher

[Bead Pages](../README.md) / sase-1qx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pt.9.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pt.9.land.md) · **Size:** large
**Created:** 2026-11-02 16:34:14 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1qy][1] | sibling measured residuals from the same sase-1pt.9 installed re-prove (73 runs) |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qy/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** commit-stage finalizer: `publication: bead_pages` substep (~38 s median) and the `just fix` before-commit hook (~21 s median), measured on athena host commit `207ded297a` (contains publisher-repair `6d615680b8`).

Repro: run `/tmp/measure_reprove.py` (read-only; evidence at `~/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202610/30/20261030091257/installed-reprove/`). It re-derives the 73-run no-conflict sample (ancestry check `git merge-base --is-ancestor 6d615680b8 <host_commit>` passes 73/73; 6 exclusions accounted: 2 booted-before-install, 4 conflict repairs, all multi-file, none pin-only), then computes provider_done->done.json from `lifecycle_phases` vs `done.json finished_at`, finalizer-phase from `finalizers/progress.jsonl` phase_started->phase_finished, and per-substep timings from `finalizers/commit/*.steps.jsonl`.

Results (n=73): provider_done->done median 101.3 s, p95 200.6 s (baseline n=54: median 346.5 s, p95 562.1 s — ~3.4x better); phase_started->phase_finished median 92.9 s, p95 177.6 s (baseline finalizer p95 802.9 s); publication total median 38.9 s, p95 95.9 s (baseline publication median 255.4 s), dominated by bead_pages median 38.2 s, p95 95.2 s vs agent_hood_enqueue median 0.6 s; just-fix hook median 21.0 s, p95 30.0 s; create_commit median 2.6 s. Background branch taken by 73/73 runs (commit stdout: `Commit publication selected background enqueue`), 0 inline fallbacks. Publisher queue-age proxy (heartbeat oldest_active) p50 0 s, p95 547.4 s (< 600 s target, passes); heartbeat idle (0 age) 86% of 582 samples; drains 109 published / 30 no_requests / 18 lock_busy / 6 failed / 19 timeout.

Missed targets: model-done->done median 101.3 s vs <60 s (+41.3 s); finalizer-phase p95 ~178-201 s vs <60 s (+118-141 s). Queue-age p95 passes. Recorded as a measured residual per the prove-phase prescription; proposed by bead sase-1pt.9.

- **Impact:** agent commit stages still take ~100 s median instead of the ~60 s target; the residual sits in synchronous commit-stage work (bead_pages page rendering/indexing plus the just-fix hook), not in the backgrounded hood enqueue (0.6 s). Every extra minute of commit stage delays all downstream agent work on athena.

---

\## Bug

- **Location:** `commit finalizer publication:bead_pages substep + just fix hook (src/sase finalizer publication path)`

Run /tmp/measure_reprove.py against installed-reprove evidence dir; see task description for metric table

Commit stages take ~100s median vs 60s target; delays downstream agent work

## Lineage

```mermaid
flowchart TD
    n0["sase-1qx: Commit-stage finalizer latency still above 60s targets on installed publisher [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.39.final][1] | Check remaining commit-stage latency residual for research.39 consolidation | 1 |
| read-by | [agent:research.39.grk][2] | Cite epic and phase evidence for async publication and live errors | 2 |
| read-by | [agent:research.3a.grk][3] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:research.3a.mus][4] | top-10 prioritization research | 1 |
| read-by | [agent:research.4a.mus][5] | research next-7 ranking: candidate detail | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.39.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.39.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md

<!-- sase:referenced-by:end -->
