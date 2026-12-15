# Bead: sase-j1 — The /sase\_plan skill still classifies plan authoring as large/xlarge work after that guidance was deleted from the sizes memory

[Bead Pages](../README.md) / sase-j1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-il.7.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-il.7.land/README.md) · **Size:** small
**Created:** 2026-08-10 13:52:24 EDT · **Closed:** 2026-08-12 08:04:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jy][1] | same genre (a SASE instruction surface left describing guidance that was since deleted or renamed), different surface and root cause: sase-j1 was the /sase_plan skill's size classification, this is the directive vocabulary in two memory... |
| related | [bead:sase-n0][2] | closed task 'The /sase_plan skill still classifies plan authoring as large/xlarge work after that guidance was deleted from the sizes memory'. Prior instance of consumers drifting from sase/memory/sase_sizes.md content; that task fixed a... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n0/README.md

<!-- sase:links:end -->

## Description

Found by sase-il.7's land agent while integrating changes that landed during epic sase-il.7 (core-owned tale size semantics).

THE INCONSISTENCY: src/sase/xprompts/skills/sase_plan.md step 2 says 'Authoring a tale plan is `large` work; authoring an epic plan is `xlarge` work.' Commit 24dde3775 (tale 202608/drop_plan_authoring_size_paragraph.md) deleted the equivalent paragraph from src/sase/main/init_memory/templates/memory-sase-sizes.template.md and the regenerated sase/memory/sase_sizes.md, because the project owner judged that claim 'not useful, not clear, and not accurate'. That plan explicitly scoped the skill line out ('Do not change it') and asked for it to be reported so the owner could decide whether it deserves its own task bead. This bead is that report.

WHY IT MATTERS: epic sase-il made sase/memory/sase_sizes.md the single source of size truth, and epic sase-il.7 finished that by cutting the size taxonomy out of the sase-core schema descriptions so they only point at the note. The skill is now the last place that carries a size claim the canonical note deliberately does not, and step 1 of that same skill tells the agent to read the note first -- so an agent gets the deleted guidance from the skill immediately after being pointed at the note that dropped it.

SCOPE: this needs the owner's decision at triage, not a mechanical edit. Either delete the sentence (matching the deletion request that motivated 24dde3775) or restate whatever rule is actually wanted -- the sizes note owns size meanings, so a pointer is the only duplication-free option. sase_plan.md is a generated-skill source: after editing it, follow sase/memory/generated_skills.md and redeploy the skill rather than editing a deployed copy.

VERIFY: 'grep -n "large" src/sase/xprompts/skills/sase_plan.md' shows no plan-authoring size classification, the deployed skill matches its source, and 'just check' passes.

## Notes

[2026-08-12T12:04:49Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): confirmed still live at HEAD 62951abcb -- src/sase/xprompts/skills/sase_plan.md:27 still reads 'Authoring a tale plan is `large` work; authoring an epic plan is `xlarge` work', which 24dde3775 deliberately deleted from sase/memory/sase_sizes.md as 'not useful, not clear, and not accurate'. This bead held the seventh slot until sase-it reopened on 2026-08-12 with an owner +1 reproducing a transient Symvision epic-symbol lookup miss that blocks the mandatory 'just check' gate; a gate blocker outranks a guidance inconsistency. The decision this bead needs is still the owner's (delete the sentence, or restate the rule as a pointer at the sizes note), and it stays a one-line edit plus a skill redeploy. Reopen with a +1 the next time an agent sizes plan authoring from the skill instead of the note.

## Lineage

```mermaid
flowchart TD
    n0["sase-j1: The /sase_plan skill still classifies plan authoring as large/xlarge work after that guidance was deleted from the sizes memory [closed]"]
```
