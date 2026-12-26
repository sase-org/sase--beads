# Bead: sase-256 — project\_stats caches are discarded whenever FETCH\_HEAD is touched, even if the tip did not move

[Bead Pages](../README.md) / sase-256

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-255.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.sase-255.final/README.md) · **Size:** small
**Created:** 2026-12-26 17:23:08 EST

## Description

`sase stats project` and the TUI Projects tab drop a repo's cached history and record summary whenever that repo's `FETCH_HEAD` timestamp changes, even when the branch tip did not move.

Root cause: `fetched_at` (the `FETCH_HEAD` mtime) is compared in `HistoryCacheEntry::matches_repo` and `RecordCacheEntry::matches`, and it is part of the record `cache_key`. A changed value is a full miss, so even the incremental old..new walk is skipped. The cached rows depend only on identity, common dir, tip, and shallow state.

Fix direction: drop `fetched_at` from both match functions and the record key; keep it on the wire as display metadata. Bump the cache schema versions.

Not proven: that this alone explains the 24-30 s runs seen on 2026-12-26. It is the leading suspect.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/project_stats/cache.rs (matches_repo) and records_cache.rs (matches, cache_key)`

Read `crates/sase_core/src/project_stats/cache.rs:68` and `records_cache.rs:53,69`. On athena (2026-12-26, load ~25), `query_project_stats` for the default 7d request took 40.4 s with an empty `cache_dir` and 7.8 s warm. Background sidecar syncs had touched `FETCH_HEAD` within the last 5 minutes in 31 of 48 record repos and 12 of 12 plan stores. Separately, researcher cdx alternated only an unrelated `FETCH_HEAD` mtime on a fixture: median query time rose from 55.5 ms to 362 ms, with one history walk each time instead of zero.


Slow, unpredictable sase stats project and Projects tab loads

## Lineage

```mermaid
flowchart TD
    n0["sase-256: project_stats caches are discarded whenever FETCH_HEAD is touched, even if the tip did not move [open]"]
```
