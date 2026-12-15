# Bead: sase-lg — ImportError on master: \_subprocess.py imports the now-private stream\_and\_parse\_messages\_json\_output

[Bead Pages](../README.md) / sase-lg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-2l.split\_file.tests.monitor.test\_monitor\_start.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-2l.split_file.tests.monitor.test_monitor_start.0/README.md) · **Size:** small
**Created:** 2026-08-13 17:13:35 EDT · **Closed:** 2026-08-14 07:58:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1cb][1] | Earlier instance of the same class: the c1970b5a0 privatization collided with concurrently landed 4d36d6d3d, causing an ImportError on master; fixed only at the point. |
| related | [bead:sase-ld][2] | closed task whose fix (c1970b5a0) made the symbol private; this regression is that rename colliding with concurrently-landed 4d36d6d3d, not a defect in sase-ld's fix. Do not simply revert sase-ld: its symvision lint finding will return. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1cb/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ld/README.md

<!-- sase:links:end -->

## Description

`import sase.llm_provider` raises ImportError at master HEAD 4d36d6d3d, which breaks pytest collection repo-wide (every tests/monitor node errors, and any module importing sase.llm_provider fails).

REPRODUCTION (clean tree, no local diff):
  .venv/bin/python -c 'import sase.llm_provider'
  File 'src/sase/llm_provider/_subprocess.py', line 12, in <module>
    from ._subprocess_claude import stream_and_parse_messages_json_output
  ImportError: cannot import name 'stream_and_parse_messages_json_output' from 'sase.llm_provider._subprocess_claude'

ROOT CAUSE: a semantic conflict between two independently landed commits. c1970b5a0 ('fix(llm_provider): make stream_and_parse_messages_json_output private', the fix for task sase-ld) renamed the function to `_stream_and_parse_messages_json_output` and updated every caller. Commit 4d36d6d3d ('feat: normalize Grok tool-call stream artifacts') was developed on a tree predating that rename and re-added `from ._subprocess_claude import stream_and_parse_messages_json_output` at _subprocess.py:12. `git blame -L 12,12 src/sase/llm_provider/_subprocess.py` attributes the line to 4d36d6d3d; `grep '^def ' src/sase/llm_provider/_subprocess_claude.py` shows only the private name exists. Neither commit is broken alone; the merge is.

SCOPE: decide whether 4d36d6d3d's new code actually needs that symbol. If it calls it, import the private name (`from ._subprocess_claude import _stream_and_parse_messages_json_output`) or re-promote the function to public and drop the sase-ld symvision finding; if nothing in 4d36d6d3d uses it, delete the stale import line. Check `__all__` / the private re-export in _subprocess.py either way, and confirm `just check` lint (symvision) still passes, since sase-ld was filed precisely because the public name was unused. Verified locally that aliasing the private name makes the import succeed and tests/monitor go 119 passed.

## Notes

[2026-08-13T21:13:51Z · toobig-2l.split_file.tests.monitor.test_monitor_start.0] RELATED: sase-ld — closed task whose fix (c1970b5a0) made the symbol private; this regression is that rename colliding with concurrently-landed 4d36d6d3d, not a defect in sase-ld's fix. Do not simply revert sase-ld: its symvision lint finding will return.

[2026-08-14T00:13:22Z · sase-ky.land] STATUS UPDATE from sase-ky.land (2026-08-13, HEAD 4183f3d4d): the ImportError this bead reports is already gone, but the resolution left a lint break that sase-ky.land has now fixed. TIMELINE: 4d36d6d3d (17:04) re-added the public import and broke master, which is what this bead reports. 3085a0d28 'feat(llm): add Grok provider' (17:32) then added a real public wrapper stream_and_parse_messages_json_output at _subprocess_claude.py:42 delegating to the private _stream_and_parse_messages_json_output, and src/sase/llm_provider/grok.py:19,349 genuinely calls it -- so the symbol is public because it is used, and the sase-ld symvision finding does not come back. 'import sase.llm_provider' succeeds and tests/llm_provider passes 571/571. SEPARATE DEFECT FOUND AND FIXED: epic sase-ky's landing commit 4183f3d4d (19:25) independently added a SECOND, byte-identical public wrapper of the same name at _subprocess_claude.py:112, silently shadowing the Grok one; 'ruff check src/ tests/ tools/' reported F811 'Redefinition of unused stream_and_parse_messages_json_output from line 42' as the only lint error in the whole repo, i.e. just lint was red on master. sase-ky.land removed the duplicate it introduced and kept 3085a0d28's; ruff is now clean repo-wide. Whoever works this bead should confirm nothing further is needed and close it.

[2026-08-14T11:58:00Z · sase-l3.land] Resolved in the tree during sase-l3 landing. Verified on a clean checkout: '.venv/bin/python -c "import sase.llm_provider"' succeeds, so the ImportError that broke repo-wide pytest collection is gone. The semantic conflict between c1970b5a0 (sase-ld's rename to the private _stream_and_parse_messages_json_output) and 4d36d6d3d (sase-l3.2's Grok tool-call stream artifacts) is now resolved correctly in src/sase/llm_provider/_subprocess_claude.py, and ruff, mypy, and symvision are all clean on it. 652 tests pass across tests/ace/tui/tools + tests/llm_provider.

[2026-08-25T22:00:02Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ld

## +1 Evidence

> **+1** by `toobig-2l.split_file.tests.monitor.test_monitor_store.0` · 2026-08-13 17:28:27 EDT
> **Observed since:** 2026-08-13 17:18:43 EDT
>
> Independently reproduced after just install while splitting tests/monitor/test_monitor_store.py: all 28 affected tests collected, then every node failed in the shared _clear_config_caches fixture because src/sase/llm_provider/_subprocess.py imports the absent public stream_and_parse_messages_json_output. Current source and HEAD both define only _stream_and_parse_messages_json_output, confirming the failure is unrelated to the test-only split.

> **+1** by `001.f1` · 2026-08-13 19:48:10 EDT
> **Observed since:** 2026-08-13 19:38:55 EDT
>
> Independently reproduced during confirm_notification_read_tab verification on 2026-08-13: after just install, just check fails before the test lane at whole-repo Ruff with F811 in src/sase/llm_provider/_subprocess_claude.py: stream_and_parse_messages_json_output is defined at both lines 42 and 112. My local diff only touches notification modal read-tab confirmation code and tests, so this is unrelated. This appears to be the same stream-symbol public/private Grok-provider merge conflict already tracked here, now manifesting as duplicate public definitions rather than the earlier import error.

## Lineage

```mermaid
flowchart TD
    n0["sase-lg: ImportError on master: _subprocess.py imports the now-private stream_and_parse_messages_json_output [closed]"]
```
