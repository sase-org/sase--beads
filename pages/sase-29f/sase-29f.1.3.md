# Bead: sase-29f.1.3 — Connect both bindings and protect dismissal updates from stale syncs

[Bead Pages](../README.md) / [sase-29f.1](sase-29f.1.md) / sase-29f.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.3` · **Size:** medium
**Created:** 2026-12-30 20:23:33 EST · **Closed:** 2026-12-31 05:17:06 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

## Description

bridge: own the sase-core revision pin, thin Python adapters, projection freshness and repair in the index lifecycle, and integration tests. Publish the tested interfaces for cleanup and registry.

## Notes

[2026-12-31T10:16:36Z · sase-29f.1.3] PROPOSED FOLLOW-UP: symvision is red on clean origin/master d2d9e9580d — validate_queue_capacity in src/sase/macro/queue_directive.py has no non-test consumer since the sase-29i queue change. Not touched by this phase.

[2026-12-31T10:16:43Z · sase-29f.1.3] PROPOSED FOLLOW-UP: `sase agent index gc` still replaces the dismissed table without the generation guard — cli_index.py loads identities, verifies bundles for up to a minute, then calls replace + reconcile. A kill or wipe in that window can be undone, and gc always drops the verified baseline, so the next small update pays one full sync. Move gc onto sync_dismissed_agent_artifact_index_report(force=True).

[2026-12-31T10:16:50Z · sase-29f.1.3] INTERFACES for cleanup and registry. (1) sase.core.agent_artifact_index_lifecycle.update_dismissed_agent_artifact_index(*, added=(), removed=(), index_path=None) -> DismissedProjectionSyncReport; check .synced. Persist first: added must already be in dismissed_agents.json; removed must be confirmed gone from JSON, bundle files and bundle index. No bundle verification or maintenance on a verified baseline; without one it runs one full sync, then stays fast. Missing/busy index returns synced=False; only corruption heals. Expect one slow full sync per machine after upgrade (normally the background startup sync), because old proofs carry no baseline. (2) sase.core.agent_name_sources: AgentNameSourcesRequest.current(fields), scan_agent_name_sources(request), agent_name_sources_signature(request); reuse one request for scan and recheck, publish only when both signatures are present and equal, read status=unparsed files with the Python reader. (3) Full and added= syncs now read dismissed_agents.json when work begins and ignore the passed snapshot, so queued requests cannot be stale; added= syncs keep hidden bundle rows and the baseline. Drop the sase-29f.1.4 / sase-29f.1.5 --epic-symbol rows in the Justfile as callers land.

[2026-12-31T10:17:06Z · sase-29f.1.3] Added update_dismissed_agent_artifact_index, the guarded and freshly read full sync, and the sase.core.agent_name_sources adapter. Pin: upstream d2d9e9580d had already moved sase-core-revision.txt to c9c4acac, which contains both phase commits (29f37b46, b486a813), so this phase carries no pin edit. Verified: sase tool run check 6d73b20e1dff287f0f84131cdbdcca41 passed every lint stage and 75062 tests; its 9 failures were all queue/directive/completion tests from sase-core c9c4acac being ahead of the sase base. After a fast-forward to d2d9e9580d those five files pass (151) and so do this phase own tests (94), including paused startup sync vs cleanup and wipe, missing and JSON-only baselines, corruption, lock errors, and two fast updates followed by a full sync with identical visibility. mypy, ruff and the binding check pass on the merged tree; symvision reports only upstream validate_queue_capacity. The full check was not rerun after the fast-forward.

## Dependencies

- **Depends on:** [sase-29f.1.1](sase-29f.1.1.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [sase-29f.1.2](sase-29f.1.2.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29f.1.4](sase-29f.1.4.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29f.1.5](sase-29f.1.5.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.3/README.md) | [sase-29f.1.3](sase-29f.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f6d7380`](https://github.com/sase-org/sase/commit/f6d73807d8634c0765c46fd0e2bd790d8cd92a4c) | feat(agent-index): add small dismissal updates and guard full syncs | [sase-29f.1.3](sase-29f.1.3.md) | 2026-12-31 05:18:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29f.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-29f.1.4][2] | Need what the prior phase landed | 1 |
| read-by | [agent:sase-29f.1.5][3] | Need sibling phase status and notes | 1 |
| read-by | [agent:sase-29f.1.6][4] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.6/README.md

<!-- sase:referenced-by:end -->
