# Bead: sase-1ep — Pager y/E arms are ignored on time-band labels: y\<band hint\> follows the link instead of copying

[Bead Pages](../README.md) / sase-1ep

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eg.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eg.land/README.md) · **Size:** small
**Created:** 2026-10-01 21:07:11 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ef][1] | Active pager version-clarity epic whose remaining-work tale edits the time band (_time_band_*.py) and pager history chrome; coordinate edits to band label handling |
| related | [bead:sase-1eg][2] | Proposing epic: sase-1eg's landing taught the band label handler the ctrl+w other-pane arm; this task extends the same handler to the copy/edit arms |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ef/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1eg/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/pager/_screen_time_band.py PagerTimeBandMixin._handle_label_key / _activate_time_band_label / _activate_time_band_commit`

Open a memory note with history in the pager (or use tests/pager/test_app_other_pane_history.py's _SplitHistoryProvider + _history_document), press ( to step to a past version so the time band paints its commit hint, then press y and that band hint. Observed on master b5b43de667 plus the sase-1eg landing tree (2026-10-01, headless Pilot): the pane navigates to the resolved commit target and nothing is copied (copied=[]), i.e. y behaves like a plain follow. Root cause: the band branch of _handle_label_key matches band hints before PagerActionMixin's handler and calls _activate_time_band_label without consulting _pending_action except for the 'other' (ctrl+w) arm added by sase-1eg; copy/edit arms are never honored, and when the commit resolver returns None the arm is left armed. Fix: read and reset _pending_action in the band COMPLETE branch; 'copy' copies the band target (commit SHA for commit targets, bead:/agent: ref otherwise, via _copy_ref), 'edit' routes through the edit intent (or toasts 'Nothing to edit here.' for non-file targets); add pilot tests next to test_ctrl_w_band_commit_label_opens_in_other_pane.

Anyone copying a past version's commit SHA, bead, or agent from the history time band: y<hint> silently navigates away instead of copying, and E<hint> never opens an editor. Footer shows 'y… copy' while the band letters do something else.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ep: Pager y/E arms are ignored on time-band labels: y&lt;band hint&gt; follows the link instead of copying [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.grk][1] | Need related time-band copy/edit follow-up | 1 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
