# Bead: sase-pf — docs/xprompt.md's bundled-skills table omits sase\_monitor and sase\_new\_task, two of the most-invoked bundled skills

[Bead Pages](../README.md) / sase-pf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-p8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p8.land/README.md) · **Size:** small
**Created:** 2026-08-17 23:30:18 EDT · **Closed:** 2026-08-24 13:27:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-m3][1] | also a docs-drift bead touching docs/xprompt.md among other files; check for overlap before editing. |
| related | [bead:sase-sj][2] | sase-pf is earlier docs/xprompt.md bundled-skills table drift; this CI bead is leftover sase_hg_commit rows after the skill source was deleted |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-m3/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sj/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-p8.5 (epic sase-p8, 'sase pipe'), routed here by that epic's land agent. NOT caused by that epic: sase-p8.5 added the sase_pipe row to this table and noticed the two pre-existing gaps while doing so.

WHAT IS WRONG: the bundled-skills table in docs/xprompt.md (around line 1172, the '| ... | ... |' table that begins with sase_agents_status) lists 17 of the 19 bundled skill sources under src/sase/xprompts/skills/. Missing rows: sase_monitor and sase_new_task. Verified by diffing the table's first column against 'ls src/sase/xprompts/skills/' — every other source has a row, including the sase_pipe row just added.

WHY IT MATTERS MORE THAN A TYPICAL DOC GAP: these are not obscure skills. sase_monitor is the mandated replacement for provider-native background execution, and sase_new_task is mandatory before creating any task bead — both are named as required workflow steps in the project's own agent instructions. A reader consulting the canonical table of bundled skills to learn what exists will not find either one. docs/xprompt.md itself references '/sase_new_task' in prose twice (the #bd/land_epic and epic-worker rows near lines 1267 and 1301) without the table entry that would explain it.

SCOPE: add the two rows in alphabetical position with one-line descriptions matching each source's frontmatter description, in the style of the surrounding rows. While there, consider whether the table should be generated from the skill sources instead of hand-maintained — it has now drifted at least three times, and a test comparable to tests/main/test_init_skills_sources.py's enumeration could pin it.

## Notes

[2026-08-18T03:32:20Z · sase-p8.land] RELATED: sase-m3 — also a docs-drift bead touching docs/xprompt.md among other files; check for overlap before editing.

[2026-08-25T22:03:38Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-m3

## Lineage

```mermaid
flowchart TD
    n0["sase-pf: docs/xprompt.md's bundled-skills table omits sase_monitor and sase_new_task, two of the most-invoked bundled skills [closed]"]
```
