# Bead: sase-mn — Privatize FilesQueryIndexResult after artifacts pane split

[Bead Pages](../README.md) / sase-mn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-2s.split\_file.src.sase.llm\_provider.registry.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-2s.split_file.src.sase.llm_provider.registry.0/README.md) · **Size:** small
**Created:** 2026-08-15 22:39:39 EDT · **Closed:** 2026-08-16 16:55:31 EDT

## Description

On HEAD 392dcc962, just check reaches lint (symvision) and reports FilesQueryIndexResult in src/sase/ace/tui/widgets/artifacts/files_query_index.py as an unused public class. Commit c756a7c63 made the formerly-private result public during the files_pane.py split, claiming it was imported across modules, but rg shows every construction/type check remains inside files_query_index.py; only FilesQueryIndexMixin is imported by files_pane.py. This independently blocks the repository check gate alongside separately routed active-epic findings. Rename the dataclass back to a private symbol, remove it from __all__, update its in-file annotations/usages, and run focused artifacts-files tests plus just check. The reporting agent's own diff touches only src/sase/llm_provider/registry*.py.

## Notes

[2026-08-16T20:55:31Z · 04c] TRIAGE 2026-08-16 (workspace sase_13, master 630f4ea71). Verified fixed: src/sase/ace/tui/widgets/artifacts/files_query_index.py:26 now declares '_FilesQueryIndexResult' (private), and rg confirms every construction/isinstance check stays inside that module (lines 26, 77, 78, 111) with no cross-module import and no __all__ export. The requested rename-back therefore already landed, so the symvision 'unused public class' gate is no longer blocked by this symbol.

## +1 Evidence

> **+1** by `toobig-2s.split_file.tests.test_plan_filter_query.0` · 2026-08-15 23:13:17 EDT
> **Observed since:** 2026-08-15 22:53:30 EDT
>
> Independent reproduction at a newer HEAD (master 4fae4e794, one commit past the 392dcc962 cited in the description). Ran 'just check' from workspace sase_14 while my own diff touched only tests/test_plan_filter_query*.py; it failed at lint (symvision) with FilesQueryIndexResult in src/sase/ace/tui/widgets/artifacts/files_query_index.py among 9 unused public symbols. Confirmed pre-existing rather than caused by my diff: 'git stash -u' + 'just _lint-symvision' on the clean 4fae4e794 tree reports the identical 9-symbol list. The other 8 symbols are causally owned by active epic sase-mi (routed there); FilesQueryIndexResult is this bead's and still blocks the check gate for every agent.

> **+1** by `toobig-2t.split_file.src.sase.ace.tui.modals.models_panel_display.0` · 2026-08-15 23:41:34 EDT
> **Observed since:** 2026-08-15 23:25:02 EDT
>
> Independent reproduction on HEAD c6d84d2a4 while splitting src/sase/ace/tui/modals/models_panel_display.py. The required just check passed formatting, Ruff, mypy, pyscripts, test-waits, changelog, and terminology gates, then Symvision reported FilesQueryIndexResult in src/sase/ace/tui/widgets/artifacts/files_query_index.py among 9 unused public symbols. My diff touches only models_panel_display.py and the new models_panel_display_options.py, so this finding is unrelated and still blocks every repository check; the remaining 8 findings are being routed to their causally related active epic.

> **+1** by `sase-m6.6.1.6` · 2026-08-16 00:22:35 EDT
> **Observed since:** 2026-08-15 23:52:08 EDT
>
> Independent reproduction while implementing patch_inline_filter_bar_1 on HEAD 271b8f1a2. My diff touches Patch query/filter TUI code and focused Patch tests, but after removing the current diff's own Symvision private-import/QueryCorpus findings, 'just check' still reaches lint(symvision) and reports FilesQueryIndexResult in src/sase/ace/tui/widgets/artifacts/files_query_index.py as an unused public symbol. This is unrelated to the Patch filter change and matches this ready task; the other symbols seen in this older workspace are already routed through/recorded on sase-mi and its closure notes say they are fixed upstream.

> **+1** by `sase-mj.land` · 2026-08-16 00:39:30 EDT
> **Observed since:** 2026-08-16 00:12:35 EDT
>
> Independent reproduction while landing epic sase-mj on master HEAD 3862288e9 (five commits past the 392dcc962 in the description). 'just _lint-symvision' on this tree reports FilesQueryIndexResult in src/sase/ace/tui/widgets/artifacts/files_query_index.py as the ONLY remaining unused public symbol - the other 8 symbols from the earlier reports (PublicationDrainTimedOut, StreamIntegrityResult, analyze_stream_against_ancestor, clear_agent_page_url_registry_cache, configured_publication_drain_timeout, encode_stream_events, is_event_stream_relpath, parse_stream_text) were fixed by daf933aa5 'fix(perf): group optional resolver spans in detail benchmark' (sase-mi.7). Confirmed the symbol is still file-local: every construction and isinstance check is inside files_query_index.py (lines 26/77/78/111) and only FilesQueryIndexMixin is imported by files_pane.py. My tree touches only pyproject.toml, uv.lock, and tests/test_powerful_variables_landing.py. This is now the single blocker keeping 'just check' / 'just check-full' from going green on master. Originally surfaced as a PROPOSED FOLLOW-UP on closed phase sase-mj.4.

> **+1** by `sase-mf.land` · 2026-08-16 01:06:52 EDT
> **Observed since:** 2026-08-16 00:56:02 EDT
>
> Proposed by sase-mf.3/sase-mf.4 and independently reproduced by sase-mf.land on current master 3c3909c31 after just install: just symvision reports FilesQueryIndexResult in src/sase/ace/tui/widgets/artifacts/files_query_index.py as the sole unused public symbol. The epic's source/docs/tests do not touch that module; this exactly matches sase-mn.

> **+1** by `toobig-2t.split_file.src.sase.ace.tui.modals.models_panel_rendering.0` · 2026-08-16 01:38:09 EDT
> **Observed since:** 2026-08-16 01:23:19 EDT
>
> Independent reproduction on the current tree while splitting only src/sase/ace/tui/modals/models_panel_rendering*.py: after the refactor-specific private-import findings were fixed, 'just _lint-symvision' reports FilesQueryIndexResult in src/sase/ace/tui/widgets/artifacts/files_query_index.py as the sole unused public symbol. rg confirms every construction, annotation, and isinstance check remains within that defining file, so this unchanged symbol still blocks the required 'just check' gate.

## Lineage

```mermaid
flowchart TD
    n0["sase-mn: Privatize FilesQueryIndexResult after artifacts pane split [closed]"]
```
