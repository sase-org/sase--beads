# Bead: sase-254.1.2 — sase update restarts the gateway

[Bead Pages](../README.md) / [sase-254.1](sase-254.1.md) / sase-254.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-254.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-254.plan.md) · **Assignee:** `sase-254.1.2` · **Size:** small
**Created:** 2026-12-26 15:08:00 EST · **Closed:** 2026-12-26 15:47:55 EST
**Plan:** [202612/mac\_bob\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md)

## Description

gateway: make `sase update` restart a running gateway as well as the scheduler, and report it.

## Notes

[2026-12-26T20:47:47Z · sase-254.1.2] PROPOSED FOLLOW-UP: +1 for sase-20b — in a workspace with no sase/repos/linked/sase-bob checkout, `just check` failed lint (symvision) on six pragmas in untouched files (host_completion.py, bead_binding.py, approved_launch.py), each saying sase-bob does not reference the symbol. `sase repo open sase-bob` fixed it with no code change. _lint-symvision passes --external-repo-path for a checkout that nothing ensures exists.

[2026-12-26T20:47:55Z · sase-254.1.2] sase update and sase update --to now restart a running gateway service proc after a changed update, whether or not the scheduler runs. JSON adds gateway_restart next to restart, same shape {attempted,status,message,reason}, schema_version still 4; statuses: restarted, unconfirmed, failed, skipped_not_running, skipped_no_change, skipped_core_bindings. Failures never change the exit code. A gateway that is stopped, disabled or being stopped is left alone. One service status read before the code swap loads everything the restart needs; a subprocess test proves nothing is imported after it. Plugin installs and feature flags still restart only the scheduler. Verified: all just check stages pass on the final tree (3003 scoped tests; the first recorded run 4e4c1385 stopped at symvision because sase-bob was not checked out, and that stage and the later ones were then run in parallel and passed). Not exercised against a live gateway; the pilot phase covers that.

## Dependencies

- **Blocks:** [sase-254.1.5](sase-254.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-254.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.2/README.md) | [sase-254.1.2](sase-254.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`667e4b5`](https://github.com/sase-org/sase/commit/667e4b5f02eafc708878bd69c996169debee9648) | feat(update): restart a running gateway after sase update | [sase-254.1.2](sase-254.1.2.md) | 2026-12-26 15:49:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-254.1.2][1] | Check for changes or notes before closing | 3 |
| read-by | [agent:sase-254.1.3][2] | Sibling gateway phase defines gateway_restart shape | 1 |
| read-by | [agent:sase-254.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.land.md

<!-- sase:referenced-by:end -->
