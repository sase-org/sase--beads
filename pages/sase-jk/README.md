# Bead: sase-jk — xprompt LSP ignores canonical skill sources, so sase/skills/\*.md gets no assistance and never invalidates the catalog

[Bead Pages](../README.md) / sase-jk

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xr](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.xr/README.md) · **Size:** small
**Created:** 2026-08-11 06:21:00 EDT · **Closed:** 2026-08-12 08:03:25 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-hf.1][1] | closed phase that added is_memory_note_path to the same two LSP predicates for memory roots; it is the direct template for this fix. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-hf/sase-hf.1.md

<!-- sase:links:end -->

## Description

In sase-core crates/sase_xprompt_lsp/src/server.rs, markdown_uri_eligible (line 2784) matches only the 'xprompts' | '.xprompts' | 'default_xprompts' path components plus is_memory_note_path, and should_invalidate_for_uri has the same shape; neither knows about the canonical skills root. Verified on sase-core master today: the only 'skills' occurrence in that file is an unrelated generated_skills.md path at line 4275. IMPACT: opening or editing a sase/skills/<name>.md source in an LSP-backed editor yields no completion, hover, or diagnostics, and saving one does not refresh the xprompt catalog, so a newly added or renamed skill stays invisible until the editor restarts. CAUSE: epic sase-hb ('Canonical xprompt skill directories and namespaced invocation') phase sase-hb.1 defined the canonical skills/ layout and its editor contract but never extended either LSP predicate to cover skill roots -- exactly the gap epic sase-hf.1 later had to close for memory roots. That epic was closed 2026-08-11 with this recorded as unresolved residue. SCOPE: add a skills-root predicate to both markdown_uri_eligible and should_invalidate_for_uri mirroring is_memory_note_path, with LSP tests covering a canonical skills source.

## Notes

[2026-08-11T10:23:00Z · xr] RELATED: sase-hf.1 — closed phase that added is_memory_note_path to the same two LSP predicates for memory roots; it is the direct template for this fix.

[2026-08-12T12:03:25Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): confirmed still live -- in the linked sase-core checkout at master, crates/sase_xprompt_lsp/src/server.rs markdown_uri_eligible (line 2756) matches only xprompts/.xprompts/default_xprompts plus is_memory_note_path, and the file's only 'skills' occurrence is the unrelated generated_skills.md path at line 4246. Editing a sase/skills/*.md source still gets no LSP assistance and does not invalidate the catalog. Deprioritized against the seven because the workaround (restart the editor) is cheap and the gap does not block any agent or gate. Reopen with a +1 when skill authoring actually gets painful.

[2026-08-25T21:59:11Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-hf.1

## Lineage

```mermaid
flowchart TD
    n0["sase-jk: xprompt LSP ignores canonical skill sources, so sase/skills/*.md gets no assistance and never invalidates the catalog [closed]"]
```
