# Bead: sase-25r.1.4 — Give bob-cli the three generic facts this needs

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.4` · **Size:** medium
**Created:** 2026-12-27 12:28:41 EST · **Closed:** 2026-12-27 13:51:21 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

bob: add for_bead fields to agent notes, let the requests list include untagged tasks that own a sase block, and report sase_project on capture targets, all without parsing the block.

## Notes

[2026-12-27T18:51:21Z · sase-25r.1.4] bob-cli has the three generic facts; the sase block stays opaque. (1) Agent notes: sparse for_bead and for_bead_state (working|closed|open), written only with 'bob agents update -O dispatch -F/--for-bead ID -B/--for-bead-state STATE'; empty clears; a changed or cleared ID also clears the state; a state without a for_bead is refused (invalid_value); no timeline entry; both are in list/show JSON, null when unset. (2) 'bob agents requests -s/--sase-blocks' also lists open untagged tasks that own a sase block (mode null, sase_block.state present or invalid; conflicts with -t/-n); the default list is unchanged; agent_requests cache schema 4 -> 5. (3) 'bob capture-targets -f json' rows carry the note's own sase_project, omitted when absent. No answer schema version changed. Verified: sase tool run check passed in bob-cli (fmt, clippy, all tests), just docs-check gates passed, CLI reference regenerated, and a read-only run on the real vault gave the same tagged records with and without -s.

## Dependencies

- **Blocks:** [sase-25r.1.6](sase-25r.1.6.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-25r.1.7](sase-25r.1.7.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-25r.1.8](sase-25r.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.4/README.md) | [sase-25r.1.4](sase-25r.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.3][1] | Check sibling phase status and notes | 1 |
| read-by | [agent:sase-25r.1.4][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-25r.1.7][3] | See sibling phase scope/notes for the cards phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md

<!-- sase:referenced-by:end -->
