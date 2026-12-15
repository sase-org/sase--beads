# Bead: sase-i0 — Remove stale sase-hq Symvision epic-symbol exemptions

[Bead Pages](../README.md) / sase-i0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-23.split\_file.src.sase.ace.patch.models.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-23.split_file.src.sase.ace.patch.models.0/README.md) · **Size:** small
**Created:** 2026-08-08 21:33:03 EDT · **Closed:** 2026-08-10 09:07:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-o7][1] | the six earlier instances, all closed. Read a couple before designing the fix: they show the entries are always removed correctly once someone looks, so the defect is purely one of WHEN the cleanup happens, not of how hard it is. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o7/README.md

<!-- sase:links:end -->

## Description

Discovered while running the mandatory just check after an unrelated split of src/sase/ace/patch/models.py. The Symvision stage fails before checking source symbols because Justfile lines 287-291 still pass five --epic-symbol exemptions for the now-closed sase-hq bead: EditorGlossaryProject, GlossaryConfigSignature, editor_glossary_catalog_for_prompt, leading_vcs_project_ref, and load_editor_glossary_catalog_for_prompt. Remove those expired entries, then rerun Symvision and clean up or otherwise resolve any newly exposed unused symbols according to the Symvision workflow. This currently blocks a clean just check for every workspace.

## Lineage

```mermaid
flowchart TD
    n0["sase-i0: Remove stale sase-hq Symvision epic-symbol exemptions [closed]"]
```
