# Bead: sase-1yx.5 — Go live · epic 2 dispatch on athena

[Bead Pages](../README.md) / [sase-1yx](README.md) / sase-1yx.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.5` · **Size:** medium
**Created:** 2026-12-15 15:40:22 EST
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

## Dependencies

- **Depends on:** [sase-1yx.3](sase-1yx.3.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.4](sase-1yx.4.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.7](sase-1yx.7.md) ◐ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.5.md) | [sase-1yx.5](sase-1yx.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.5--1][1] | Need the phase scope, epic decisions, design file, and remaining work before carrying out the approved gate | 1 |
| read-by | [agent:sase-1yx.5--3][1] | Need the exact rollout manifest and accumulated phase notes before verifying or closing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.5.md

<!-- sase:referenced-by:end -->
