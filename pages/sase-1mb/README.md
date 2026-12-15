# Bead: sase-1mb — Legacy Git batch readers can deadlock before stdout draining

[Bead Pages](../README.md) / sase-1mb

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1m3.4.1.land` · **Size:** medium
**Created:** 2026-10-17 01:49:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1m3.4.1.2][1] | Phase note 1 explicitly proposed the legacy batch migration; landing independently reproduced the pre-existing deadlock |
| related | [bead:sase-1n1][2] | Same file_history git runner; a batching or child-wait redesign may collide with the non-deadlocking batch migration |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1m3/sase-1m3.4.1.2.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1n1/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1m3.4.1.2 note 1. At sase-core be2bfbee, file_history/blobs.rs read_blobs writes all requested OIDs synchronously before reading cat-file stdout; memory_history/causes.rs batched_diff_tree writes all commit IDs before wait_with_output. Neither file changed during the epic. Migrate both to the new concurrent run_git_unchecked_with_stdin helper, preserving protocol parsing, missing and oversize blob behavior, framing, timeouts, output caps, explicit truncation handling, and child cleanup. Existing tests plus over-pipe input/output and timeout regressions should pass. Medium: precise shared root cause, two known call sites, existing bounded helper; no architecture or new API is needed. Semantic task searches across all statuses and the last-week task sweep found no duplicate; in-progress epic sweep found no causal owner, and sase-1m3 explicitly deferred these pre-existing callers.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/file_history/blobs.rs::read_blobs and crates/sase_core/src/memory_history/causes.rs::batched_diff_tree`

Independent landing reproduction on 2026-10-17: hermetic temporary Git repo; write a 131072-byte blob and a root commit with a 200-character path. Send 20000 repeated blob IDs to cat-file --batch or commit IDs to diff-tree --stdin --root -r --name-only -z, writing and flushing each ID before starting any stdout read, as both functions do. A writer checks a 100ms deadline only before each write. After 750ms both remained blocked with Git alive (1683 and 1881 writes respectively); killing and reaping Git unblocked each writer. This reproduces the protocol and IO ordering directly, not a Rust test invocation.

Large file-history and memory-history batches can hang past their advertised timeouts; these custom spawn paths also miss the shared runner environment hardening.

## References

- file:explicit:e8cdcc93ea565e0cc650ad8d
- file:explicit:8ed243df05c3e11469a2e8d8

## Lineage

```mermaid
flowchart TD
    n0["sase-1mb: Legacy Git batch readers can deadlock before stdout draining [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Independently assess high-impact task candidates and current evidence | 2 |
| read-by | [agent:research.3a.grk][2] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:research.4a.cdx][3] | Compare data-integrity and systemic throughput alternatives against the priority shortlist | 4 |
| read-by | [agent:research.4a.final][4] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.gem][5] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.6j.cdx][6] | Compare other high-impact failures and distinguish bugs from design proposals | 2 |
| read-by | [agent:research.6p.plan--code][7] | Check overlap with the run_git wrapper family | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md

<!-- sase:referenced-by:end -->
