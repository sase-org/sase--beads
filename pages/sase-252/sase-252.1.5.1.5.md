# Bead: sase-252.1.5.1.5 — Keep each claim under one owner

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.5` · **Size:** medium
**Created:** 2026-12-26 17:03:57 EST · **Closed:** 2026-12-27 03:25:17 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

claims: protect returning agents from cleanup and competing launches, including the legacy epic recovery path.

## Notes

[2026-12-27T07:19:12Z · sase-252.1.5.1.5] For replay (.6) and service (.7): sase.reboot.claims.RestartClaims says who decides about a dead agent's workspace, bead and slot: restart, user or nobody. It is one lock-free read of the restart state, and the rule is in sase-core (machine_restart_claims). An ended boot counts as unhandled as soon as the kernel boot changes, even before the service host notes it, so protection starts at once. Asking is the whole protection: nothing is pinned, so there is no pin to take back after a transfer or a cancel. The stale-running sweep, the Agents-tab loader, the reverted-Patch cleanup, bead_claim_checks, sase bead work, stranded-bead and zombie recovery, and agent holds all ask it. A claim that a restart keeps counts its TTL from the boot, not from the launch.

Turn.claim now holds the exact RUNNING row that the restart found. judge_turns refuses a start (missing_fact liveness) once that row was released, moved, pinned, taken over or doubled, also on shared slot 0. Replay can use it as the expected_from of its transfer. The transfer itself still matches slot 0 by PID and Patch only.

epic_rearm gets one answer for a whole epic from sase-core (machine_restart_epic_hold), in the job and in the last guard: restart_active defers it and spends nothing, left_to_restart and recovery_off keep it down. A boot that was retired without a decision about a waiter counts as passed over, so service can account for skipped boots simply by retiring them while the switch is off.

The setting reboot.recover_agents (default true) exists already, with schema, generated reference and sase.config.get_reboot_recover_agents(). Service still has to check it at startup, on ticks and at dispatch. The prose in docs/reference/automation is left to .8.

[2026-12-27T07:53:33Z · sase-252.1.5.1.5] PROPOSED FOLLOW-UP: Dismissing an unfinished agent records no stop — dismiss_named_agent (src/sase/agent/running.py) releases the claim and drops the wait markers of a dead waiting agent without writing a stop request, so an agent without a workspace claim (home, or claim already gone) can still come back after a restart. sase agent kill had the same gap for an agent with no live process and is fixed here. Seen by reading, not reproduced.

[2026-12-27T07:54:05Z · sase-252.1.5.1.5] Verified: sase tool run check passed in sase (1c57789b3325e06bdb0a1021398aae8b, every lint gate plus the full test suite) and in sase-core (047d36d861c7fd292410713139b068d1). New tests use the real store, scan, core rules, bead store and claims: numbered, shared slot-zero, pinned and silent claims before, during and after the search; a claim that changed hands during a launch; bead release and tombstones; manual bead work, a restart noticed during its launch, and a returning retry; every row of the epic_rearm table in the job and in the guard of a late proc; repeated restarts, the off switch and passed-over boots; zombie recovery; holds. Same-boot cleanup, live-owner and crash handling still pass. epic-symbols is clean. Nothing notes a boot in production until sase-252.1.5.1.7, so until then every cleanup follows its old rules.

[2026-12-27T08:25:17Z · sase-252.1.5.1.5] Closed by explicit `sase stitch create -B close` after create_commit landed 8d62b77739 ("feat(reboot): keep what a returning agent holds away from every cleanup"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.5.1.5` if more work remains.

[2026-12-27T08:34:00Z · sase-252.1.5.1.5] PROPOSED FOLLOW-UP: The after-rebase import gate stops without checking anything when a module reads package data while it is imported — tools/_check_rebase_imports.py loads sase modules through _CommittedSourceLoader, which has no get_resource_reader, so importlib.resources.files("sase").joinpath("default_config.yml").read_text() raises "FileNotFoundError: Can't open orphan path". Example reader: src/sase/ace/tui/keymaps/defaults.py. The gate reports "checker bug" and allows publication. Reproduced with that loader alone. It happened twice while landing 8d62b77739, and 42 commit_hooks records from 202612 contain the same error, so real import conflicts can reach master unchecked. It is a different cause from sase-25e (circular import) and sase-248 (path missing from the final tree). Fix direction: give the loader a resource reader that serves the committed tree, plus a test with a module that reads default_config.yml at import. For 8d62b77739 the gap was covered by hand: mypy and ruff pass, all 31 changed sase modules import, and the 280 tests in the changed test files pass.

## Dependencies

- **Depends on:** [sase-252.1.5.1.4](sase-252.1.5.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.6](sase-252.1.5.1.6.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.7](sase-252.1.5.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md) | [sase-252.1.5.1.5](sase-252.1.5.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d068fe2`](https://github.com/sase-org/sase-core/commit/d068fe25cfc1a55fa70812cb55db451a7b1258a2) | feat(machine-restart): say who owns the claims of a cut-off agent | [sase-252.1.5.1.5](sase-252.1.5.1.5.md) | 2026-12-27 02:55:00 EST |
| sase | [`8d62b77`](https://github.com/sase-org/sase/commit/8d62b77739d2c3a698307c89a6784b60b4886c5d) | feat(reboot): keep what a returning agent holds away from every cleanup | [sase-252.1.5.1.5](sase-252.1.5.1.5.md) | 2026-12-27 03:24:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.5.1.5][1] | Check for changes before closing | 3 |
| read-by | [agent:sase-252.1.5.1.6][2] | Need sibling phase notes and handoffs for replay phase | 1 |
| read-by | [agent:sase-252.1.5.1.7][3] | Need sibling phase notes and handoffs for the service phase | 1 |
| read-by | [agent:sase-252.1.5.1.8][4] | Sibling phase notes for the exercise phase | 1 |
| read-by | [agent:sase-252.1.5.1.land][5] | Need the child scope and notes | 1 |
| read-by | [agent:toobig-dv.cli_detail_sections.0][6] | Check whether it tracks the new rearm reasons that break the facade count test | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-dv.cli_detail_sections.0/README.md

<!-- sase:referenced-by:end -->
