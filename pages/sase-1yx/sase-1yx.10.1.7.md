# Bead: sase-1yx.10.1.7 — Cross-repo exit proofs · real sase\_gateway, real bob, real harvest, and plugin safety suites

[Bead Pages](../README.md) / [sase-1yx.10.1](sase-1yx.10.1.md) / sase-1yx.10.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.md) · **Assignee:** `sase-1yx.10.1.7` · **Size:** large
**Created:** 2026-12-19 00:46:00 EST · **Closed:** 2026-12-19 07:49:33 EST
**Plan:** [202612/bob\_loop\_epic5\_delight.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic5_delight.md)

## Description

prove: run real end-to-end exit proofs across sase-core, sase, bob-cli, sase-bob, and bob-plugins on fixture vaults and isolated SASE homes covering full gate answer round-trip, all five safety cases (stale, already-answered, disconnected, unauthorized, double-tap), zero credentials in synced notes/data.json/ledger/audit logs, mobile fallback, status-bar filtered queues and hidden zero state, inert defaults, and per-repo guarded check suites.

## Notes

[2026-12-19T11:52:58Z · sase-1yx.10.1.7.1.land] Landing audit of sase-1yx.10.1.7.1 before final Agent Card repair. All three children resolved done, all seven phase notes read, no NO COMMIT entries or outstanding epic symbols. No earlier epic notes or additional decisions. Reviewed approved plan and all nine governing decisions. Shared v3 extraction, legacy fallback, bounds and pending-state handling remain Rust-owned. Verified notification versus gate identity, host-owned gate continuation and sparse harvest, the isolated bridge/built plugin harness, safety cases, credential checks, mobile fallback, filtered queues and inert defaults. No evidence of live rollout, vault/config writes, installs outside workspaces, services, sync or memory edits from this epic. No overlapping intervening implementation in SASE stats/snippet, core release, Bob bank, album or record changes.

Verified revisions for the rollout manifest before repair (all matched origin/HEAD at inspection).
* sase dc989f54aeebf6e4e04d3e60f6a0ce6a7c6a835c pins 00d5085a817f212a4514cfe5a1cde541a33d7fc4. Verified just check run 2ede61434d402211550af08453f2cc0a exit 0. Substituting the pre-finalizer e53a65a4 pin reproduces tested tree bcb9b435458140ff17767e8725e4b912033de066 exactly.
* sase-core 00d5085a817f212a4514cfe5a1cde541a33d7fc4 includes e53a65a454dee29b3d060dd769989e87e95bdd47. Confirmed tested tree 5c7821e41e6f9fd9dfc72cb86b85a061367fa686 and successful just check runs 9eed5b11ec8f9d8d49c4525668ef2dc6 and 94734e2e080067070b992ce61a753585.
* sase-bob 45d8a8aa97b6b7e0031bbb00356f7a5046f6ef5d matches tested tree 9e65184dd6f0149b5524b401253442e5b47ff6a0. Confirmed just check 4695c067f518c04487047ab1dbd769dd exit 0 (958 tests, 90.18%). Phase 3 reports 72/72 E2Es including all six gateway tests with bob-plugins 345dbd24f442ac615c76465aff08eb7a8f85f395.
* bob-cli 472cc17f732fd85426fcca946810cf36197ba7f7 unchanged since phase 3 just check and 109 native plus 51 CLI agent tests passed.
* bob-plugins 4bc50ed518b5e7367c2fccc8f6b40bc606f18a21 includes fe40ea3d01fe1f95cbb9b30bc4b6f4c6063cbbe7. Subsequent album/record diff since phase 3 does not touch gateway fragments or driver. Lander reran npm ci, build:check, validate (12/12), 68 focused tests including GW, npm test (12,974 unit passes, 27 skips, 53 perf passes) and docs:check (449 passed, one skipped) with opened bob-cli. Recheck the repaired plugin before rollout.

