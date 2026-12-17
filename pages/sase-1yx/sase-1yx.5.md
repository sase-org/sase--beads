# Bead: sase-1yx.5 — Go live · epic 2 dispatch on athena

[Bead Pages](../README.md) / [sase-1yx](README.md) / sase-1yx.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.5` · **Size:** medium
**Created:** 2026-12-15 15:40:22 EST · **Closed:** 2026-12-16 12:42:02 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

## Description

rollout-2: one gate installs epic 2, enables the athena routine, and sets dispatch_ok; the follow-up runs the live checks and posts one confirmation.

## Notes

[2026-12-16T16:29:22Z · sase-1yx.5--3] ROLLOUT FAILURE · Post-three-tick verification did not pass. Athena doctor was clean before rollback and the aggregate showed zero launches and zero gated launches, but last-tick counts also showed baselined=0 and harvested=0, so the required baseline and stale-note harvest evidence was not demonstrated. Revision check: Athena/Apollo sase-bob 23fc15d expose entry_point:sase_task_types; Mac sase-bob bf9585d lacks it and its SASE 79ade3e is older. Mac update exited 0 but reported an already editable dev install without advancing. Rollback: Athena intake paused; chezmoi enablement reverted and published as 14912563, then applied with chezmoi update -a --force. Athena now has dispatch disabled and dispatch_ok empty; ledger and notes were preserved. Apollo reports dispatch disabled/intake off with no ledger tick; Mac has no dispatch command or active dispatch routine. Recovery: install the landed sase-bob revision on Mac, then repeat revision verification and the aggregate checks. Phase remains open.

[2026-12-16T17:05:15Z · sase-1yx.5] PROPOSED FOLLOW-UP: Expose a durable baseline indicator in sase bob dispatch status — after a quiet first tick, last_tick.counts.baselined=0 is indistinguishable from never having run intake. The preserved ledger has one valid meta.baseline_taken_at marker and zero baseline rows. Report that marker as a boolean and distinguish manual-bind refreshed from dispatch harvested in the operator check.

[2026-12-16T17:05:22Z · sase-1yx.5] PROPOSED FOLLOW-UP: Reconcile manual binds across re-arms — after the rollout three running manual notes refer to earlier run keys. Named lookup returns different runs for all three (one live, two without a live worker), so the routine silently skips them. Surface aggregate mismatch counts and use the recorded run or authoritative re-arm lineage, without crediting another run or downgrading a live land agent.

[2026-12-16T17:05:29Z · sase-1yx.5] REPAIR PREFLIGHT · Mac has already advanced. All three hosts report clean editable sase 03884bc75, sase-core-rs 0.46.7 and sase-bob 23fc15d with the bob task type. Athena and Apollo have bob f029624 and Mac ba1d325, both past a2921b64. All 12 plugin deployments on each host match a build containing 3322fc54 (Athena compared with opened origin debfa1a2). No reinstall needed. Athena has one valid durable baseline marker, 0 baseline rows, 0 tagged tasks, 0 requests, 0 launch attempts and only the expected paused-trip doctor warning. Apollo and Mac are off with no tick. tailnet-34 closed, dev verified public. The earlier 2e1378e8 change omitted dev from public_ok. Dry-run of the reverse of 14912563 plus public_ok: [dev] in the Athena overlay confirms 6 public_ok, 5 dispatch_ok, job enabled at 60 s on Athena only and empty dispatch_ok on the other two hosts. No symbols. Earlier alert already delivered. The required Repair and retry decision is outstanding.

[2026-12-16T17:07:52Z · sase-1yx.5] PROPOSED FOLLOW-UP: Align indefinite rollout gates with SASE timeouts — the umbrella plan calls for omitting gate_timeout_seconds to wait indefinitely, but GateSpec.from_mapping assigns GATE_TURN_DEFAULT_TIMEOUT_SECONDS (86400) for a turn, verified on the installed SASE. Provide a supported indefinite option or document the required timeout continuation.

[2026-12-16T17:27:41Z · sase-1yx.5--1] PROPOSED FOLLOW-UP: Make manual refresh tolerate unnamed STARTING rows — an unrelated row without a name in sase agent list -j -a causes SaseClient.agents() to raise SaseError before any targeted sase bob refresh can run. Keep exact-run safeguards and treat ambiguous rows as unknown.

[2026-12-16T17:29:13Z · sase-1yx.5--1] APPROVED REPAIR · Gate custom-52570522-85ed-4a7b-b79c-8755bae3a874. Published chezmoi 49a5183f after a passing just check (3b851ee733cace2879bd53e9b2197d76). Verified both applied files on Athena. All three hosts pin agents.writer to athena, run sase-bob 23fc15d with the task type and tick entry, meet the Bob revision floor and have 12 matching plugins each. No reinstall or plugin overwrite. Athena alone enables dispatch and the 60 s job, public_ok 6, dispatch_ok 5, all visibility checks passed. Apollo and Mac remain off with empty dispatch_ok and no tick. Restarted Athena scheduler and observed harvest while paused. Two confirmed inactive manual notes refreshed to unknown by exact run, zero other state changes and zero inactive running notes. One live umbrella rearm has different run keys and a pending gate and was deliberately untouched. Rechecked and cleared only the Dec 16 16:21:11 UTC pause. One valid baseline marker, zero baseline tags, current tags, requests, launch attempts, failures or new incidents. Intake on and all 13 doctor checks ok. Three new scheduled ticks still require verification.

[2026-12-16T17:41:42Z · sase-1yx.5--2] ROLLOUT-2 LIVE · Approved repair 49a5183f. Monitor 7h19sbnzx4e1 exited 0. Samples 2, 9 and 15 observed three distinct new scheduled ticks with intake on, harvest, intake and gates present, all quiet. Zero writer refusals, launches, failures or trips. Live recheck passed all 13 doctor checks. Read-only ledger showed one valid meta.baseline_taken_at before monitoring, zero baseline tags, current tags, requests, cumulative launch attempts, failures or ungated launches. Only the cleared Dec 16 16:21:11 UTC pause remains. No new dispatch incident. Zero harvested is expected with no requests. Effective config confirmed the 60 s job and intake enabled only on Athena, 6 public_ok and exactly bob-cli, sase, sase-spotify, tailnet and dev in dispatch_ok. All three writer pins select Athena. Apollo and Mac both have the job disabled, empty dispatch_ok, intake off and no tick. Two old manual notes were refreshed to unknown during repair. The single remaining running note has a live umbrella rearm with a different run key and pending gate. Full lookup passed after one transient unnamed STARTING row cleared. Zero stale running notes, no rearm edit or cross-run credit, and no task settled. No prior confirmation. Sent and verified one success notification with zero duplicates.

[2026-12-16T17:42:02Z · sase-1yx.5--2] Verified Epic 2 live on Athena only. Three distinct quiet scheduled ticks, all 13 doctor checks passed, durable baseline valid, and zero tagged requests, launches, failures, new trips, incidents or stale running notes. The live rearm was preserved. Apollo and Mac remain disabled. Exactly one confirmation verified. No epic symbols remain.

## Dependencies

- **Depends on:** [sase-1yx.3](sase-1yx.3.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.4](sase-1yx.4.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.7](sase-1yx.7.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.5.md) | [sase-1yx.5](sase-1yx.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1nm][1] | Inspect Go live epic 2 bead | 1 |
| read-by | [agent:1nn][2] | Check current status of rollout phases leading into Epic 5 | 1 |
| read-by | [agent:sase-1yx.5--1][3] | Need the phase scope, epic decisions, design file, and remaining work before carrying out the approved gate | 2 |
| read-by | [agent:sase-1yx.5--3][3] | Verify the rollout failure and rollback are recorded while the phase remains open | 3 |
| read-by | [agent:sase-1yx.6.1.land][4] | Verify nested planning-only turns, rollout status and parent obligations for enforcement landing | 2 |
| read-by | [agent:sase-1yx.7][5] | Check rollout-2 completion format and baseline | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nm/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nn/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.5.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.7/README.md

<!-- sase:referenced-by:end -->
