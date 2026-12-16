# Bead: sase-1yx.2.1.1.1.4 — Same-boot crash notices and the land-agent jump

[Bead Pages](../README.md) / [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) / sase-1yx.2.1.1.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) · **Assignee:** `sase-1yx.2.1.1.1.4` · **Size:** small
**Created:** 2026-12-15 17:47:09 EST · **Closed:** 2026-12-16 00:46:45 EST
**Plan:** [202612/rearm\_dead\_epic\_waiters.md](https://github.com/sase-org/sase--plans/blob/main/202612/rearm_dead_epic_waiters.md)

## Description

crash-notices: a waiter of an open epic that died in the current boot without a user kill gets one notice naming the recovery command, and re-arm notices jump to the land agent by name.

## Notes

[2026-12-16T05:42:45Z · sase-1yx.2.1.1.1.4] REPRO (before/after): tests/test_axe_chop_epic_rearm_crashes.py::test_same_boot_crash_notices_once_and_a_repeat_pass_stays_silent seeds an open epic with a phase waiter whose process_identity is dead under the current (pinned) boot boot-now, with no stopped_at and no kill intent, past the armed cutoff. Before: the job counted dead_same_boot=1 but formed no group, so slot_same_boot=0, notices=0 and reason=no_dead_waiters (assert 0 == 1 on slot_same_boot). After: one notice with dedup key rearm-crashed:<project>:<resolved artifact dir>, JumpToAgent with cl_name + raw_suffix=<artifact dir name> (no agent_name), notes naming the agent, "died while waiting", "without a user kill", and sase bead work <epic> --yes-to-all; the repeat pass posts nothing and counts the epic settled. Land-agent jump: tests/ace/tui/test_notification_jump_to_agent_reveal.py::{test_agent_name_without_raw_suffix_matches_the_named_row, test_agent_name_match_ignores_a_stale_cl_name, test_unloaded_agent_name_warns_with_the_agent_name} failed against the old handle_jump_to_agent (3 failed, 11 passed) and pass after.

[2026-12-16T05:42:53Z · sase-1yx.2.1.1.1.4] EXIT EVIDENCE: scan (_epic_rearm_scan.scan_epic_waiters now takes cutoff + observed) groups same-boot dead epic waiters that are past the cutoff (started after it, or observed alive after it), not stopped, and not user-killed; EpicGroup.crashed maps their dirs to cl_name and dirs covers them, so settlement covers crashes too. sase_chop_epic_rearm posts one crash notice (post_crash_notice, key rearm-crashed:<project>:<artifact_dir>, recorded in state.notified) per verdict.crashed_slots entry of every non-rearm verdict, skipping dirs an in-flight re-arm settlement already covers (unless its proc failed). Run.notify now returns whether the key is recorded; an epic settles only once its crash (and live-owner) notices are recorded, so a failed post retries next pass; a crash-only group whose notices are all posted settles as crash_noticed even for remote_slot/unknown_liveness. handle_jump_to_agent matches the row agent_name when action_data has agent_name and no raw_suffix (re-arm/live-owner/failure notices); raw_suffix notices (completions, commit expectations, crash notices) keep cl_name matching. tests/test_axe_chop_epic_rearm_crashes.py (8: crash notices once and repeat stays silent; stopped and user-kill-intent same-boot deaths silent; pre-cutoff crash silent; observed pre-cutoff runner that later crashes notices once; crash in an epic being re-armed silent with only the re-arm notice; crash beside a live owner notices once; failed crash post retried next pass then settled). test_same_boot_death_never_rearms updated to expect only the crash notice. Jump tests: 4 new in test_notification_jump_to_agent_reveal.py incl. test_raw_suffix_keeps_cl_name_matching_despite_agent_name. Justfile EpicRearmCrashedSlot --epic-symbol row removed (the job consumes it). Docs: scheduler-default-routines.md#epic-rearm (crash notices bullet, land-agent jump, wait_checks paragraph), notification-types.md epic_rearm row, default_config.yml epic_rearm description. sase tool run check 29598855: every lint stage green (ruff, mypy, symvision, docs contract, SASE validation, docs build); test lane escalated to full: 66611 passed, 1 failed (known flake, see follow-up). After adding the observed-path test: affected suites 56 passed, just _lint-mypy and _lint-test-waits green.

[2026-12-16T05:43:01Z · sase-1yx.2.1.1.1.4] PROPOSED FOLLOW-UP: [flake] tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module failed once in sase tool run check 29598855 (AttributeError: module sase_core_rs has no attribute PAYLOAD during the swap) and passed 3/3 in isolation on the same tree; already tracked by sase-1xu, no new bead needed.

[2026-12-16T05:46:45Z · sase-1yx.2.1.1.1.4] Closed by explicit `sase stitch create -B close` after create_commit landed 3d92f8a70f ("feat(axe): post same-boot crash notices and jump re-arm notices to the land agent"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1yx.2.1.1.1.4` if more work remains.

## Dependencies

- **Depends on:** [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.1.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.4/README.md) | [sase-1yx.2.1.1.1.4](sase-1yx.2.1.1.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3d92f8a`](https://github.com/sase-org/sase/commit/3d92f8a70f15ac6ec603a5c570af81eea26158fa) | feat(axe): post same-boot crash notices and jump re-arm notices to the land agent | [sase-1yx.2.1.1.1.4](sase-1yx.2.1.1.1.4.md) | 2026-12-16 00:44:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.1.1.3][1] | Check sibling phase notes for landed work and epic symbols keyed to this phase | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.4][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md

<!-- sase:referenced-by:end -->
