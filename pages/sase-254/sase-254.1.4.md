# Bead: sase-254.1.4 — Add the Mac to the configuration

[Bead Pages](../README.md) / [sase-254.1](sase-254.1.md) / sase-254.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-254.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-254.plan.md) · **Assignee:** `sase-254.1.4` · **Size:** small
**Created:** 2026-12-26 15:08:01 EST · **Closed:** 2026-12-26 17:42:12 EST
**Plan:** [202612/mac\_bob\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md)

## Description

switch_on: confirm with Bryan that the Mac can run an agent, install the new Bob there, then land the mac row and the Mac's SASE settings in chezmoi.

## Notes

[2026-12-26T22:42:12Z · sase-254.1.4--1] Bryan answered the readiness gate with Ready and left no note about how the Mac felt. Bryan's trial agent there (1k, claude/opus) finished in 32 seconds, so the Claude sign-in works. It reported tight memory: about 59 MB free and 3.2 GB held by the compressor.

Bob on the Mac: `BOB_INSTALL_FROM=ci just install` put in the CI build of 0f6507867 (bob 0.10.0+291.g0f65078). Nothing was compiled there. With the new row, `bob agents requests -f json` on the Mac says current_host is mac, for its real hostname and for kellys-mbp, Kellys-MacBook-Pro.local and kellys-macbook-pro. The previous Bob said kellys-macbook-pro-local with the same config.

chezmoi (commit declared with this turn): the mac row and its comment in home/dot_config/bob/config.yml, and the Mac's settings in home/dot_config/sase/sase_kellys_mbp.yml. approved_launch is left out and modes.research stays on. A scratch merge of sase.yml and the Mac's file gives max_running_agents 1, gateway, dispatch_tick and dispatch_lane on, allow_public, dispatch and live_updates on. All of that repo's checks pass. The config is not applied on any machine yet; that is the pilot's first step.

For the pilot (details in the note on sase-254.1.5): a limit of 2 that Bryan saved in the TUI on the Mac beats max_running_agents: 1 until it is cleared, and athena and apollo do not need a newer Bob.

## Dependencies

- **Depends on:** [sase-254.1.1](sase-254.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-254.1.5](sase-254.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-254.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.4.md) | [sase-254.1.4](sase-254.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@3cc17a1`](https://github.com/bbugyi200/dotfiles/commit/3cc17a1387c81564e64edaf4ba616a3270bfabf3) | feat(bob): let the Mac run tasks tagged @mac | [sase-254.1.4](sase-254.1.4.md) | 2026-12-26 17:42:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-254.1.4--1][1] | Need the phase scope, notes and design file after the readiness gate | 1 |
| read-by | [agent:sase-254.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.land.md

<!-- sase:referenced-by:end -->
