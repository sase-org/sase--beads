# Bead: sase-24e.1.3 — Card chip and editor row in bob-plugins

[Bead Pages](../README.md) / [sase-24e.1](sase-24e.1.md) / sase-24e.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.3` · **Size:** medium
**Created:** 2026-12-23 21:52:32 EST · **Closed:** 2026-12-23 22:45:58 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

## Description

card-plugin: accept the new settings row whether or not bob sends it, edit it with the list stage, show a quiet card chip, then sync the plugin to the vault.

## Notes

[2026-12-24T03:45:26Z · sase-24e.1.3] For settings-row (sase-24e.1.6): the plugin opens the YAML stage instead of the list when an issue on the agent_instructions row (or a report warning whose key/setting is agent_instructions) has severity "error", or a code that is or ends in not_text, multiline, comment_dropped or unreadable. Give the 1,000-character warning any other code and severity "warning", or the list will not open. The plugin shows the issue message verbatim, shows the row help inside the list stage, and sends setting.clear (never an empty list) when the last item is removed.

[2026-12-24T03:45:36Z · sase-24e.1.3] PROPOSED FOLLOW-UP: Edit an existing item in the Property Editor List stage — today an item can only be removed and re-added at the end, so fixing one word in a long agent instruction means retyping the sentence.

[2026-12-24T03:45:46Z · sase-24e.1.3] PROPOSED FOLLOW-UP: Check the agent_instructions chip and list stage in real Obsidian — apollo has no Obsidian, so the layout was only measured in headless Chromium with the shipped styles.css.

[2026-12-24T03:45:58Z · sase-24e.1.3] bob-ledger-tools 1.208.0 accepts area/project contracts with or without a last agent_instructions row (any other mismatch still fails), edits it on the list stage, opens the YAML stage with bob's message for unreadable values, and shows a last card chip. Verified: 14 new tests; full unit suite 14,297 passed, 0 failed; perf suite 66/66; validate and build:check pass; docs:check passes using the installed bob through BOB_BIN, because its own bob build timed out twice waiting for a compile slot. Installed bob accepts the prop.set_yaml write in a scratch vault. Synced to the vault on apollo with bob plugins sync, no force; deployed files match the build. Not run: real Obsidian (not installed here). The commit to bob-plugins lands through this turn's final declaration.

## Dependencies

- **Blocks:** [sase-24e.1.6](sase-24e.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.3/README.md) | [sase-24e.1.3](sase-24e.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24e.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-24e.1.6][2] | Prior phase notes for settings-row | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.6/README.md

<!-- sase:referenced-by:end -->
