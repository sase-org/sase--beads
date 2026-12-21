# Bead: sase-21s.2 — Mirror key and eviction policy in sase-core

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.2` · **Size:** medium
**Created:** 2026-12-20 16:16:49 EST · **Closed:** 2026-12-20 17:25:56 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

core: re-key mirrors without user/machine, replace pin retirement with a pure eviction decision and binding, and delete the unused lender policy.

## Notes

[2026-12-20T21:38:49Z · sase-21s.2] Core implementation and local verification complete. No tag contains 8263c2a2, so policy v1 stays at 1. git_object_store_key drops effective_user and host, returns v1/<provider>/<encoded remote host>/<owner>/<repo> or v1/local/<encoded canonical path>, without a .git suffix. decide_git_mirror_eviction takes now, cap_bytes, idle_ttl_seconds, optional available_bytes and target_available_bytes, and entries with key, physical_bytes, exclusive_bytes, optional last_used, busy, contained. Times are integer Unix seconds. Returns schema_version and decisions [{key, evict, reason}] in LRU/key order. Missing stamps sort first but have no proven TTL age. Fully shared mirrors are skipped under pressure alone. Removed lender and retirement APIs. admission.rs and plan.rs unchanged. Local sase-core sase tool run check 670c5ce02f780b68ed165abda4adce74 passed (including the 7 eviction tests, 9 identity tests and PyO3 round trips), git diff --check passed, epic-symbols empty. Awaiting the host push and exact-SHA CI before closure for the mirror phase pin.

[2026-12-20T22:25:36Z · sase-21s.2--1] Mirror phase pin for sase-21s.4 is sase-org/sase-core b002857b86cafb81f75d74fb768ce1f10915d0c0. Exact-SHA push CI on master completed with conclusion success at https://github.com/sase-org/sase-core/actions/runs/50683587853 (monitor qf4k2rxhk0ka, exit 0). The run headSha matches this commit on origin/master, which names sase-21s.2 and contains the tested eviction.rs blob f4d773e57e65ea93e1c153cfe92ad98c7e7409db, mirror key changes and PyO3 bindings. The committed diff passed git diff --check. The sase revision pin remains for the mirror phase.

[2026-12-20T22:25:56Z · sase-21s.2--1] Verified the mirror key, LRU eviction policy, PyO3 binding and removal of the lender and retirement APIs in sase-core b002857b86cafb81f75d74fb768ce1f10915d0c0. The full local check and git diff --check passed. GitHub Actions run 50683587853 succeeded on that exact SHA. No --epic-symbol entries remain. The pin is recorded for sase-21s.4.

## Dependencies

- **Blocks:** [sase-21s.4](sase-21s.4.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.2.md) | [sase-21s.2](sase-21s.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b002857`](https://github.com/sase-org/sase-core/commit/b002857b86cafb81f75d74fb768ce1f10915d0c0) | feat(git-object-sharing): key disposable mirrors and decide LRU eviction | [sase-21s.2](sase-21s.2.md) | 2026-12-20 16:40:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Find close time of dependency for stalled sase-21s swarm | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md

<!-- sase:referenced-by:end -->
