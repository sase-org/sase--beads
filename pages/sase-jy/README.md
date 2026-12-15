# Bead: sase-jy — Memory notes xprompts.md and glossary.md still document the removed %name/%n and %tribe/%t directives

[Bead Pages](../README.md) / sase-jy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.yi](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.yi/README.md) · **Assignee:** `sase-jy` · **Size:** small
**Created:** 2026-08-12 10:37:02 EDT · **Closed:** 2026-08-13 07:25:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j1][1] | same genre (a SASE instruction surface left describing guidance that was since deleted or renamed), different surface and root cause: sase-j1 was the /sase_plan skill's size classification, this is the directive vocabulary in two memory... |
| related | [bead:sase-rz][2] | Prior xprompts-memory directive repair in the same table; different directive and root cause. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-rz/README.md

<!-- sase:links:end -->

## Description

Discovered on 2026-08-12 while planning a chop change that needed to name a launched agent from a prompt. The Directives table in sase/memory/xprompts.md lists '%name:<n>' (alias %n) as the agent-name directive and '%tribe:<name>' (alias %t) as the tribe directive, and the 'Agent Tribe' entry in sase/memory/glossary.md likewise says tribes are assigned with '%tribe:<name>' (alias %t). Both directives were removed from SASE and now fail closed.

ROOT CAUSE: src/sase/xprompt/_directive_types.py lists 'name' and 'tribe' in _DEPRECATED_DIRECTIVE_MESSAGES, and _DIRECTIVE_ALIASES still maps 'n' -> 'name' and 't' -> 'tribe', so the short spellings resolve to the deprecated canonical names. _directive_collect.py raises DirectiveError for any deprecated directive. The memory notes were never updated when the directives were retired.

REPRODUCTION (this workspace, master 56d6bd772):
  .venv/bin/python -c "from sase.xprompt._directive_extract import extract_prompt_directives as e; e('%n:foo.@ x', process_references=lambda s: s)"
    -> DirectiveError: The '%name'/'%n' directive has been renamed; use %id/%i, and %id(<id>, clan=<clan>) to join a clan.
  Same call with '%t:mytribe x'
    -> DirectiveError: The '%tribe'/'%t' directive has been removed; use %id(tribe=<tribe>) or the #tribe xprompt for an auto-named agent, %id(<id>, tribe=<tribe>) for an explicitly named agent, or %clan(<clan>, tribe=<tribe>) for a clan.
  '%i:ci_fix.sase.@ x' parses fine and yields name='ci_fix.sase.@'.

IMPACT: any agent that follows these notes when authoring a prompt writes a directive that raises DirectiveError at launch. The notes are Tier 2 (xprompts.md) and Tier 1 always-loaded (glossary.md), so the wrong spelling is in front of every agent working on prompts or agent naming.

SCOPE: update the Directives table in sase/memory/xprompts.md to '%id:<n>' / alias '%i' and to drop the removed %tribe row in favor of the '%id(tribe=<tribe>)' / '#tribe:<tribe>' / '%clan(<clan>, tribe=<tribe>)' forms; update the 'Agent Tribe' glossary entry the same way; check the rest of both notes for other uses of the retired spellings. Memory-file edits require the user's explicit permission, which launching this task supplies; finish by running 'sase memory init' to regenerate AGENTS.md, the provider instruction shims, and the memory README, as the repo instructions require.

## Notes

[2026-08-12T14:37:27Z · yi] RELATED: sase-j1 — same genre (a SASE instruction surface left describing guidance that was since deleted or renamed), different surface and root cause: sase-j1 was the /sase_plan skill's size classification, this is the directive vocabulary in two memory notes.

[2026-08-13T11:25:16Z · z1] Updated the canonical xprompt memory and generated glossary source to replace retired %name/%n and %tribe/%t guidance with %id/%i, %id(..., tribe=...), #tribe, and %clan(..., tribe=...) forms; also corrected the stale Agent Family %n occurrence. Ran sase memory init --no-commit and verified sase memory init --check reports no drift, final audited reads contain all current forms and no retired spellings, git diff --check passes, and 37 focused glossary/directive tests pass. just check passed formatting, keep-sorted, Ruff, mypy, pyscripts, test-waits, and changelog before the unrelated known terminology-audit defect tracked by sase-kq; independently corroborated sase-kq from this bead.

[2026-08-25T21:59:24Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j1

## +1 Evidence

> **+1** by `yr` · 2026-08-12 13:12:31 EDT
> **Observed since:** 2026-08-12 12:59:39 EDT
>
> Independent hit on 2026-08-12 while planning the #sase/reads clan fix (sase/xprompts/reads.md). Read sase/memory/xprompts.md through sase memory read for directive rules and had to re-derive the whole table from src/sase/xprompt/_directive_types.py, because the note's Directives table is wrong in a third way the bead does not yet record: besides the removed %name/%n and %tribe/%t rows, the table has NO %id/%i row at all, so an agent that follows the note has no correct agent-name spelling to copy. Verified live in this workspace: _KNOWN_DIRECTIVES == {auto, clan, effort, hide, model, id, repeat, wait} and _DIRECTIVE_ALIASES maps i->id, while name/tribe sit in _DEPRECATED_DIRECTIVE_MESSAGES. Adjacent impact worth noting for the fix: an unknown-but-not-deprecated spelling fails silently rather than loudly -- extract_prompt_directives('%id:reads.1.agy\\n%model:claude/opus\\n%g:read\\nFind me articles.') returns cleaned text that still starts with the literal '%g:read' line, which is exactly how four stale %g:read lines have been leaking into every #sase/reads agent prompt. So stale directive vocabulary in the notes produces prompts that either raise DirectiveError (%n, %t) or silently ship junk text to the model (%g).

## Lineage

```mermaid
flowchart TD
    n0["sase-jy: Memory notes xprompts.md and glossary.md still document the removed %name/%n and %tribe/%t directives [closed]"]
```
