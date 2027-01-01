# Bead: sase-29f.1.1 — Cache parsed name sources in sase-core

[Bead Pages](../README.md) / [sase-29f.1](sase-29f.1.md) / sase-29f.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.1` · **Size:** medium
**Created:** 2026-12-30 20:23:33 EST · **Closed:** 2026-12-31 01:20:32 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

## Description

sources: add the cached scan of artifacts and dismissed bundles, its source change checks, binding and tests in sase-core.

## Notes

[2026-12-31T05:59:08Z · sase-29f.1.1] PROPOSED FOLLOW-UP: sase-1vv timing flake recurred — sase-core check bb16ae647b46648d7d180be39256afd3 failed only agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode (40 decodes cold in 30.58 ms, zero warm in 44.26 ms). Unchanged isolated rerun passed (18.78 ms cold, 4.38 ms warm). No index or timing assertion changes.

[2026-12-31T06:20:32Z · sase-29f.1.1] Implemented scan_agent_name_sources(request) and the stat-only agent_name_sources_signature(request) in sase-core. Pass sase_home, project_aliases from load_project_alias_map, and fields. Require present equal signatures and handle unparsed sources separately. Verified both layouts, aliases, pathlib ordering, empty vs absent projections, version races, incomplete walks and reads, cache damage/contention, pruning, and two processes using different field lists. Cold fixture parsed 101 files, warm reused all 101 with zero parses. All 12 core tests and the registered PyO3 round trip passed in the complete RUST_TEST_THREADS=4 sase tool run check d6086dec7469b649b0020157138325d2. No epic symbols. Caller wiring and pin remain with bridge per plan.

## Dependencies

- **Blocks:** [sase-29f.1.3](sase-29f.1.3.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.1/README.md) | [sase-29f.1.1](sase-29f.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b486a81`](https://github.com/sase-org/sase-core/commit/b486a813643206eb3ee6bb19fcc46a42ff815e2e) | feat(agent-names): cache parsed artifact and dismissed bundle fields | [sase-29f.1.1](sase-29f.1.1.md) | 2026-12-31 01:21:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29f.1.1][1] | Verify current phase requirements and saved flake evidence before closing after the gate rerun | 2 |
| read-by | [agent:sase-29f.1.3][2] | Need decisions and published core interfaces for the bridge phase | 1 |
| read-by | [agent:sase-29f.1.5][3] | Need sibling phase status and notes | 1 |
| read-by | [agent:sase-29f.1.6][4] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.6/README.md

<!-- sase:referenced-by:end -->
