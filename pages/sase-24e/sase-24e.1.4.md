# Bead: sase-24e.1.4 — Stop agents from writing the property

[Bead Pages](../README.md) / [sase-24e.1](sase-24e.1.md) / sase-24e.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.4` · **Size:** small
**Created:** 2026-12-23 21:52:33 EST · **Closed:** 2026-12-24 02:34:48 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

## Description

bob-guard: refuse agent writes that add, change or remove agent_instructions, in the shared write guard and in `bob props update`, which has no agent guard today.

## Notes

[2026-12-24T07:33:47Z · sase-24e.1.4] PROPOSED FOLLOW-UP: bob props update cannot replace a block list with other YAML — on any key whose value is a block list ("foo:\n  - a"), prop.set with null and prop.set_yaml with "b", "[b]" or a block list are refused for everyone with prop_verify_failed ("operation produced an opaque value" or "YAML does not match the operation"); prop.set with a list, unset, rename and restore work. Pre-existing planner bug in src/native/props/plan.rs, not caused by the agent guard. It matters for settings-row and card-plugin: the YAML stage is where an unreadable agent_instructions list gets repaired.

[2026-12-24T07:34:48Z · sase-24e.1.4] bob-cli's shared agent guard (agent_tags) now refuses a write set that adds, changes or removes agent_instructions in any note, and bob props update calls that guard for dry runs, before the lock, and again under it. Code agent_request_refused, exit 2; the message asks for Bryan and never repeats the text. The comparison lives in agent_instructions::touched_by: it compares the property's own lines and its parsed value, so unreadable values and aliases are covered. Allowed: moving, renaming or archiving a whole note with the value intact, reordering the key with prop.move, and empty values, which say nothing. For settings-row: setting.set goes through the same props update guard, so agents are refused there with no extra work. Verified on origin/master 380623569: sase tool run check passed (run ecd24264028c231454b3bbf83803443f: fmt, clippy, every test) and just docs-check passed. Tests cover prop.set, set_yaml, unset, rename and restore as agent and as human, the vault_rewrite shared writer, and whole-note moves. Docs (agents.md, props.md, records.md) say a direct file edit is covered only by the rule against editing the vault.

## Dependencies

- **Depends on:** [sase-24e.1.2](sase-24e.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-24e.1.6](sase-24e.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.4/README.md) | [sase-24e.1.4](sase-24e.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24e.1.4][1] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-24e.1.6][2] | Prior phase notes for settings-row | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.6/README.md

<!-- sase:referenced-by:end -->
