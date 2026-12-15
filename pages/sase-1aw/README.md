# Bead: sase-1aw — Federation cache-only reads report a stale cached snapshot as status ok with no error after a network failure

[Bead Pages](../README.md) / sase-1aw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.land` · **Size:** medium
**Created:** 2026-09-27 02:07:55 EDT · **Closed:** 2026-11-28 08:21:28 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-168][1] | The stale-as-ok cache replay was the root cause of the sase-168 stuck apollo attention rows |
| related | [bead:sase-xe.16.11.7.14][2] | Closed honest-freshness epic that carried this defect as DISCOVERED ISSUE note #4 |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-168/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xe/sase-xe.16.11.7.14.md

<!-- sase:links:end -->

## Description

Cache-only federation reads ignore the last network failure and label the stale cache ok; see the bug body for the reproduction and proposed fix.

---

\## Bug

- **Location:** `sase-core:crates/sase_gateway/src/federation_worker/imp/remote_hosts.rs:read_one_host/cached_or_error`

Proposed by phase bead sase-1aq.10.7.5.5 (note #2, 2026-09-27); originally sase-168 follow-up 2 and a DISCOVERED ISSUE on sase-xe.16.11.7.14 (note #4), which closed on 2026-09-27 without fixing it.

Reproduced by reading linked sase-core b57cd21: in crates/sase_gateway/src/federation_worker/imp/remote_hosts.rs, `read_one_host` handles `cache_only` with `cached_or_error(&host, &cache, &cache_key, None)` (about line 491). With a cache entry and `error: None`, `cached_or_error` (about line 584) returns `payload_result("ok", true, age, payload, None)`. So after a failed network read, cache-only reads return the last good payload as `status: ok, cached: true, error: null`, while the network path returns `stale` plus the error. On 2026-09-22 this replayed a 2026-09-16 Apollo attention payload (about 499k s old) as ok on Athena and re-asserted 8 settled gates as pending (the root cause of sase-168).

Fix: record the last network failure per host and cache key, or per host, and have cache-only reads return `stale` plus that error until a later network read succeeds. Add a federation-worker test in which a network failure is followed by a cache-only read.


A stale fleet or attention snapshot looks healthy in the TUI's cache-only refreshes. Settled remote gates can reappear as pending, and freshness chrome hides a broken owner link.

## Notes

[2026-11-28T13:21:28Z · sase-1vy.land] Fixed by epic sase-1vy phase .2, sase-core commit a1b9d8d1 (pushed to sase-core origin/master). RemoteHostRuntime now records last_read_error on every network read failure, including non-retryable ones. Back-off accounting is still gated on is_retryable_read_error. read_one_host passes that error to cached_or_error on cache_only reads, so they return status stale, cached true, with the error until a later network read succeeds and clears it. Regression in federation_worker tests/remote.rs::read_backoff_serves_cache_and_short_circuits_slow_host covers three cases: cache-only reads after a failure are stale with no extra HTTP request, they stay stale after back-off expires, and they turn ok with no error after recovery. sase-core check fed32e07 passed on exactly that two-file tree. Tracking is per host, which the bead's proposed fix allows.

## Lineage

```mermaid
flowchart TD
    n0["sase-1aw: Federation cache-only reads report a stale cached snapshot as status ok with no error after a network failure [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.final][1] | Check fleet reliability bead status for research.46 consolidation | 1 |
| read-by | [agent:sase-1vy.2][2] | Need the target bug reproduction, proposed fix, and all prior notes before implementing phase scope | 1 |
| read-by | [agent:sase-1vy.land][3] | Land agent verifying the epic fixed these picked task beads before closing them | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md

<!-- sase:referenced-by:end -->
