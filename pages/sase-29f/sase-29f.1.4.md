# Bead: sase-29f.1.4 — Stop kills and dismisses from checking the whole archive

[Bead Pages](../README.md) / [sase-29f.1](sase-29f.1.md) / sase-29f.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.4` · **Size:** medium
**Created:** 2026-12-30 20:23:34 EST · **Closed:** 2026-12-31 07:26:07 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

## Description

cleanup: make the four kill and dismiss transactions use the small dismissal update, defer stale-row maintenance to the background worker, and record stage timings for cleanups and `sase run` launches.

## Notes

[2026-12-31T12:23:16Z · sase-29f.1.4] PROPOSED FOLLOW-UP: saving a marked agent group still pays the slow index work inside its cleanup proc — _persist_marked_agent_group_save in _marking.py calls sync_dismissed_agent_artifact_index(added=...) with inline active-tier maintenance (2 to 12 s), and the fallback in ops/commands/_agent_cleanup.py for payloads with no known transaction still verifies the whole archive. This phase changed only the four kill and dismiss transactions. Both could call update_dismissed_agent_artifact_index(added=...).

[2026-12-31T12:23:27Z · sase-29f.1.4] FOR PROVE (sase-29f.1.6): timing records in tui_launch_timing.jsonl. operation=agent_cleanup has stages load, terminate, dismissed_index, artifact_index, notifications (nested in side_effects for dismissals), side_effects; fields transaction, target, outcome. operation=run_launch has stages force_reuse_plan, wipe, launch (typed_launch for %if/%proc), and the registry rebuild stages now nest under it because it is the active recorder. total_ms minus the top-level stages is the unmeasured part; it excludes process start and imports before the command body. A run_launch record with no stages is an approval request, a remote dispatch, or an early refusal. A launch that re-execs after a code swap leaves stage records but no summary.

[2026-12-31T12:23:50Z · sase-29f.1.4] VERIFIED: All four kill and dismiss transactions now apply only their own batch through update_dismissed_agent_artifact_index. Order, survivor handling, gate protection and error handling are unchanged. Cleanup completion queues a coalesced maintenance-only request (hourly limit, navigation and schema gates; a queued sync is never displaced). Added agent_cleanup and run_launch timings; store lock waits are recorded only at 100 ms or more, or when not acquired. Tests against real stores for all four transactions: no bundle verification, full sync or inline maintenance; bundle-only and backfilled rows survive; older dead turns stay hidden; a protected agent stays visible. Checks: ran the stages of just check as two halves instead of one check run. Every lint gate passed, except symvision on upstream validate_queue_capacity, which passes after fast-forwarding to 4ccfd8195f. The full suite before that (run 5298ee8c5cfc) had 74217 passed, 994 failed and 43 errors because the installed sase-core was one breaking commit ahead of sase. After the fast-forward, all 169 affected test files plus every test file this phase touches gave 2223 passed and 2 failed, both from one monkeypatch.undo() in a new test; that is fixed and those files pass. The full suite was not rerun after the fast-forward. Real-size speed is not measured here; that is sase-29f.1.6. sase bead close was refused only because origin/master still has the epic-symbol row this commit removes, so the host closes the bead after the commit.

[2026-12-31T12:26:07Z · sase-29f.1.4] Closed by explicit `sase stitch create -B close` after create_commit landed 9da5c0c0bb ("perf(agents): stop kills and dismisses from checking the whole archive"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-29f.1.4` if more work remains.

## Dependencies

- **Depends on:** [sase-29f.1.3](sase-29f.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29f.1.6](sase-29f.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.4/README.md) | [sase-29f.1.4](sase-29f.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9da5c0c`](https://github.com/sase-org/sase/commit/9da5c0c0bb0ca20bac8accc800469b85b57de615) | perf(agents): stop kills and dismisses from checking the whole archive | [sase-29f.1.4](sase-29f.1.4.md) | 2026-12-31 07:25:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29f.1.4][1] | Confirm the close | 2 |
| read-by | [agent:sase-29f.1.5][2] | Need sibling phase status and notes | 1 |
| read-by | [agent:sase-29f.1.6][3] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.6/README.md

<!-- sase:referenced-by:end -->
