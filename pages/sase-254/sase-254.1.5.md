# Bead: sase-254.1.5 — Turn it on and prove it

[Bead Pages](../README.md) / [sase-254.1](sase-254.1.md) / sase-254.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-254.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-254.plan.md) · **Assignee:** `sase-254.1.5` · **Size:** medium
**Created:** 2026-12-26 15:08:01 EST · **Closed:** 2026-12-26 19:18:28 EST
**Plan:** [202612/mac\_bob\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md)

## Description

pilot: apply the configuration on the Mac, pair Obsidian with its gateway, and check real @mac tasks end to end. It only runs commands and checks live state, so it ends without a commit.

## Notes

[2026-12-26T22:40:05Z · sase-254.1.4--1] From switch_on (sase-254.1.4), for the pilot:

1. The Mac's agent limit is 2, not 1, and landing max_running_agents: 1 does not change that. Bryan saved a limit of 2 in the TUI on 2026-09-13 with no expiry (~/.sase/max_running_agents_override.json on the Mac, source "ace"), and a saved limit beats the config. Until it is cleared, a second task starts while the first runs, so "The second task waited" will fail. It is Bryan's own setting, so I left it. Ask Bryan to clear it on the Mac before tagging the second task: `,m` opens Launch Control, then Ctrl+R, then Clear. Afterwards runner_effective_limit in `sase agent list -a -j` on the Mac should read 1.

2. athena and apollo do not need a newer Bob for the pilot. The note queue's owner check (check_owner) runs only on the enrolled machine that writes the notes, and `bob vault-sync status` names the Mac (kellys-macbook-pro-local) as that machine. Changes queued by athena and apollo carry hostnames that equal their row names. Both installed Bobs (athena 1e4e7f7, apollo 405e773) read the final config with the mac row: current_host is still athena / apollo and there are no warnings. The one difference is cosmetic: until athena has the hosts commit (0f6507867), `bob gkeep sync` there labels a Keep note whose agent ran on the Mac with kellys-macbook-pro-local instead of mac.

3. Bryan's trial agent on the Mac (1k, claude/opus) finished in 32 seconds, so the Claude sign-in works there.

