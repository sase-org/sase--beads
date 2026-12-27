# Bead: sase-25f — test\_landed\_reply\_survives\_same\_subject\_context\_redelivery: Main sometimes stays on Context and never lands on Reply

[Bead Pages](../README.md) / sase-25f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23j.1.3--8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md) · **Size:** large
**Created:** 2026-12-27 03:22:04 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_main_deck_reply_steal_recovery.py::test_landed_reply_survives_same_subject_context_redelivery`
- **Repro:** `just test tests/ace/tui/test_main_deck_reply_steal_recovery.py`

Seen once: Master Gate https://github.com/sase-org/sase/actions/runs/52076876818 on
aaf7844031, job 161024388012 (Python 3.12, test shard 8), Dec 27, 2026: 1 failed, 9123
passed. The commit only splits src/sase/axe/run_agent_runner_bootstrap.py and does not
touch the TUI. The other seven shards passed.

The test waited 15 s at line 147 for Main to settle on Reply, before it delivers anything
itself:

    sticky Reply landing: stored='context' view='context' hold=None pending=None
    block_pending=None scroll_y=0 max_scroll_y=9 anchors=(('reply', 2),)

So the Reply card was in the document, Context was stored as the active card, and no
landing was pending any more.

Not reproduced: 48 of 48 runs of the file passed on athena at 43196d396a (16 processes at
once, 3 rounds each), and the full suite passed there the same day. The cause is not
known. The fail rate is low: the same test passed in every other Master Gate that day.

Start with: what makes Main give up a Reply landing while Reply is already in the
document (panel_main landing and hold state). sase-1s1 ends in a similar state in a
screenshot test: Reply selected, but its key hints never appear.

## Lineage

```mermaid
flowchart TD
    n0["sase-25f: test_landed_reply_survives_same_subject_context_redelivery: Main sometimes stays on Context and never lands on Reply [open]"]
```
