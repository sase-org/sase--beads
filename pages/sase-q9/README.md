# Bead: sase-q9 — ImportError on master: project\_handler.py imports project\_accent\_map, privatized to \_project\_accent\_map by a3765f857

[Bead Pages](../README.md) / sase-q9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-33.split\_file.tests.test\_vcs\_xprompt\_mru.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-33.split_file.tests.test_vcs_xprompt_mru.0/README.md) · **Size:** small
**Created:** 2026-08-18 17:19:24 EDT · **Closed:** 2026-08-20 14:28:12 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-q5][1] | same symvision unused-public-symbol pass that motivated a3765f857; that bead's description cites the stale sase-pw.8(project_accent_map) --epic-symbol entry whose removal exposed this symbol to the scan. Anyone fixing q5 should not repea... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q5/README.md

<!-- sase:links:end -->

## Description

`import sase.main.project_handler` raises ImportError on master (daa095ec3), so
`just check` fails at `lint (mypy)` and any code path that imports the project
handler dies at import time.

Commit a3765f857 ("fix(lint): drop stale symvision epic-symbol entry and privatize
project_accent_map") renamed `project_accent_map` to `_project_accent_map` in
`src/sase/ace/tui/project_styles.py` on the stated grounds that it "has no non-test
caller outside its own file". That premise is wrong: `src/sase/main/project_handler.py`
imports it at line 16 and calls it at line 599. That commit changed only
`src/sase/ace/tui/project_styles.py` and `tests/ace/tui/test_project_styles.py`, so the
caller was left pointing at a name that no longer exists.

Found while splitting `tests/test_vcs_xprompt_mru.py` into per-concern modules
(tests-only diff); reproduced with all local changes limited to `tests/`.

Repro on master daa095ec3 in workspace sase_13:

    just install
    .venv/bin/python -c "import sase.main.project_handler"
    # ImportError: cannot import name 'project_accent_map' from
    # 'sase.ace.tui.project_styles' (src/sase/ace/tui/project_styles.py)

    just check
    # .venv/bin/mypy
    # src/sase/main/project_handler.py:16: error: Module
    #   "sase.ace.tui.project_styles" has no attribute "project_accent_map";
    #   maybe "_project_accent_map", "project_accent", or
    #   "_project_accent_map_cached"?  [attr-defined]
    # Found 1 error in 1 file (checked 3469 source files)
    # error: recipe `_lint-mypy` failed

Likely fix: `project_accent_map` does have a real external caller, so restore the public
name (and its `__all__`/test references) rather than re-privatizing; symvision's
unused-public-symbol rule should not have fired for it in the first place. Whoever works
this should double-check why the symvision scan did not see the `project_handler.py`
caller, since a wrong "no external caller" verdict is the underlying hazard.

---

\## Bug

- **Location:** `src/sase/main/project_handler.py:16 (import), :599 (call site); src/sase/ace/tui/project_styles.py:70 (_project_accent_map)`

just install && .venv/bin/python -c "import sase.main.project_handler" on master daa095ec3 -> ImportError: cannot import name 'project_accent_map' from 'sase.ace.tui.project_styles'; just check -> lint (mypy) fails with src/sase/main/project_handler.py:16: error: Module "sase.ace.tui.project_styles" has no attribute "project_accent_map" [attr-defined]

Every agent's just check goes red at the mypy gate on master, and sase.main.project_handler is unimportable at runtime, so any CLI path that touches the project handler raises ImportError.

## Notes

[2026-08-18T21:19:55Z · toobig-33.split_file.tests.test_vcs_xprompt_mru.0] RELATED: sase-q5 — same symvision unused-public-symbol pass that motivated a3765f857; that bead's description cites the stale sase-pw.8(project_accent_map) --epic-symbol entry whose removal exposed this symbol to the scan. Anyone fixing q5 should not repeat the privatize-without-checking-callers move that produced this ImportError.

[2026-08-18T21:20:11Z · toobig-33.split_file.tests.test_vcs_xprompt_mru.0] RELATED: sase-lg (closed) — identical failure shape: a symvision-driven privatization (stream_and_parse_messages_json_output) left an in-tree importer behind and broke master with an ImportError. Its fix is the precedent for this one.

[2026-08-20T18:28:12Z · 08u] Verified on clean master b7bdd3185 that import sase.main.project_handler succeeds. Commit 8437cfd9c (fix(project): restore sase project CLI after accent-map privatization) removed the broken project_accent_map dependency, and the later project_handler split preserves the repaired import surface. The reported ImportError and mypy-visible missing symbol no longer exist.

[2026-08-25T22:04:16Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-q5

## Lineage

```mermaid
flowchart TD
    n0["sase-q9: ImportError on master: project_handler.py imports project_accent_map, privatized to _project_accent_map by a3765f857 [closed]"]
```
