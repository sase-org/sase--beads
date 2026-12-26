# Bead: sase-254.1.5 — Turn it on and prove it

[Bead Pages](../README.md) / [sase-254.1](sase-254.1.md) / sase-254.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-254.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-254.plan.md) · **Assignee:** `sase-254.1.5` · **Size:** medium
**Created:** 2026-12-26 15:08:01 EST
**Plan:** [202612/mac\_bob\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md)

## Description

pilot: apply the configuration on the Mac, pair Obsidian with its gateway, and check real @mac tasks end to end. It only runs commands and checks live state, so it ends without a commit.

## Notes

[2026-12-26T22:40:05Z · sase-254.1.4--1] From switch_on (sase-254.1.4), for the pilot:

1. The Mac's agent limit is 2, not 1, and landing max_running_agents: 1 does not change that. Bryan saved a limit of 2 in the TUI on 2026-09-13 with no expiry (~/.sase/max_running_agents_override.json on the Mac, source "ace"), and a saved limit beats the config. Until it is cleared, a second task starts while the first runs, so "The second task waited" will fail. It is Bryan's own setting, so I left it. Ask Bryan to clear it on the Mac before tagging the second task: `,m` opens Launch Control, then Ctrl+R, then Clear. Afterwards runner_effective_limit in `sase agent list -a -j` on the Mac should read 1.

2. athena and apollo do not need a newer Bob for the pilot. The note queue's owner check (check_owner) runs only on the enrolled machine that writes the notes, and `bob vault-sync status` names the Mac (kellys-macbook-pro-local) as that machine. Changes queued by athena and apollo carry hostnames that equal their row names. Both installed Bobs (athena 1e4e7f7, apollo 405e773) read the final config with the mac row: current_host is still athena / apollo and there are no warnings. The one difference is cosmetic: until athena has the hosts commit (0f6507867), `bob gkeep sync` there labels a Keep note whose agent ran on the Mac with kellys-macbook-pro-local instead of mac.

3. Bryan's trial agent on the Mac (1k, claude/opus) finished in 32 seconds, so the Claude sign-in works there.

## Dependencies

- **Depends on:** [sase-254.1.2](sase-254.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-254.1.3](sase-254.1.3.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-254.1.4](sase-254.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-254.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.5/README.md) | [sase-254.1.5](sase-254.1.5.md) | 0 |
