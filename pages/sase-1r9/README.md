# Bead: sase-1r9 — Cleanup submit-worker failures leave killed or dismissed agents hidden

[Bead Pages](../README.md) / sase-1r9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18b--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18b.md) · **Size:** medium
**Created:** 2026-11-04 15:35:43 EST

## Description

The asynchronous durable submit worker can fail before cleanup starts. Current recovery handles synchronous rejection but not this completion shape.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agents/_cleanup_procs.py, _kill_procs.py, _dismissing.py; src/sase/ace/tui/actions/_proc_action_submission.py`

Force submit_durable_proc_request to raise in the asynchronous submit worker after a kill or dismiss action has tombstoned the selected rows; observe the failure toast without row resurfacing or kill escalation.

Kill and dismiss requests can be half-applied: the UI hides rows and sends SIGTERM, but cleanup persistence never starts, failed rows do not reappear, and kill escalation is skipped.

## References

- [plan:202611/cleanup\_workspace\_retention\_serialization.md](https://github.com/sase-org/sase--plans/blob/main/202611/cleanup_workspace_retention_serialization.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1r9: Cleanup submit-worker failures leave killed or dismissed agents hidden [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:18b--code][1] | Verify the follow-up bead description and readiness after correcting shell quoting | 2 |
| read-by | [agent:research.4a.grk][2] | Need full details of remaining high-impact unowned task candidates after excluding sase-1ra seeds | 3 |
| read-by | [agent:research.6j.cld][3] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.6j.grk][4] | Need lifecycle, install, and recovery bug evidence for ranking | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18b.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md

<!-- sase:referenced-by:end -->
