# Bead: sase-252.1.10 — Prove it with real shutdowns

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.10

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.10` · **Size:** medium
**Created:** 2026-12-26 11:37:13 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

proof: build a disposable virtual machine test that runs sase reboot, a plain reboot and a forced power-off against an agent in every state, and fix what it finds.

## Notes

[2026-12-29T02:43:25Z · sase-252.1.8.1.land] From landing sase-252.1.8.1, for the virtual machine test: also cancel sase reboot, and let it time out, while sudo is asking for the password. No test may run sudo, so this was never tried. sudo asks as root, so our SIGTERM probably fails with PermissionError. helper.close() allows for that, and a late password only starts a program that finds its pipe closed and exits. But the prompt might keep reading the terminal after the command is gone. Check that the terminal works normally afterwards and that nothing reboots. Proposed by sase-252.1.8.1.5 (note 2).

## Dependencies

- **Blocks:** [sase-252.1.11](sase-252.1.11.md) ◐ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.8](sase-252.1.8.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.10/README.md) | [sase-252.1.10](sase-252.1.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md

<!-- sase:referenced-by:end -->
