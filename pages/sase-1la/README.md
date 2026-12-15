# Bead: sase-1la — docs/macros.md Discovery Order table names legacy .macros/ dirs the resolver never reads (rename over-replaced .xprompts/)

[Bead Pages](../README.md) / sase-1la

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.1f.cld` · **Size:** small
**Created:** 2026-10-15 09:35:29 EDT

## Description

The "Discovery Order" table in `docs/macros.md` (section `## Discovery Order`, priorities 2, 3, 5, 6, 8) names legacy macro directories that the resolver never reads: `<project>/.macros/`, `<project>/macros/`, `~/.macros/`, `~/macros/`, `~/.config/sase/macros/{project}/`.

The Rust-owned resolver (`sase.content_layout.resolve_macro_file_sources(project='sase')`, which its docstring calls "the Rust-owned first-wins order") returns:

1. canonical `<project>/sase/macros`, `~/sase/macros`, `~/sase/macros/<project>`
2. legacy `<project>/sase/xprompts`, `<project>/.xprompts`, `<project>/xprompts`, `~/sase/xprompts`, `~/.xprompts`, `~/xprompts`, `~/sase/xprompts/<project>`, `~/.config/sase/xprompts/<project>`

Root cause: `git log -S'`<project>/.macros/`' -- docs/macros.md docs/xprompt.md` points to `fe53ae4fc4` ("feat(docs-memory): rename xprompt concept to macro across docs, memory, and skills", 2026-10-03). The bulk rename rewrote the legacy `xprompts` directory names to `macros` even though the legacy directory names did not change.

Related drift: the "Discovery, first wins" bullet in `sase/memory/macros.md` uses the correct legacy names, but omits `sase/xprompts` and `~/sase/xprompts`. It also places the legacy project directories before canonical home `~/sase/macros`, while the resolver returns all canonical sources first. Changing that note needs authorization through `/sase_memory_write`.

The table's ordering also interleaves legacy and canonical rows in the same way. I did not trace ranking end to end through every loader (`get_macro_search_paths` and the rank map in `src/sase/macro/loader_sources.py`), so verify the actual first-wins rank before rewriting the order column. A durable fix would generate this table from the content-layout contract, like `tools/render_model_docs` does for `docs/llms.md`.

Found while researching memory-versus-docs duplication. See research report `research:202610/docs_as_first_class_memory__cld.md`, finding F2.

---

\## Bug

- **Location:** `docs/macros.md#discovery-order (priorities 2,3,5,6,8); sase/memory/macros.md Discovery bullet`

From a sase checkout: `.venv/bin/python -c "from sase.content_layout import resolve_macro_file_sources as r; [print(s.role, s.path) for s in r(project='sase')]"`, then compare the output with the `## Discovery Order` table in `docs/macros.md`. No `.macros`/`macros` legacy path appears in the resolver output, and every legacy path it returns is an `xprompts` directory.


Users migrating old `.xprompts/` or `xprompts/` directories are told to look for directories that do not exist. Agents that consult the public docs, which they grep often, learn the wrong legacy paths and the wrong precedence. Both hand-maintained copies of this fact (docs and memory) are wrong in different ways.

## Notes

[2026-10-17T02:58:57Z · sase-1le.land] Partial fix verified by the sase-1le land agent at master 3e950ebdbd. The docs half is fixed by phase sase-1le.18 (b94cffe0d3): docs/reference/macros/discovery-order.md is generated from the Rust content-layout contract by tools/render_keymap_macro_reference. It lists canonical sources first and then only xprompts legacy paths, and no docs page names the wrong .macros/ or macros/ legacy directories any more. docs-gen-check catches drift. The memory half is still open: the 'Discovery, first wins' bullet in sase/memory/macros.md interleaves legacy before canonical home paths and omits <project>/sase/xprompts and ~/sase/xprompts. sase-1le's memory decision covered only macros.md's docs/ path pointers, so the land agent left this bullet unedited. The task stays open for the memory fix.

## References

- research:202610/docs\_as\_first\_class\_memory\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1la: docs/macros.md Discovery Order table names legacy .macros/ dirs the resolver never reads (rename over-replaced .xprompts/) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1le.18][1] | Need the linked keymap documentation issue this phase is intended to fix | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.18/README.md

<!-- sase:referenced-by:end -->
