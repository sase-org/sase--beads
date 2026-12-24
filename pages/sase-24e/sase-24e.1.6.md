# Bead: sase-24e.1.6 — Settings row in bob-cli

[Bead Pages](../README.md) / [sase-24e.1](sase-24e.1.md) / sase-24e.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.6` · **Size:** medium
**Created:** 2026-12-23 21:52:34 EST · **Closed:** 2026-12-24 04:38:55 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

## Description

settings-row: add the agent_instructions setting to the area and project contract with validation, quoted writes, a length warning, help and editor coverage.

## Notes

[2026-12-24T09:38:30Z · sase-24e.1.6] This phase also fixed two follow-ups that earlier phases proposed, so they need no task bead: the planner bug in sase-24e.1.4 note 1 (replacing a block list with other YAML) and the column-zero list bug in sase-24e.1.2 note 1 ("- name: a" read as a root key). The Agent instructions row could not save over, or repair, such lists without them. Golden cases are in tests/fixtures/props/cases.json.

[2026-12-24T09:38:43Z · sase-24e.1.6] For bridge-surfaces and the land agent: unreadable values show on the row as severity error, code agent_instructions_<not_text|multiline|comment_dropped|unreadable>, message "agent_instructions cannot be read: <why>", where <why> is the same diagnostic message the bridge refusal uses. The length warning is agent_instructions_long, over 1,000 characters summed over one note's items. The installed bob on each machine must be updated before the row appears; the plugin already in the vault on apollo (1.208.0) accepts it.

[2026-12-24T09:38:55Z · sase-24e.1.6] Agent instructions is the last settings row on area and project notes, validated by the bob-read module. setting.set writes a block list with every item in double quotes; blank-only values remove the key; every write route except undo (prop.restore) refuses unreadable values with the reason; over 1,000 characters warns. Verified on origin/master d7ea36970: sase tool run check passed (run c3e64bec79b8f8462994dfd0ea7e6eaf: fmt, clippy, every test) and just docs-check passed. Before landing, confirmed card-plugin is on bob-plugins main and the vault copy on apollo is byte-identical; that deployed plugin accepted this bob's real reports for an area and a project, opened the list for good values and refused it with bob's message for unreadable ones. Not run: real Obsidian. The bob-cli commit lands through this turn's final declaration.

## Dependencies

- **Depends on:** [sase-24e.1.3](sase-24e.1.3.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [sase-24e.1.4](sase-24e.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.6/README.md) | [sase-24e.1.6](sase-24e.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24e.1.6][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.6/README.md

<!-- sase:referenced-by:end -->
