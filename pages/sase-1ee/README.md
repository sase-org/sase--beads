# Bead: sase-1ee — sase-core memory\_history spawns ~9 git processes per warm query (upstream count, repo identity, index/tree probes), missing the 30ms fresh-check budget

[Bead Pages](../README.md) / sase-1ee

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.land` · **Size:** medium
**Created:** 2026-10-01 15:28:57 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/pager_version_clarity.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1eb][2] | Both target memory-history index speed: sase-1ee removes per-query git probes in sase-core; sase-1eb suggests git maintenance for cold builds |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/pager_version_clarity.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1eb/README.md

<!-- sase:links:end -->

## Description

Proposed fix: memoize repo identity (toplevel, git-common-dir, object format) per scope key; compute upstream_ahead only during an explicit sync or refresh, never on every query; batch the per-path ls-files and ls-tree probes; and read HEAD without spawning git when that is cheap. Then re-measure the plan's section 5.5 index budgets (cold <= 1.5s, incremental over 100 commits <= 100ms, warm fresh <= 30ms) and update the Performance section of docs/memory_history.md with the measured numbers. A sase repo pin ratchet (sase-core-revision.txt) is needed only if Python starts depending on new behavior.

---

\## Bug

- **Location:** `crates/sase_core/src/memory_history/cache.rs (sync_scope freshness probe) and query.rs/upstream.rs in sase-core`

Measured on the sase repo on 2026-10-01 at f28d171585, with a warm snapshot and the sase-core binding from pin 6a341a9:

    from sase.memory.history.service import HistoryService
    s = HistoryService(); sc = s.project_scope(Path('.').resolve())
    s.timeline(sc, 'sase/memory/gotchas.md')   # warm it
    # then time repeated calls with GIT_TRACE=<file>

- Each warm query is slow: sync p50 45.7ms / p95 54.6ms, timeline p50 75-89ms, version (with body) p50 57.7ms. The budget in plan:202609/memory_history.md section 5.5 is a 30ms warm fresh check.
- GIT_TRACE shows 9 git processes for one warm timeline() call: rev-parse --git-common-dir, rev-parse HEAD, symbolic-ref refs/remotes/origin/HEAD, rev-list --first-parent --count HEAD..origin/master -- <instruction paths>, rev-parse --show-toplevel, ls-files -s -z -- <path>, rev-parse --show-object-format, ls-tree -z HEAD -- <path>, and one more.
- The snapshot itself is already memoized in-process (cache.rs snapshot_memo), so the per-call cost is the probes.
- Launch phase sase-1dr.12 (note #8) also measured a cold index build of 2.3s against a 1.5s budget; sase-1dr.5 (notes #1 and #3) measured 6.5s cold before the runner fix.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ee: sase-core memory_history spawns ~9 git processes per warm query (upstream count, repo identity, index/tree probes), missing the 30ms fresh-check budget [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3c.cld][1] | Research for TUI memory history design: follow-up context | 1 |
| read-by | [agent:research.3c.final][2] | Check status/scope of memory-history follow-ups to sequence the TUI design | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.final/README.md

<!-- sase:referenced-by:end -->
