# Bead: sase-192 — Ctrl+Shift+O forward jump arrives as Ctrl+O under tmux and jumps backward

[Bead Pages](../README.md) / sase-192

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.2j.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2j.cld/README.md) · **Size:** small
**Created:** 2026-09-25 08:11:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-wo][1] | Sibling terminal key-encoding defect: modifier+letter bindings mis-delivered under tmux/CSI-u; a shared audit of shifted/ctrl-shifted defaults may fix both |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wo/README.md

<!-- sase:links:end -->

## Description

The app-level forward jump `jump_to_entry_forward` defaults to `ctrl+shift+o` (src/sase/default_config.yml:746, bindings.py:23). Under tmux 3.5a -- the terminal chain every live `sase tui` runs in on athena (kitty -> ssh -> tmux, `extended-keys off`) -- Ctrl+Shift+<letter> is delivered to Textual as plain Ctrl+<letter>. Pressing "forward jump" therefore fires `jump_to_entry_fast` (`ctrl+o`, backward): the wrong action, not a no-op.

Root cause: tmux 3.5a normalizes Ctrl+Shift+letter to Ctrl+letter even with `extended-keys always` + `extended-keys-format csi-u` + `terminal-features xterm*:extkeys`; the same config passes Shift+Enter, Ctrl+Enter and Ctrl+; through as CSI-u. So no tmux configuration makes the binding reachable; the default key itself must change (or gain a reachable twin). Docs (docs/ace.md:194,330,988,1298,3198,4802; docs/artifact_links.md:168) advertise Ctrl+Shift+O.

Found during card-blocks research (research:202609/agent_data_card_blocks__cld.md, Appendix A), which also concludes Ctrl+Shift+J/K cannot be used for the proposed card-block keys for the same reason.

---

\## Bug

- **Location:** `src/sase/default_config.yml:746 jump_to_entry_forward (ctrl+shift+o); src/sase/ace/tui/bindings.py:23`

1. Start a private tmux server running a Textual key logger: `tmux -L probe -f /dev/null new-session -d -s p "<venv>/bin/python keyprobe.py"` where keyprobe.py logs `events.Key.key`.
2. `tmux -L probe send-keys -t p C-S-o` then `C-o`: both log `key='ctrl+o'`.
3. For raw client input, set `extended-keys always`, `extended-keys-format csi-u`, `terminal-features 'xterm*:extkeys'`, attach a client in a pty with TERM=xterm-kitty and write `\x1b[106;6u` / `\x1b[27;6;106~` (Ctrl+Shift+J): the pane receives `\n`. `\x1b[13;2u` (Shift+Enter) arrives intact, proving extended keys are otherwise on.
4. In a live `sase tui` inside tmux, walk the link trail back with Ctrl+O, then press Ctrl+Shift+O: it walks further back instead of forward.


Every user running sase tui inside tmux (the default athena setup) gets a backward jump when pressing the advertised forward-jump key; forward jump is unreachable.

## +1 Evidence

> **+1** by `research.2j.final` · 2026-09-25 08:59:56 EDT
> **Observed since:** 2026-09-25 08:43:40 EDT
>
> Independent reproduction by research.2j lead (2026-09-25): private tmux 3.5a server (-L cardprobe, -f /dev/null) with a raw-mode byte reader in the pane; send-keys C-S-o and C-o both deliver b'\x0f' under extended-keys off AND under extended-keys always + extended-keys-format csi-u. C-S-j/C-S-k likewise collapse to C-j/C-k (\n / \x0b), while M-j/M-k (ESC j/k) and [ / ] arrive intact. Confirms the forward jump fires the backward jump_to_entry_fast action. Recorded in research:202609/agent_data_card_blocks/agent_data_card_blocks.md §1.4 and §8.

## References

- research:202609/agent\_data\_card\_blocks\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["sase-192: Ctrl+Shift+O forward jump arrives as Ctrl+O under tmux and jumps backward [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2j.final][1] | Need the candidate report for ctrl+shift+o duplicate check | 1 |
| read-by | [agent:research.6j.grk][2] | Need CI-blocking and correctness bug evidence for ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2j.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md

<!-- sase:referenced-by:end -->
