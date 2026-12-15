# Bead: sase-18w — tmux terminal smoke test fails with 'File name too long': TMUX\_TMPDIR under tmp\_path exceeds the Unix socket path limit

[Bead Pages](../README.md) / sase-18w

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18f.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md) · **Size:** small
**Created:** 2026-09-25 00:36:53 EDT · **Closed:** 2026-10-26 13:53:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18v][1] | Both break only under the long agent-workspace pytest basetemp; fix one path-length assumption each |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18v/README.md

<!-- sase:links:end -->

## Description

Socket path length bug in the slow-lane tmux smoke test; see the CI failure body.

---

\## CI failure

- **Node:** `tests/ace/tui/terminal_smoke/test_ace_terminal_smoke.py::test_sase_screenshot_cli_captures_png_with_tmux`

Deterministic in agent workspaces, reproduced by the sase-18f land agent at master ae34dba20:
`.venv/bin/python -m pytest -m 'slow or not slow' tests/ace/tui/terminal_smoke/test_ace_terminal_smoke.py::test_sase_screenshot_cli_captures_png_with_tmux` fails in 2.9s with
`sase screenshot: failed to create 'sase_ace_agents' session: error connecting to /home/bryan/.cache/sase/tmp/agent-tmp/gh_sase-org__sase-ws0-260924_183207/pytest-of-bryan/pytest-4/test_sase_screenshot_cli_captu0/tmux/tmux-1000/default (File name too long)`.

Root cause: the test sets `TMUX_TMPDIR = tmp_path / "tmux"` (tests/ace/tui/terminal_smoke/test_ace_terminal_smoke.py:125-129). tmux puts its socket at `$TMUX_TMPDIR/tmux-<uid>/default`, and under the long agent basetemp that path is about 150 bytes, past the Unix-domain socket `sun_path` limit (108 bytes). Slow lane only, so `just check` does not select it.

Fix: create the tmux socket directory with a short `tempfile.mkdtemp(prefix="sase-tmux-", dir="/tmp")` (cleaned up in a finalizer), or pass an explicit short `-S` socket path, instead of nesting it under `tmp_path`. Proposed by sase-18f.4 (PROPOSED FOLLOW-UP #5).

## Notes

[2026-10-26T17:53:29Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 5b68fd9729 moved TMUX_TMPDIR to a short tempfile.TemporaryDirectory(prefix='sase-tmux-', dir='/tmp'); test_sase_screenshot_cli_captures_png_with_tmux passes on HEAD in an agent workspace with the long agent TMPDIR (-m 'slow or not slow', 1 passed).

## Lineage

```mermaid
flowchart TD
    n0["sase-18w: tmux terminal smoke test fails with 'File name too long': TMUX_TMPDIR under tmp_path exceeds the Unix socket path limit [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18f.land][1] | Check status and links after timed-out batch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md

<!-- sase:referenced-by:end -->
