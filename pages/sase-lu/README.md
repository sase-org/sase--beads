# Bead: sase-lu — Measure cold-cache SASE CONTEXT enrichment cost; epic sase-l6's figures are all warm-page-cache

[Bead Pages](../README.md) / sase-lu

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-l6.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-l6.6/README.md) · **Size:** medium
**Created:** 2026-08-14 07:56:04 EDT · **Closed:** 2026-08-14 10:46:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-kj][1] | the analogous cold-cache-unmeasured gap for epic sase-k3's ACE startup figures. Same underlying pattern (warm-page-cache-only benchmarking) across two different epics/subsystems; a worker on either might want a shared cold-cache measurem... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kj/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-l6.6 (land phase of epic sase-l6, SASE CONTEXT incremental enrichment); named as follow-up 4 in plans:202608/sase_context_incremental.md.

Every per-resolver timing figure captured for epic sase-l6 (phase sase-l6.1's baseline, the land phase's re-measurement, and tests/perf/bench_detail_header_summary.py's --include-home output) is warm-OS-page-cache: the three stores (artifact-file index, memory-read log, skill-use log) had already been read at least once by some process before each measurement. Dropping OS page caches needs root, which none of these measurements had. The store-backed lanes (artifacts, memory, skills) are exactly the cold-sensitive ones -- the epic's own per-lane freshness policy assumes their snapshot-cache revalidation stays cheap, an assumption that has not been tested cold.

Scope: capture a genuinely cold-cache run (e.g. via a container/VM with a fresh page cache, or evicting the three store files from the page cache immediately before a run using a tool like vmtouch -e or posix_fadvise with POSIX_FADV_DONTNEED) of 'tests/perf/bench_detail_header_summary.py --include-home', and compare against the existing warm baseline in docs/perf_runbook.md and the sase-l6.1/sase-l6.6 close notes. Report whether the per-lane freshness cadences chosen in phase sase-l6.3 (10s default, 5s for slow-tools) remain reasonable under a cold first touch.

## Notes

[2026-08-14T11:56:47Z · sase-l6.6] RELATED: sase-kj — the analogous cold-cache-unmeasured gap for epic sase-k3's ACE startup figures. Same underlying pattern (warm-page-cache-only benchmarking) across two different epics/subsystems; a worker on either might want a shared cold-cache measurement harness/recipe.

[2026-08-14T14:46:14Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). All six are sase-l6 land-phase follow-ups on a path the epic already fixed with process-wide revalidating snapshot caches: store pruning/rotation, moving the artifact-file index into Rust indexed storage, scoping show_empty()'s cache clear, cold-cache re-measurement, auditing non-TUI read_artifact_file_index callers, and one bench budget (bench_tui_jk selected-tribe fold level 1, ~48 ms vs a 40 ms p95 budget on a 64-core host at loadavg ~30). No independent reporters, no user-visible defect. The one resolver kept open from this cluster is sase-lw, which measured 400-800 ms per TUI selection with no cache at all. Store growth stays visible: ~/.sase/artifacts/index.jsonl is 7.8 MB today -- re-file with a +1 and a fresh figure if it starts costing real latency.

[2026-08-25T22:00:22Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-kj

## Lineage

```mermaid
flowchart TD
    n0["sase-lu: Measure cold-cache SASE CONTEXT enrichment cost; epic sase-l6's figures are all warm-page-cache [closed]"]
```
