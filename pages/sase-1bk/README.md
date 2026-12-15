# Bead: sase-1bk — Deck-state save can clobber fixed deck views when a TUI dies abruptly or a second TUI saves last

[Bead Pages](../README.md) / sase-1bk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b1.8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b1.8.land.md) · **Size:** large
**Created:** 2026-09-27 17:28:59 EDT

## Description

Proposed by sase-1b1.8.3 (live deck-views drive, 2026-09-27). While killing `sase screenshot` TUI windows with `tmux kill-window`, `~/.sase/ace_agents_deck_state.json` reverted to auto/single, losing a fixed `spread` view set with `P`. Single-window P-save, graceful `q` quit preservation, and fresh-launch restore were all verified working, so the suspect is the save path under abrupt teardown or two concurrent TUIs: a dying TUI (or a second concurrent one) writes transitional/empty deck state last, and last-writer-wins clobbers the user's fixed views.

Repro sketch: start two `sase tui` sessions (or one and kill it via tmux kill-window mid-teardown); in one, press `P` on a Main deck to fix a view; kill the other; inspect ace_agents_deck_state.json.

Location: deck-state persistence (`src/sase/ace/tui/models/agent_deck_persistence.py` save path and its callers on unmount/teardown). Remediation to consider: skip saves during teardown when the deck area is not fully mounted, and/or merge-or-guard concurrent writers.

---

\## Bug

- **Location:** `src/sase/ace/tui/models/agent_deck_persistence.py (save on teardown / concurrent TUIs)`

Two sase tui sessions (or tmux kill-window during teardown); press P in one to fix a Main view; kill the other; ace_agents_deck_state.json reverts to auto/single.

Users silently lose fixed deck views and split layout across restarts.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bk: Deck-state save can clobber fixed deck views when a TUI dies abruptly or a second TUI saves last [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Compare other high-impact failures and distinguish bugs from design proposals | 1 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
