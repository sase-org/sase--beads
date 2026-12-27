# Bead: sase-259.1.4 — Let custom gates declare snippets

[Bead Pages](../README.md) / [sase-259.1](sase-259.1.md) / sase-259.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-259.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-259.plan.md) · **Assignee:** `sase-259.1.4` · **Size:** medium
**Created:** 2026-12-26 18:09:54 EST · **Closed:** 2026-12-27 02:11:38 EST
**Plan:** [202612/gate\_copy\_panel.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_copy_panel.md)

## Description

declare: Add a validated presentation.copy to custom gates, show it in the panel and sase gate show, and teach the sase_gate skill to use it.

## Notes

[2026-12-27T07:11:16Z · sase-259.1.4] For the telegram phase: read a gate envelope with sase.notification_gates.gate_copy.declared_gate_copy(envelope), which returns the same QuestionCopyDisplay (items, unavailable) the question path uses. The array-level wrappers are normalize_copy_items and display_copy_items in sase.core.question_copy_facade. An older sase has neither, so import defensively.

[2026-12-27T07:11:31Z · sase-259.1.4] PROPOSED FOLLOW-UP: Split docs/reference/automation/notification-gates.md — it is within a few words of the 6000-word reference cap, so any further addition fails docs-lint. The copy-item, fast-acceptance and recovery sections are the obvious candidates for their own pages.

[2026-12-27T07:11:38Z · sase-259.1.4] Custom gates accept presentation.copy (question limits, errors by position, empty list dropped, other kinds rejected). The y panel lists snippets first, adds a for two or more, and starts on the first uncopied one; sase gate show prints them in text and JSON. Tests cover round-trip parsing, malformed stored entries, the password warning, and that snippets stay out of the notification store and the next agent's prompt. sase tool run check passed on current master (run f376f22e73cde2a82c6ebd47fc9f77ac, full suite). Gate screenshots: one added and inspected, 16 others unchanged. Skill previewed with sase skill init --diff, not deployed.

## Dependencies

- **Depends on:** [sase-259.1.1](sase-259.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-259.1.5](sase-259.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-259.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.4/README.md) | [sase-259.1.4](sase-259.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`43196d3`](https://github.com/sase-org/sase/commit/43196d396a700bf65974ea6919de801edf4d886d) | feat(gate): let custom gates declare text to copy | [sase-259.1.4](sase-259.1.4.md) | 2026-12-27 02:13:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-259.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-259.1.5][2] | See what the snippets phase delivered and noted | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.5/README.md

<!-- sase:referenced-by:end -->
