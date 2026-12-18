# Bead: sase-206 — tools/docs\_changed crashes with UnicodeDecodeError on binary files under src/

[Bead Pages](../README.md) / sase-206

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o8.f0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1o8.f0/README.md) · **Size:** small
**Created:** 2026-12-18 09:00:32 EST

## Description

\## Bug

- **Location:** `tools/docs_changed:_contains_sase_url (lines 47-61)`

On master (daba74c645), call _contains_sase_url('src/sase/memory/assets/memory-directory-map.png') (or run tools/docs_changed in any dirty tree/branch modifying a binary file under src/, as happened in monitor 1md1fmcjdzfg): python3 -c 'import importlib.machinery, importlib.util; loader = importlib.machinery.SourceFileLoader("docs_changed", "tools/docs_changed"); spec = importlib.util.spec_from_loader(loader.name, loader); mod = importlib.util.module_from_spec(spec); loader.exec_module(mod); mod._contains_sase_url("src/sase/memory/assets/memory-directory-map.png")'. Lines 50-54 catch UnicodeDecodeError for the working-tree read, but lines 55-60 run git show HEAD:<path> with text=True and no UnicodeDecodeError handling, raising UnicodeDecodeError: 'utf-8' codec can't decode byte 0x89 in position 0.

In Justfile:1051-1056, docs_scope="$(tools/docs_changed)" captures empty stdout when tools/docs_changed crashes (and prints a traceback to stderr). Any change touching a binary asset under src/ (such as a directory-map PNG) alongside docs/ or sase.sh URL changes can silently skip 'just docs-check' whenever set iteration visits the binary path first. Fix: read bytes or decode with UTF-8/errors handling (or catch UnicodeDecodeError around git show HEAD:<path>) and add a regression test.

## Lineage

```mermaid
flowchart TD
    n0["sase-206: tools/docs_changed crashes with UnicodeDecodeError on binary files under src/ [open]"]
```
