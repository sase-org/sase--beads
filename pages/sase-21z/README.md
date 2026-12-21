# Bead: sase-21z — Agents tab auto-refresh converges without \`rr\`

[Bead Pages](../README.md) / sase-21z

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.land`
**Created:** 2026-12-21 08:52:07 EST · **Closed:** 2026-12-21 16:37:19 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agents_tab_auto_refresh.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-22b][2] | Follow-up from the sase-21z Agents auto-refresh epic, which built the change cursor, exact-delta queue, and self-heal sources this builds on |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-22b/README.md

<!-- sase:links:end -->

## Description

Every loader-visible change to a visible local Agents row appears on its own within the freshness target, so `rr` fixes nothing. Quiet ticks still do O(1) stats with zero loads, and exact deltas stay O(changed rows).

## Notes

[2026-12-21T18:44:23Z · sase-21s.5] DISCOVERED ISSUE: just _lint-symvision on master ab5dfd5793/a16fe2aeab reports unused public DismissedLookupIndex and dismissed_lookup_for_snapshot in src/sase/ace/tui/actions/agents/_loading_delta_scaled.py, introduced by df38707f9f (sase-21z.2, delta-scaled fast path for dismissed bundles). Each is used only in its defining file and/or tests, so just check stops at lint (symvision) before its test lane. Evidence: sase tool run 0b42e879bb00d6cc9a3bd7636480d725 (triage: KNOWN, no owner). Likely fix: privatize both. Related task sase-21y tracks two other ACE leftovers.

[2026-12-21T20:27:42Z · sase-221.land] DISCOVERED ISSUE: just _lint-symvision on master 0e140835f4 (sase-bob opened) fails first on a private import: src/sase/ace/tui/actions/event_refresh/_auto_refresh_self_heal.py:112 imports _row_needs_live_watch from ..agents._live_watch_coverage, added by a16fe2aeab (sase-21z.7). Symvision rejects private imports from non-test files, so make it public or move the caller. Once that file is excluded, the unused-public pass also lists AgentArtifactIndexChanges in src/sase/core/agent_artifact_index_cursor.py, added by e5749d15ae (sase-21z.9), alongside the already-recorded DismissedLookupIndex/dismissed_lookup_for_snapshot (sase-21z.2). Found by the sase-221 land agent; sase-221 did not touch these files.

[2026-12-21T21:37:19Z · sase-21z.land] LANDED (sase-21z.land). VERIFIED: all 10 phases closed. 8 sase commits (0a1e0236c3 rr-witness, df38707f9f delta-fastpath, da64d5dc43 scheduler-ownership, 8c849f8f5d watcher-integrity, bd0adf0b14 delta-latency, a9815610f3 watch-coverage, a16fe2aeab self-heal, e5749d15ae cursor-adapter) plus sase-core e6fec6af core-cursor, which sase-core-revision.txt 8281196d contains. Source review confirmed each phase's plan items: refresh.manual_fixed witness and auto_tick rows_changed/max_staleness_ms; scoped dismissed-lookup fast path; guarded completion that drains on every exit path with late ack; is_alive watcher gate, O_CLOEXEC, -wal stat, shard fix; 1 s countdown pump bounded to 16 rows while composing, plus prompt-close catch-up; _LIVE_FILE_REFRESH_STATUSES plus 10 min terminal grace and a rotating 32-dir poll; capacity-drift/pulse/notification self-heal; changes_since facade with no fallback, cursor advanced before load, overflow -> one Tier-1 load. Decisions honored: cursor_now=now, freshness_slo=p95_3s, prompt_deltas=bounded, terminal_grace=ten_min, claim_routing=defer. No NO COMMIT notes; live-verify (.10) is expect_commit:false. LANDING FIXES (epic-caused): made row_needs_live_watch public (self-heal imports it cross-file); privatized _DismissedLookupIndex/_dismissed_lookup_for_snapshot; AgentArtifactIndexChanges now types the new _apply_agent_artifact_index_changes helper; fixed two flaky mounted tests in test_agents_delta_latency.py (paint race after agent_count; index-only baseline raced the detail-header read-log lock files under projects/<cwd>). 40/40 serial and 3x207 parallel passes. INTEGRATION: the 14 non-epic commits since 7291e039ce don't touch the Agents refresh paths or add marker writers; nothing to integrate. VERIFY: sase tool run check 282a443abf23a55645deb7fcc79049a0: every gate before symvision green; symvision only non-epic leftovers; docs-lint only scheduler-jobs.md (sase-221.1); validate and validate-committed-plans green; just test-scoped 2443 passed. Benches: trace bench now runs here, 6/7 pass, quiet auto_tick rows_changed=0 and max_staleness_ms=0, idle tick p95 0.16 ms; delta-prep p95 113 ms; j/k next p95 14.3 ms. TRIAGE: +1 sase-1u7 (stale clan-wave bench, the only trace failure), sase-21y, sase-20b (sase-bob URI pragmas), sase-1wg (GIL flake), sase-1vp (artifact link add ~2.5 min/link). DISCOVERED ISSUE notes on sase-221 (scheduler-jobs.md budget) and dev-1f (EvidenceResolver/default_tracking_tip/path_at_tip). reap_spawned_runner_pids is already owned by the sase-221 landing tale. NEW: sase-22b marker-file binding (.4 #1), sase-22c Phase 3 plus the Q6 floor (snoozed 7d, witness-gated), sase-22d remote fleet rows, sase-22e named-proc rows, sase-22f >16-row delta prep, sase-22g RUNNING-claim routing. DECLINED: git-mirror horizon/audit (.3 #1-2, .4 #3; fixed by bb853e8498, tests pass); fakey research-swarm count (.1 #3; now skips with a plugin-drift guard); stale sase-221.3 epic-symbol row (.7 #1; fixed by ab5dfd5793); stale extension rerun (.10 #3; done in this landing); Q9 batch upsert (no burst evidence); deferred-cursor follow-up (cursor_now=now shipped). R7 live restart checklist (sase-21z.10 #2) stays with the user.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21z.1](sase-21z.1.md) | Record every row a manual refresh fixes | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-21z.10](sase-21z.10.md) | Measure the epic against R1 and R3 and record follow-ups | ✓ closed | small | 2026-12-21 | 1 | 0 |
| [sase-21z.2](sase-21z.2.md) | Bring back the delta-scaled fast path under a large dismissed snapshot | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-21z.3](sase-21z.3.md) | Give every piece of pending refresh work a runner | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-21z.4](sase-21z.4.md) | Make watcher death visible and the token probe see WAL commits | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-21z.5](sase-21z.5.md) | Apply queued exact deltas within seconds, including while composing a prompt | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-21z.6](sase-21z.6.md) | Watch all live, waiting, and recently finished rows | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-21z.7](sase-21z.7.md) | Turn capacity drift and project pulses into exact deltas | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-21z.8](sase-21z.8.md) | Add a content-only change cursor to the agent artifact index (sase-core) | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-21z.9](sase-21z.9.md) | Turn index drift into exact deltas through the change cursor | ✓ closed | medium | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21z: Agents tab auto-refresh converges without `rr` [closed]"]
    n1["sase-21z.1: Record every row a manual refresh fixes [closed]"]
    n2["sase-21z.10: Measure the epic against R1 and R3 and record follow-ups [closed]"]
    n3["sase-21z.2: Bring back the delta-scaled fast path under a large dismissed snapshot [closed]"]
    n4["sase-21z.3: Give every piece of pending refresh work a runner [closed]"]
    n5["sase-21z.4: Make watcher death visible and the token probe see WAL commits [closed]"]
    n6["sase-21z.5: Apply queued exact deltas within seconds, including while composing a prompt [closed]"]
    n7["sase-21z.6: Watch all live, waiting, and recently finished rows [closed]"]
    n8["sase-21z.7: Turn capacity drift and project pulses into exact deltas [closed]"]
    n9["sase-21z.8: Add a content-only change cursor to the agent artifact index (sase-core) [closed]"]
    n10["sase-21z.9: Turn index drift into exact deltas through the change cursor [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n10
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n10
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21z.1.md) | [sase-21z.1](sase-21z.1.md) | 1 |
| [bbugyi200.athena.sase-21z.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.10/README.md) | [sase-21z.10](sase-21z.10.md) | 0 |
| [bbugyi200.athena.sase-21z.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.2/README.md) | [sase-21z.2](sase-21z.2.md) | 1 |
| [bbugyi200.athena.sase-21z.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.3/README.md) | [sase-21z.3](sase-21z.3.md) | 1 |
| [bbugyi200.athena.sase-21z.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.4/README.md) | [sase-21z.4](sase-21z.4.md) | 1 |
| [bbugyi200.athena.sase-21z.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.5/README.md) | [sase-21z.5](sase-21z.5.md) | 1 |
| [bbugyi200.athena.sase-21z.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21z.6.md) | [sase-21z.6](sase-21z.6.md) | 1 |
| [bbugyi200.athena.sase-21z.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.7/README.md) | [sase-21z.7](sase-21z.7.md) | 1 |
| [bbugyi200.athena.sase-21z.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.8/README.md) | [sase-21z.8](sase-21z.8.md) | 1 |
| [bbugyi200.athena.sase-21z.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.9/README.md) | [sase-21z.9](sase-21z.9.md) | 1 |
| [bbugyi200.athena.sase-21z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.land/README.md) | [sase-21z](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e6fec6a`](https://github.com/sase-org/sase-core/commit/e6fec6aff86de055e8408649b96514c365e6a3d7) | feat(agent-scan): add content change cursor to artifact index | [sase-21z.8](sase-21z.8.md) | 2026-12-21 09:41:57 EST |
| sase | [`0a1e023`](https://github.com/sase-org/sase/commit/0a1e0236c33ee5c6df73aec48378cef4ec6b6f00) | feat(ace): record Agents-tab rows a manual refresh has to fix | [sase-21z.1](sase-21z.1.md) | 2026-12-21 10:30:24 EST |
| sase | [`df38707`](https://github.com/sase-org/sase/commit/df38707f9febea3e41b0c3a0ca85bf04b9097099) | feat(agents): delta-scaled fast path for dismissed bundles | [sase-21z.2](sase-21z.2.md) | 2026-12-21 11:13:51 EST |
| sase | [`da64d5d`](https://github.com/sase-org/sase/commit/da64d5dc43377b67a99a0c25a8f28fb1f35879e4) | fix(ace): preserve pending agents refresh work | [sase-21z.3](sase-21z.3.md) | 2026-12-21 11:51:47 EST |
| sase | [`8c849f8`](https://github.com/sase-org/sase/commit/8c849f8f5d5f24a2861b64558e96bc263a67744c) | fix(ace): keep the Agents watcher alive and WAL-aware | [sase-21z.4](sase-21z.4.md) | 2026-12-21 12:11:56 EST |
| sase | [`bd0adf0`](https://github.com/sase-org/sase/commit/bd0adf0b14b949ad487444ae6d9160676bd6fd5e) | feat(ace): apply queued agent deltas from 1s countdown with bounded fast-path | [sase-21z.5](sase-21z.5.md) | 2026-12-21 12:17:18 EST |
| sase | [`a981561`](https://github.com/sase-org/sase/commit/a9815610f36f22aa9512464112369804df9c33a5) | feat(ace): watch live, waiting, and recently finished Agents rows | [sase-21z.6](sase-21z.6.md) | 2026-12-21 13:09:49 EST |
| sase | [`a16fe2a`](https://github.com/sase-org/sase/commit/a16fe2aeab15ccd0f8a0bc1e5954bc59ec445cd0) | feat(ace): feed self-heal sources into agent artifact delta queue | [sase-21z.7](sase-21z.7.md) | 2026-12-21 13:40:22 EST |
| sase | [`e5749d1`](https://github.com/sase-org/sase/commit/e5749d15ae01bc3abe136f24128b5abcffbefd2d) | feat(ace): route agent index drift through change cursor | [sase-21z.9](sase-21z.9.md) | 2026-12-21 14:35:05 EST |
| sase | [`8b050c9`](https://github.com/sase-org/sase/commit/8b050c90ac22c256d172ec9e9769fc17c4e8e3ad) | fix(ace): land sase-21z Agents auto-refresh leftovers | [sase-21z](README.md) | 2026-12-21 16:40:36 EST |
| sase--plans | [`sase--plans@3315223`](https://github.com/sase-org/sase--plans/commit/331522395655a6741047f74fdee2e3d4d0d9250a) | chore(plans): mark agents\_tab\_auto\_refresh plan done | [sase-21z](README.md) | 2026-12-21 16:41:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21s.5][1] | Check whether sase-21z epic owns DismissedLookupIndex symvision leftover | 1 |
| read-by | [agent:sase-21z.2][2] | epic context for phase 2 | 1 |
| read-by | [agent:sase-21z.4][3] | Need parent epic scope, phase list, and whether earlier watcher-integrity work already landed | 1 |
| read-by | [agent:sase-21z.7][4] | Need epic plan context | 1 |
| read-by | [agent:sase-221.land--code][5] | Need landing closeout verification for sase-221 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.7/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-221.land.md

<!-- sase:referenced-by:end -->
