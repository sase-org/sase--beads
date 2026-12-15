# Bead: sase-vy — test\_bare\_init\_yes\_repairs\_unreferenced\_long\_memory expects pre-sase-vk section 3

[Bead Pages](../README.md) / sase-vy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0gd--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0gd.md) · **Size:** small
**Created:** 2026-08-30 12:01:54 EDT · **Closed:** 2026-09-06 15:11:57 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-vk][1] | stale test assertion after memory-webs section numbering |
| related | [bead:sase-vv][2] | adjacent generated-AGENTS.md heading drift, different surface |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vk/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vv/README.md

<!-- sase:links:end -->

## Description

`tests/main/test_init_onboarding_memory.py::test_bare_init_yes_repairs_unreferenced_long_memory` fails in isolation on a tree that does not touch memory generation.

It asserts `## 3. Reference Memory` (and `### 3.1 \`sase/memory/cli_rules.md\``) in the AGENTS.md produced by `sase init memory`. After epic sase-vk, generated agent instructions number sections as:

1. Core Memory
2. Reference Memory
3. Memory Webs

so Reference Memory is section 2. Live `AGENTS.md` in this repo matches that numbering. The test was not updated when memory webs moved into their own section.

Not caused by `plan:202608/gate_shell_handoff_status_bucket.md` (TUI/gate-shell bucket projection only).

---

\## CI failure

- **Node:** `tests/main/test_init_onboarding_memory.py::test_bare_init_yes_repairs_unreferenced_long_memory`

Failed twice on this tree: once as part of an escalated `just check` full-suite lane, then again as a serial isolated pytest run (0.40s call). Same assertion both times. The produced AGENTS.md uses the post-sase-vk section order; the test still expects the pre-sase-vk `## 3. Reference Memory` heading.

## Notes

[2026-08-30T16:25:31Z · 0gd--1] check-full on 0gd--mon (just check-full, 38216 passed / 6 failed) reproduced the same pre-sase-vk section-3 heading drift on four more init-memory tests, all asserting ### 3.1 long-note headings in generated AGENTS.md:

- tests/main/test_init_memory_managed_agents_descriptions.py::test_init_memory_managed_agents_renders_block_long_memory_descriptions
- tests/main/test_init_memory_managed_agents_descriptions.py::test_init_memory_allows_fenced_hash_in_long_memory_description
- tests/main/test_init_memory_managed_agents_frontmatter.py::test_tier2_section_heading_keeps_top_level_long_note_reachable
- tests/main/test_init_memory_plan.py::test_memory_plan_missing_tree_reports_create_actions_without_writing

Same root cause as the onboarding node already on this bead. Not caused by plan:202608/gate_shell_handoff_status_bucket.md (TUI/gate-shell bucket projection only). The sixth check-full failure is the unrelated sase-vl wait-prose flake.

## Lineage

```mermaid
flowchart TD
    n0["sase-vy: test_bare_init_yes_repairs_unreferenced_long_memory expects pre-sase-vk section 3 [closed]"]
```