Follow-up triage complete under the current landing instructions. No duplicate task or active epic caused the two unrelated plugin findings.
* PROPOSED FOLLOW-UP: sase-1yx.10.1.7.1.2 #1, bob-plugins docs/develop/plugin-apis.md exceeds the mounted develop page budget. Ready bug sase-20q (medium), also covers that part of sase-1yx.10.1.6 #1. Verified 10,348 words before the bank docs change and 10,377 on both sides of the gateway patch, cap 8,000. The docs check succeeds with this warning. Evidence file:explicit:bfaa0c075cd54bdbc92bcd88.
* PROPOSED FOLLOW-UP: sase-1yx.10.1.7.1.3 #1, viewport keystroke timing in scripts/test-ledger-tools-task-link-marks-live.cjs:1239. Ready flake sase-20r (large, root cause uncertain). At 345dbd24 one failure at 25.0 ms and one unchanged pass. Test unchanged, two serial passes and full suite green at 4bc50ed5. Evidence file:explicit:7ee69786936d142b02b59209.
* PROPOSED FOLLOW-UP: sase-1yx.10.1.7.1.3 #2, legacy completion fixture kept pre-switch config. Declined a new task because 45d8a8aa clears the config cache between changing enforcement and reopening the fixture, and the verified tree passed all 72 E2Es including that proof. No residual failure.
These outcomes are already recorded. Do not duplicate the two tasks.

DISCOVERED ISSUE: Landing blocked by Agent Card behavior in bob-plugins 4bc50ed5. Run the synthetic modal probe file:explicit:46086570eadd8a7f38cb9fe5 under the hermetic Bob shim. The new option.id derived in fe40ea3d aliases an explicit ID with another label, or two labels with the same first 128 characters. In both valid questions clicking button 2 posts index 0 and the wrong label. Also reproduced canceled required feedback crossing to a different option (stale gateFeedbackEl in 271m from sase-1yx.10.1.6, now reachable on real branches), and a raw gh_org__repo identifier rendered in question button text and data via 142o. These are in-scope Agent Card defects. A single repair tale under sase-1yx.10.1.7.1 will address them, verify and finish the child landing and phase sase-1yx.10.1.7. Keep both open until then.

[2026-12-19T12:48:54Z · sase-1yx.10.1.7.1.land--code] Agent Card repair evidence for the rollout manifest. The five opened checkout HEADs matched the lander audit: sase dc989f54aeebf6e4e04d3e60f6a0ce6a7c6a835c pins sase-core 00d5085a817f212a4514cfe5a1cde541a33d7fc4; sase-bob 45d8a8aa97b6b7e0031bbb00356f7a5046f6ef5d; bob-cli 472cc17f732fd85426fcca946810cf36197ba7f7; bob-plugins repair base 4bc50ed518b5e7367c2fccc8f6b40bc606f18a21. No drift affecting the gateway integration. Repaired tested bundle SHA-256: 846a181f3ece3ab1fb007e3a18f5813ac2aed53b19da038882c97adb72431342.

Evidence: supplied synthetic probe 4/4; explicit hermetic GW suite 13/13; bundle budget tests 2/2; npm run build, build:check, and validate passed; npm test passed with 12,974 unit tests and 27 skips plus 53/53 performance tests. BOB_CLI_DIR-backed docs:check passed (449 passed, 1 skipped); it reports the already-tracked plugin API page warning at 10,377 words versus the 8,000-word cap (follow-up sase-20q). Isolated real sase_gateway E2E passed all 6 tests with no skips, covering the three round trips, five safety cases, credential scans, mobile fallback, filtered dashboard and hidden zero state, and inert defaults. Existing sase and core checks and pinned revision remain as in the lander audit.

## Dependencies

- **Depends on:** [sase-1yx.10.1.3](sase-1yx.10.1.3.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [sase-1yx.10.1.4](sase-1yx.10.1.4.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [sase-1yx.10.1.6](sase-1yx.10.1.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.1.7.md) | [sase-1yx.10.1.7](sase-1yx.10.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.10.1.7.1.1][1] | Check if any additional notes or context exist on parent phase | 1 |
| read-by | [agent:sase-1yx.10.1.7.1.land--code][2] | Verify delegated close resolution and recorded repair evidence | 2 |
| read-by | [agent:sase-1yx.10.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.1.7.1.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.land/README.md

<!-- sase:referenced-by:end -->
