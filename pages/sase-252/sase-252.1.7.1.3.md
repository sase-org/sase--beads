# Bead: sase-252.1.7.1.3 — Decide when a pause can continue

[Bead Pages](../README.md) / [sase-252.1.7.1](sase-252.1.7.1.md) / sase-252.1.7.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.md) · **Assignee:** `sase-252.1.7.1.3` · **Size:** medium
**Created:** 2026-12-27 15:08:31 EST · **Closed:** 2026-12-27 21:12:34 EST
**Plan:** [202612/reboot\_paused\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/reboot_paused_agents.md)

## Description

rules: extend the Rust restart and hijack rules for exact custody, consent, explicit resume, expiry warnings and replay after a crash.

## Notes

[2026-12-28T02:12:34Z · sase-252.1.7.1.3] Verified exact reboot custody and consent, refusal of stale or stopped turns, deferred resume after settlement, expiry warnings, independent resolution, and crash replay across boots. The scan can record agent_pausing, rejudge with judge_restart_hold and use agent_carried for an outstanding row. Both sase tool run check gates passed (sase-core 1f5ea1046beac24e97d76da78208c3a2, sase 1dfe6bd5a7c3a616cb53a77105179247), as did 75 focused Python tests and the simulated shutdown regression. No epic symbols remain on this phase.

## Dependencies

- **Depends on:** [sase-252.1.7.1.1](sase-252.1.7.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-252.1.7.1.4](sase-252.1.7.1.4.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-252.1.7.1.5](sase-252.1.7.1.5.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.7.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.3/README.md) | [sase-252.1.7.1.3](sase-252.1.7.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1b483da`](https://github.com/sase-org/sase-core/commit/1b483da5d7955f3479cf8abeb241b94d7bbeda0a) | feat(machine-restart)!: bind continuation to a verified reboot hold | [sase-252.1.7.1.3](sase-252.1.7.1.3.md) | 2026-12-27 21:14:02 EST |
| sase | [`c2ae808`](https://github.com/sase-org/sase/commit/c2ae808a120f36837be62d2cc97089c5e19f9787) | feat(reboot): expose pause and resume decisions and validate carried turns | [sase-252.1.7.1.3](sase-252.1.7.1.3.md) | 2026-12-27 21:16:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.7.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-252.1.7.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md

<!-- sase:referenced-by:end -->
