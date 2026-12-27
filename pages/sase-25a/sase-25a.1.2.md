# Bead: sase-25a.1.2 — Accept telegram.group in the SASE config schema

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.2` · **Size:** small
**Created:** 2026-12-26 20:51:54 EST · **Closed:** 2026-12-27 01:18:52 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

schema: add the telegram.group shape to the sase config schema, its tests, and the configuration reference.

## Notes

[2026-12-27T06:18:12Z · sase-25a.1.2] PROPOSED FOLLOW-UP: lean-wait import firewall tests still fail on apollo — tests/test_run_agent_lean_wait_contract.py::test_lean_waiter_import_firewall and ::test_ready_marker_leaf_is_stdlib_only fail identically with and without this phase on clean base 5c58809732 (extra item sitecustomize). Already tracked by task bead sase-21k; this is one more occurrence (ToolRun 4db3bfee0724f1b7b31d7b11e4d9d801).

[2026-12-27T06:18:21Z · sase-25a.1.2] PROPOSED FOLLOW-UP: footprint bump microbenchmark flakes under load — tests/footprint/test_tui.py::test_bump_microbench_stays_within_two_microseconds measured 2.092 us against a 2 us limit during the full-lane check in ToolRun 4db3bfee0724f1b7b31d7b11e4d9d801, then passed alone both with this phase and on clean base 5c58809732. Its old bead sase-1q0 is closed; open bead sase-21l tracks the sibling busy-sibling test.

[2026-12-27T06:18:31Z · sase-25a.1.2] PROPOSED FOLLOW-UP: symvision reports six false pragma errors when the linked sase-bob checkout is absent — seen here in ToolRun ad3255f11deb4d29c9559bbf3ef18c64 and cleared by `sase repo open sase-bob`. Same finding as the notes on sase-259.1.1 and sase-254.1.2.

[2026-12-27T06:18:52Z · sase-25a.1.2] Added telegram.group to src/sase/config/sase.schema.json: chat_id, owner_id, default and machines are required, IDs are strings, unknown keys are refused, machine keys match ^[a-z0-9_]+$ and `all` is reserved. No default group was added. Each machine needs bot (no leading @); machine_name and host are optional. Two things the schema cannot check, so the plugin loader must: that default names a listed machine, and that names do not collide. Documented in docs/reference/config/integrations-behavior.md; reference regenerated. Verified: 689 config tests and 79 docs tests pass; the documented example and the plan example validate. sase tool run -k check (4db3bfee0724f1b7b31d7b11e4d9d801): every lint, validation and docs stage passed; test lane 71166 passed, 3 failed. Two of the three fail identically on clean base 5c58809732 (sase-21k); the third is a load-sensitive microbenchmark that passes alone on both trees. See notes 1-2.

## Dependencies

- **Blocks:** [sase-25a.1.7](sase-25a.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.2/README.md) | [sase-25a.1.2](sase-25a.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7b7a1b3`](https://github.com/sase-org/sase/commit/7b7a1b3c285d50fef616dbfdf73d3ceb6088fa9a) | feat(config): accept telegram.group in the config schema | [sase-25a.1.2](sase-25a.1.2.md) | 2026-12-27 01:20:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.2][1] | Check for changes to my bead before closing it | 2 |
| read-by | [agent:sase-25a.1.3][2] | Check sibling phase progress and notes that affect routing | 1 |
| read-by | [agent:sase-25a.1.7][3] | Check earlier/later phase notes for phase switch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
