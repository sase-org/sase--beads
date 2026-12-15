# Bead: sase-1d9 — sase screenshot --window SIGUSR2 kills TUIs not launched by sase screenshot

[Bead Pages](../README.md) / sase-1d9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3d` · **Size:** small
**Created:** 2026-09-30 08:14:28 EDT · **Closed:** 2026-11-27 10:29:35 EST

## Description

`sase screenshot --window <target>` signals the target pane's pid with SIGUSR2 without checking that the pane is a screenshot-capable TUI. Only TUIs launched by `sase screenshot` (which set `SASE_TUI_SCREENSHOT_DIR` and the `@sase_screenshot_dir` tmux window option) install a SIGUSR2 handler; any other `sase tui` — or a plain shell — gets the default SIGUSR2 action and is terminated.

Suggested fix direction: in `_inspect_tmux_window` / before `_request_export_with_retries`, refuse (clear error, no signal) when the target window lacks the `@sase_screenshot_dir` option (fields[4] empty) — or require an explicit handshake file the TUI writes when it installs the handler. Optionally have every `sase tui` install a harmless SIGUSR2 handler (ignore when no request dir) so a stray signal can never kill a TUI. Also consider the `tui_screenshot.md` memory wording, which suggests `--window` generally.

---

\## Bug

- **Location:** `src/sase/screenshot/local.py (_inspect_tmux_window, _request_export_with_retries kill -USR2); src/sase/ace/tui/actions/screenshot_export.py (_install_screenshot_export_signal_handler)`

1. Run any `sase tui` directly in tmux (e.g. a user's long-lived TUI window `sase:4`), i.e. NOT launched by `sase screenshot`.
2. Run `sase screenshot --window sase:4 -o /tmp/x.png`.
3. `_inspect_tmux_window` reads `#{pane_pid}` and `_request_export_with_retries` runs `kill -USR2 <pane_pid>` (src/sase/screenshot/local.py).
4. `ScreenshotExportMixin._install_screenshot_export_signal_handler` (src/sase/ace/tui/actions/screenshot_export.py) only installs a SIGUSR2 handler when `SASE_TUI_SCREENSHOT_DIR` is set, which only `sase screenshot`-launched windows have. SIGUSR2's default action therefore terminates the TUI process.

Observed 2026-09-30 on apollo: an agent ran `sase screenshot --window sase:4` against the user's own TUI (pid 3120180, running since 2026-09-29); the capture failed and the TUI process was gone right after (user relaunched it at 11:53:28 UTC).


Silently kills a user's long-running TUI (or other pane process) whenever an agent or user points --window at a window not created by sase screenshot.

## Notes

[2026-11-27T15:29:35Z · sase-1vn.1] sase screenshot --window now refuses a target whose @sase_screenshot_dir option is empty, before any SIGUSR2. Error names sase screenshot --keep. Tests cover refused unowned target (no kill) and owned --keep recapture (kill still sent).

## Lineage

```mermaid
flowchart TD
    n0["sase-1d9: sase screenshot --window SIGUSR2 kills TUIs not launched by sase screenshot [closed]"]
```