[2026-12-26T23:08:38Z · sase-254.1.5] Steps 1 and 2 of the pilot are done; step 3 (Bryan's trial) is raised as a gate.

APPLIED: chezmoi 3cc17a13 on athena, apollo and the Mac; `cronctl apply mac` says in_sync. `sase update` on the Mac took 9m49s (sase 35f95fcafb to 6e73fa58e3, sase-core and sase-bob too), nearly all of it the Rust build. It ran the old update code, so I restarted the gateway by hand (pid 62354 to 13987) and the scheduler once more (8800 to 13045). dev, fleet (alias tailnet, as on athena) and roost are added and enabled.

CHECKED ON THE MAC: gateway and scheduler running; `sase bob doctor` 0 errors, 0 warnings, intake on; `bob vault-sync status --json` has agent_task_marker.enabled true (touched_at is null only because no agent task has synced since); current_host is mac; the gateway's /api/v1/health answers 200 from athena at its gateway_url; `sase_update_when_idle --dry-run` skips with the right reasons; `cronctl status mac` in_sync.

OTHER MACHINES (checked): `sase bob preview` of 3 apollo tasks and 3 athena tasks names the same owner on athena, apollo and the Mac, and only the owner says owned. All six name their machine in the block; a task that names none was not tested.
RESEARCH ARMING ON THE MAC (checked): allowed for athena tasks in the sase project.

GH OVER SSH: `gh` has no token in an SSH session on the Mac (login keychain). So over SSH `sase bob preview` says store_unknown for repos that are not in its one-day visibility cache (two sase_bob tasks), and `sase project add` refuses to clone. I cloned the three repos with git and registered the clones. The service itself is fine: its own GitHub probes recorded outcome ok at 23:03 UTC today. Do not read store_unknown over SSH as a dispatch fault.

STILL OPEN: the agent limit is 2 until Bryan clears the saved one (a step in the gate); the trial itself; the first run of the update job; a gateway restart by the new `sase update` code.

[2026-12-27T00:18:08Z · sase-254.1.5--1] Step 4 results, checked on live state 2026-12-26 19:13-19:18 EST, after Bryan answered the trial gate with Done. Bryan made three @mac tasks: dev-2d (launched 18:35, plan rejected by Bryan 18:39), dev-2e (dropped at its launch gate 18:39), dev-2f (launched 18:45, finished 19:15:55, back in the vault as review / done with one research report by 19:17:39).

1. RAN ON THE MAC: PASS. All three notes say dispatch_host: mac (host keeps kellys-macbook-pro-local), and `sase agent list -a -j` on the Mac shows dev-2f--plan and dev-2f--code.
2. ANSWERED FROM OBSIDIAN: PASS for the plan, NOT EXERCISED for a launch. dev-2f's plan approval has source mobile, and the gateway's audit log shows it came from the paired device "Obsidian (bob-ledger-tools)". All three launch gates, and dev-2d's plan rejection, were answered in the TUI on the Mac (source tui). In the code, a gate answered through the gateway takes one path whatever its kind; apollo has one custom gate answered that way (2026-12-23).
3. DESKTOP SESSION: PASS. dev-2f--code was started by the gateway proc of sh.sase.service (domain gui/503), with no SSH variables in its environment. The planner was launched from the TUI, which runs in a tmux session started on the Mac itself, also without SSH variables.
4. SECOND TASK WAITED: NOT EXERCISED. No second task was launched while one was running: dev-2e was dropped, and dev-2f started 7 minutes after dev-2d stopped. runner_effective_limit is 1.0 and the saved limit of 2 is gone. A read-only query of the admission engine (on athena, same sase commit 6e73fa58e3, limit 1.0, one live agent of weight 1.0) blocks a default second task. It admits one with `%q(1.5x,w=0.3)`, which dev-2f's own block carried, so tasks written that way can overlap on the Mac.
5. OTHER MACHINES: PASS. Six tasks previewed on athena, apollo and the Mac name the same owner everywhere, and only the owner says owned. bob:change-d-option names no machine and belongs to athena (source default).
6. RESEARCH ARMING ON THE MAC: PASS. `sase bob preview` there allows arming research for all three athena tasks tried (two in sase, one in bob-cli).

NIGHTLY UPDATE: UNPROVEN. The job has run hourly (16:17 to 19:17) and skipped each time, correctly, because it was outside 01:00-06:00 and the Mac was in use. So no sase update by the job, and no gateway restart by the new update code, has happened yet.
SLEEP: the Mac did not sleep during the pilot (Amphetamine holds it awake), so a task waiting through sleep is unproven.

[2026-12-27T00:18:15Z · sase-254.1.5--1] PROPOSED FOLLOW-UP: Check the first nightly sase-update on the Mac — after a run that updated something, confirm in `cronctl logs sase-update --machine mac` and `sase service status` there that both the scheduler and the gateway restarted; until then the gateway restart in sase update is only covered by tests.

[2026-12-27T00:18:28Z · sase-254.1.5--1] Verified live: @mac tasks are claimed, launched and returned by the Mac (dev-2f finished as review/done, dispatch_host: mac); its plan was approved from Obsidian through the Mac's gateway; the coder was started by the Mac's service in gui/503, not over SSH; athena and apollo tasks, and one that names no machine, keep their owners on all three machines; research for athena tasks can be armed from the Mac; runner_effective_limit is 1. Unproven: a launch approved from Obsidian (Bryan used the Mac's TUI), a real second task waiting (none was launched while another ran; the admission engine does block one at limit 1), the nightly update, the gateway restart by the new sase update code, and a task waiting while the Mac sleeps.

## Dependencies

- **Depends on:** [sase-254.1.2](sase-254.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-254.1.3](sase-254.1.3.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-254.1.4](sase-254.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-254.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.5.md) | [sase-254.1.5](sase-254.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-254.1.4--1][1] | Check the pilot phase's notes before adding what it needs to know | 1 |
| read-by | [agent:sase-254.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.land.md

<!-- sase:referenced-by:end -->
