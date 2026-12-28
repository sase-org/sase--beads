# Bead: sase-252.1.8.1.4 — Recover paused work when a reboot is called off or abandoned

[Bead Pages](../README.md) / [sase-252.1.8.1](sase-252.1.8.1.md) / sase-252.1.8.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) · **Assignee:** `sase-252.1.8.1.4` · **Size:** medium
**Created:** 2026-12-28 07:58:08 EST · **Closed:** 2026-12-28 13:59:20 EST
**Plan:** [202612/planned\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)

## Description

rollback: coordinate ownership and bounded launch holds, reconcile interrupted pauses and continue the right agents once on the same boot from the caller or recovery job.

## Notes

[2026-12-28T18:59:13Z · sase-252.1.8.1.4] PROPOSED FOLLOW-UP: Post a summary when the recovery job calls off an abandoned reboot — sase reboot status shows the reason, deferred work and next action, but reboot_recovery posts no notification because post_restart_notice needs a boot time. A person whose terminal died only learns about it by asking.

[2026-12-28T18:59:20Z · sase-252.1.8.1.4] One cancellation path for the caller and the job: own_reboot(store) (kernel lock, not kept by children), LaunchHold(owner, restart_id).arm()/renew(), and roll_back(owner, restart_id, reason=, seconds=). The job calls roll_back_abandoned. For sase-252.1.8.1.5: hold own_reboot across the whole operation, arm only after begin_restart and agent_listed are saved, collect pause workers before roll_back, call it again while finished is False, and reuse SHUTDOWN_SECONDS. Remove the LaunchHold and roll_back Justfile entries there. For sase-252.1.8.1.6: status -j gained note and next_step; the docs do not describe cancellation yet. sase-core changed too: agent_carried is legal while canceling and canceled, since otherwise an earlier manual hold could not be resumed after a canceled reboot, and agent_deferred can note an unfinished pause. The coordinated host commit must advance sase-core-revision.txt; verify at epic landing. Verified: 33 rollback tests (death at 11 pause steps, order window, changed boot, second cancel, manual resume race), 539 reboot/job/CLI/hold tests, 16 fakey tests including a SIGKILLed command with two racing jobs. sase-core check 8336b67277a314f413260bff8fbdaa01 passed; an earlier run under load hit the known flake sase-1vv. sase check cabffa4854b0b55ffc99d1f45445b884: 72577 passed, all lint stages passed, and 5 failures in tests/project_onboarding/test_configured.py from sase-github 0.2.12, already recorded on sase-252.1.8.1.2 and .3; all 8 tests there pass with linked 0.2.26. No sudo, no reboot, no real agent paused.

## Dependencies

- **Depends on:** [sase-252.1.8.1.1](sase-252.1.8.1.1.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [sase-252.1.8.1.5](sase-252.1.8.1.5.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.4/README.md) | [sase-252.1.8.1.4](sase-252.1.8.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@fdbdf13`](https://github.com/sase-org/sase-core/commit/fdbdf13ccd9081004e9b1e9adb869ef194e3283c) | feat(reboot): give earlier holds back when a planned restart is canceled | [sase-252.1.8.1.4](sase-252.1.8.1.4.md) | 2026-12-28 14:00:39 EST |
| sase | [`53f2581`](https://github.com/sase-org/sase/commit/53f2581328f771544c60f606a01f52437ba83d1f) | feat(reboot): continue paused agents when a planned restart does not happen | [sase-252.1.8.1.4](sase-252.1.8.1.4.md) | 2026-12-28 15:20:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.4][1] | Confirm the close | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.4/README.md

<!-- sase:referenced-by:end -->
