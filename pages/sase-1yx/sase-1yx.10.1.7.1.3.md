# Bead: sase-1yx.10.1.7.1.3 — sase-bob · real sase\_gateway, bob-cli, harvest, and plugin exit proofs

[Bead Pages](../README.md) / [sase-1yx.10.1.7.1](sase-1yx.10.1.7.1.md) / sase-1yx.10.1.7.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.1.7.md) · **Assignee:** `sase-1yx.10.1.7.1.3` · **Size:** medium
**Created:** 2026-12-19 03:46:24 EST · **Closed:** 2026-12-19 06:34:10 EST
**Plan:** [202612/epic5\_prove.md](https://github.com/sase-org/sase--plans/blob/main/202612/epic5_prove.md)

## Description

e2e-gateway-proofs: bump sase-core-revision.txt past core-question-items, add sase-bob real_sase_gateway E2E suite against real sase_gateway, real debug bob-cli, source sase, and built bob-plugins proving full round-trip, all five safety cases, zero credential leaks, mobile fallback, status-bar filtered queues and zero collapse, and inert defaults, then verify all five repos and record exact SHAs.

## Notes

[2026-12-19T11:16:06Z · sase-1yx.10.1.7.1.3] PROPOSED FOLLOW-UP: Stabilize the bob-plugins viewport timing test — on clean 345dbd24f442ac615c76465aff08eb7a8f85f395 npm test failed only scripts/test-ledger-tools-task-link-marks-live.cjs:1239 (keystroke rebuild took 25.0ms of CPU) during cross-repo builds. The unchanged rerun passed all unit and perf suites.

[2026-12-19T11:28:09Z · sase-1yx.10.1.7.1.3] PROPOSED FOLLOW-UP: Legacy completion fixture retained pre-switch config — the full run and an isolated rerun on a clean archive of sase-bob 216271db1aff5c74e8f07056c86b6cd5df44eca0 failed at real_sase_completion.py:611 with “fresh generation is not stamped enforced”. Clearing the process config cache on the simulated restart fixed the clean reproduction. Included the minimal fixture correction here, so no new task is needed if the full rerun stays green.

[2026-12-19T11:33:54Z · sase-1yx.10.1.7.1.3] Phase 3 verification for the rollout manifest

| Repository | Verified HEAD (origin/HEAD) | Checks |
| --- | --- | --- |
| sase | ce16d622e314a08198f23c8659d254dc5c85a551 | just install-venv with linked core, pin matches e53a65a454dee29b3d060dd769989e87e95bdd47, sase tool run check 2ede61434d402211550af08453f2cc0a passed including scoped tests |
| sase-core | e53a65a454dee29b3d060dd769989e87e95bdd47 | Phase 1 present, rebuilt cargo build --locked -p sase_gateway --bin sase_gateway with the neutral request fix, sase tool run check 94734e2e080067070b992ce61a753585 passed including the new pending-action regression |
| sase-bob | 216271db1aff5c74e8f07056c86b6cd5df44eca0 | Source install-venv, sase tool run check 4695c067f518c04487047ab1dbd769dd passed 958 tests at 90.18% coverage, just e2e -n 6 --dist=worksteal passed all 72 including all six live gateway cases and research capture |
| bob-cli | 472cc17f732fd85426fcca946810cf36197ba7f7 | cargo build --locked --bin bob, cargo test --lib native::agents (109), cargo test --test cli agents (51) and just check passed |
| bob-plugins | 345dbd24f442ac615c76465aff08eb7a8f85f395 | Includes Phase 2 fe40ea3d01fe1f95cbb9b30bc4b6f4c6063cbbe7. npm ci, npm run build:check and npm test passed on unchanged retry (12,970 unit, 27 skipped, 53 perf) |

The verified source trees including this phase's edits were sase bcb9b435458140ff17767e8725e4b912033de066, sase-core 5c7821e41e6f9fd9dfc72cb86b85a061367fa686 and sase-bob 9e65184dd6f0149b5524b401253442e5b47ff6a0. These are Git tree IDs. The host creates the three commit IDs after this turn and follows the pushed core fix in sase-core-revision.txt via the configured revision_pin. Use the host commit evidence for the resulting rollout SHAs.

The live plan exposed a false already_handled response. The core now recognizes v3 request.json, response.json and cancellation.json alongside legacy files. Plan and question follow-ups use host completion and harvest, with only the provider spawn replaced. Pairing uses the sandbox SASE home because the binding appends mobile_gateway. No live vault, service, plugin deployment, or machine config changes.

[2026-12-19T11:34:10Z · sase-1yx.10.1.7.1.3] Verified all five repos and recorded HEADs, tested Git trees and run IDs. All 72 live E2E tests passed, including plan, custom gate and v3 question round trips, all five safety cases, credential scans, mobile fallback, filtered dashboard and inert defaults. Fixed the neutral gateway request state and two fixture timing/cache issues. Guarded SASE, sase-core and sase-bob checks passed with 90.18% sase-bob coverage. bob-cli check and both focused suites passed. Plugin build and tests passed on unchanged retry. No epic-symbol entries remain.

## Dependencies

- **Depends on:** [sase-1yx.10.1.7.1.1](sase-1yx.10.1.7.1.1.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [sase-1yx.10.1.7.1.2](sase-1yx.10.1.7.1.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.7.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.3/README.md) | [sase-1yx.10.1.7.1.3](sase-1yx.10.1.7.1.3.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@00d5085`](https://github.com/sase-org/sase-core/commit/00d5085a817f212a4514cfe5a1cde541a33d7fc4) | fix(gateway): recognize pending v3 gate bundles alongside legacy requests | [sase-1yx.10.1.7.1.3](sase-1yx.10.1.7.1.3.md) | 2026-12-19 06:35:15 EST |
| sase | [`dc989f5`](https://github.com/sase-org/sase/commit/dc989f54aeebf6e4e04d3e60f6a0ce6a7c6a835c) | build(deps): advance sase-core for v3 gateway questions and pending actions | [sase-1yx.10.1.7.1.3](sase-1yx.10.1.7.1.3.md) | 2026-12-19 06:38:02 EST |
| sase-bob | [`sase-bob@45d8a8a`](https://github.com/bobs-org/sase-bob/commit/45d8a8aa97b6b7e0031bbb00356f7a5046f6ef5d) | test(gateway): exercise live Bob and Obsidian gate round trips and safety checks | [sase-1yx.10.1.7.1.3](sase-1yx.10.1.7.1.3.md) | 2026-12-19 06:40:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.10.1.7.1.3][1] | Confirm outstanding evidence required before closing the phase | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.3/README.md

<!-- sase:referenced-by:end -->
