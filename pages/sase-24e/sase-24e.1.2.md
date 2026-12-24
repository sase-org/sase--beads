# Bead: sase-24e.1.2 — Read and report agent\_instructions in bob-cli

[Bead Pages](../README.md) / [sase-24e.1](sase-24e.1.md) / sase-24e.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.2` · **Size:** medium
**Created:** 2026-12-23 21:52:31 EST · **Closed:** 2026-12-24 00:26:39 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

## Description

bob-read: parse and validate the property, report it on each parent_chain entry with resolved links, show it in `bob agents requests -t`, and document it.

## Notes

[2026-12-24T05:26:18Z · sase-24e.1.2] PROPOSED FOLLOW-UP: bob-cli PropsDocument misreads list items at column zero as root keys — valid YAML such as "fields:\n- name: a\n- name: b" is reported by `bob props show` as invalid with prop_duplicate_key "- name" and an empty value for the real key, so the property editor refuses the note. Cause: inventory_block_entries in src/native/props/document.rs accepts any column-zero line with a colon, including "- key: value". Pre-existing; agent_instructions.rs works around it by trusting serde_yaml for the value.

[2026-12-24T05:26:28Z · sase-24e.1.2] For bob-guard, bridge-bead and settings-row: src/native/agent_instructions.rs owns the property. PROPERTY is the key name; read(note_text) returns None (says nothing), Present(items), or Invalid(diagnostics with code, line, message). It judges note text only; which notes contribute is decided in src/native/agents/requests/instructions.rs. Diagnostic messages never quote the note and never contain " · ", so the bridge can put them in a refusal row unchanged. Codes: not_text, multiline, comment_dropped, unreadable. root.md never contributes even with a stray type: area. An unclosed frontmatter block makes bob see a plain note, so that case is a warning, not an invalid entry. Links into the agents folder stay as link parts here, unlike in task titles.

[2026-12-24T05:26:39Z · sase-24e.1.2] agent_instructions is parsed, validated and reported on parent_chain (additive, schema_version still 3), with links resolved only for the request's own chain, shown broadest first in bob agents requests -t, and documented. Verified on current origin/master (78cb17087): sase tool run check passed (run 10b6e9b648be148d4adb2701530cbb24: fmt, clippy, every test), just docs-check's gate passed (449 passed, 1 skipped for absent font deps), and the built bob gave the expected text and JSON for a good, an inherited and a cut-short value in a temporary vault. Vault-format.md carries a short entry linking to docs/agents.md because that page is at its 6000-word cap.

## Dependencies

- **Blocks:** [sase-24e.1.4](sase-24e.1.4.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-24e.1.5](sase-24e.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.2/README.md) | [sase-24e.1.2](sase-24e.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24e.1.2][1] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-24e.1.4][2] | See what the earlier phase landed in bob-cli that this one builds on | 1 |
| read-by | [agent:sase-24e.1.5][3] | Contract shipped by the bob-cli phase | 1 |
| read-by | [agent:sase-24e.1.6][4] | Prior phase notes for settings-row | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.6/README.md

<!-- sase:referenced-by:end -->
