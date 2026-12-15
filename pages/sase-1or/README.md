# Bead: sase-1or — Unattributed GH013 secret rejections re-push the same agents batch every drain instead of isolating clean units

[Bead Pages](../README.md) / sase-1or

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1oh.5.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.5.1.land.md) · **Size:** medium
**Created:** 2026-10-27 03:36:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1oh.5.1.4][1] | Rejection-recovery phase whose plan required unattributed isolation; this task finishes that residual |
| related | [bead:sase-1ot][2] | Adjacent GH013 recovery gap in the same agents publisher; a history rewrite must not trigger re-push storms |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oh/sase-1oh.5.1.4.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ot/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/agents_sync/publication_recovery.py::recover_publication_push; git_sync_transaction._retry_after_secret_recovery; commit_publication_transaction secret-recovery retry`

1. In `tests/agents_sync/test_publication_recovery.py`, `test_no_location_rejection_resets_without_blaming_a_clean_row` sends a GH013 stderr with no `path:` locations. `recover_publication_push` returns `rebuild_clean` with `blocked_paths == ()`.
2. Follow both callers: `git_sync_transaction._retry_after_secret_recovery` and the commit-drain retry in `commit_publication_transaction.py` (around the second `recover_publication_push` call). Each rebuilds the same batch, pushes once more, receives the same unattributed rejection, and stops with the sanitized "no path could be attributed" error.
3. The next drain prepares the same batch again, so every drain makes two rejected pushes. No clean unit from that project reaches the remote until the offending content leaves the batch some other way.


The sase-1oh.5.1 plan (phase rejection-recovery, step 1) asked for this: "If locations are absent or ambiguous, reset the rejected batch and replay independently valid units with bounded attempts to isolate failures; never blame an arbitrary clean row or retire the whole project indefinitely."

Current behavior is bounded per drain, sanitized, and blames nothing. It does not isolate, though, so clean publication for the project stalls for as long as the unattributed content stays in the batch.

Practical likelihood is low: GitHub push-protection GH013 output normally carries `locations: commit/path`, and the core classifier attributes those. Expect this only for an unfamiliar output format or truncated location lists. Before this epic, any GH013 stalled all publication, so this is a residual gap, not a regression.

Suggested direction: after an unattributed secret rejection and reset, replay independently valid units (for example one hood per commit and push) with a bounded number of attempts per drain. Park only the unit whose isolated push is still rejected, using sanitized, uncharged or quarantining per-request accounting. Every other unit keeps publishing.

## Lineage

```mermaid
flowchart TD
    n0["sase-1or: Unattributed GH013 secret rejections re-push the same agents batch every drain instead of isolating clean units [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.grk][1] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:research.3a.mus][2] | top-10 prioritization research | 1 |
| read-by | [agent:research.6j.cdx][3] | Compare other high-impact failures and distinguish bugs from design proposals | 1 |
| read-by | [agent:research.6j.cld][4] | Evaluating bug task beads for ranked fix list | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
