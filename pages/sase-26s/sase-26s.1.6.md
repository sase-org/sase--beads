# Bead: sase-26s.1.6 — Mac settings

[Bead Pages](../README.md) / [sase-26s.1](sase-26s.1.md) / sase-26s.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.plan.md) · **Assignee:** `sase-26s.1.6` · **Size:** small
**Created:** 2026-12-28 15:53:19 EST · **Closed:** 2026-12-28 22:34:32 EST
**Plan:** [202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Description

mac-settings: turn off one Linux-only job on the Mac, slow three others, and apply the reviewer's tmux and agent limit choices.

## Notes

[2026-12-29T03:22:59Z · sase-26s.1.6] PROPOSED FOLLOW-UP: Redirect stdin from /dev/null in chezmoi tests/bash/doctl_login_test.sh when USE_INPUT != 1 (size: xsmall, task_type: bug) — run_doctl_login runs bash "$SCRIPT" "$@" without < /dev/null, so running just check / just test-bash from a PTY hangs indefinitely in test_no_token_without_terminal_never_prompts waiting for interactive token input; closing stdin (< /dev/null) lets the suite pass cleanly.

[2026-12-29T03:34:32Z · sase-26s.1.6--1] Updated chezmoi Mac settings (checks/orphan_agent_scope_reap disabled, usage interval 300s, waits/epic_liveness and epic_rearm run_every 5m, max_running_agents kept at 2) and tmux status-interval (10s macOS / 2s Linux, updated tmux_* script/test comments, extended tmux_conf_portability_test.sh); verified merged SASE config diff changed only those 4 fields with 0 diagnostics, passed all chezmoi fmt/lint/test suites, landed chezmoi commit f51c2219, applied chezmoi update -a --force cleanly (chezmoi status empty), and verified ~/.config/tmux/tmux.conf conditional and live Linux tmux status-interval is 2.

## Dependencies

- **Depends on:** [sase-26s.1.4](sase-26s.1.4.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [sase-26s.1.7](sase-26s.1.7.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26s.1.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.1.6.md) | [sase-26s.1.6](sase-26s.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@f51c221`](https://github.com/bbugyi200/dotfiles/commit/f51c22195e1c93c801bad272ca6b5f8050240042) | perf(mac): trim idle Mac SASE routines and slow macOS tmux refresh | [sase-26s.1.6](sase-26s.1.6.md) | 2026-12-28 22:27:51 EST |
