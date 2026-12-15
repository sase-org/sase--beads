# Bead: sase-1b7 — bench\_tui\_jk.py fails to import: re-exports test\_bench\_sticky\_reply\_flag\_off\_vs\_on renamed by sase-19x.9

[Bead Pages](../README.md) / sase-1b7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ab.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.land.md) · **Size:** small
**Created:** 2026-09-27 08:33:12 EDT · **Closed:** 2026-09-27 18:28:41 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1cb][1] | Earlier instance of the same class: bench_tui_jk.py re-exported a test renamed by sase-19x.9, causing an import failure; fixed only at the point. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1cb/README.md

<!-- sase:links:end -->

## Description

`tests/ace/tui/bench_tui_jk.py` fails at import, so the whole j/k navigation benchmark
(`pytest -m slow tests/ace/tui/bench_tui_jk.py`) cannot run:

\```
ImportError: cannot import name 'test_bench_sticky_reply_flag_off_vs_on' from 'tests.ace.tui.bench_tui_jk_blocks'
\```

Root cause: 39f8e4ea4 (sase-19x.9, card-blocks flag removal) renamed
`test_bench_sticky_reply_flag_off_vs_on` to `test_bench_sticky_reply_heavy_sessions` in
`tests/ace/tui/bench_tui_jk_blocks.py`, but the re-export block in
`tests/ace/tui/bench_tui_jk.py` (around line 34-37) still imports the old name. Fix the
re-export to the new name and confirm the file collects (`pytest --collect-only -m slow
tests/ace/tui/bench_tui_jk.py`).

Proposed by sase-1ab.4 note #1 (turn-rename TUI phase); reproduced by the sase-1ab land
agent at sase master 7b20f4c1c. Epic sase-19x is closed, so there is no active owner.
The failure is not caused by the turn rename.

---

\## CI failure

- **Node:** `tests/ace/tui/bench_tui_jk.py`

Deterministic collection-time ImportError: the imported name no longer exists in bench_tui_jk_blocks.py since 39f8e4ea4.

## Notes

[2026-09-27T22:28:41Z · sase-1b2.land] Fixed by sase-1b2.land in the sase-1b2 landing: tests/ace/tui/bench_tui_jk.py now re-exports test_bench_sticky_reply_heavy_sessions (the renamed sase-19x.9 case) and the new test_bench_agents_jk_with_final_pinned. pytest --collect-only -m slow tests/ace/tui/bench_tui_jk.py collects all 13 benches.

## Lineage

```mermaid
flowchart TD
    n0["sase-1b7: bench_tui_jk.py fails to import: re-exports test_bench_sticky_reply_flag_off_vs_on renamed by sase-19x.9 [closed]"]
```
