# Bead: sase-1mg — Cached local agent listings omit a second launch after the index is populated

[Bead Pages](../README.md) / sase-1mg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.7.5.4.3.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.5.4.3.3.land.md) · **Size:** large
**Created:** 2026-10-17 17:03:23 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1b3][1] | Both concern stale agent listings; this report is the local CLI post-index launch path, not the frozen fleet snapshot |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1b3/README.md

<!-- sase:links:end -->

## Description

Proposing bead: sase-1lh.7.5.4.3.3.2 note #1. The default cached listing was introduced by 8efecdd7390 (closed sase-xe.1). Existing sase-1b3 is a different whole fleet snapshot freeze; sase-zu.8 repairs revalidating TUI history and is closed. Do not treat the synthetic omission as proof all production launches fail: trace the second-launch lifecycle that the phase observed and add a production-path regression. Root cause of the missed mutation remains unknown; size large.

---

\## Bug

- **Location:** `src/sase/agent/running_listing.py:list_all_agents; src/sase/agent/listing_snapshot.py:listing_snapshot`

At sase 2dd7fe7f8e, build_synthetic_agent_archive(artifact_count=24), then write_completed_artifact(projects_root,-1) without rebuilding. With SASE_HOME pointed at that fixture, listing_snapshot(include_full_history=True) omits the new artifact; scan_agent_artifacts sees it and listing_snapshot(include_full_history=True,index_freshness="revalidate") sees it. Output: cached_has_new=false, source_has_new=true, revalidated_has_new=true. Phase .2 independently observed the actual second tutorial sase run missing from agent list -a -j and added an on-disk agent_meta fallback.

Newly launched or rapidly completed agents can be invisible to CLI consumers. Investigate launch/index invalidation and freshness selection without adding archive-wide scans to every poll. Current TUI parity fixes are not proof this CLI path is current.

## Lineage

```mermaid
flowchart TD
    n0["sase-1mg: Cached local agent listings omit a second launch after the index is populated [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.mus][1] | top-10 prioritization research | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md

<!-- sase:referenced-by:end -->
