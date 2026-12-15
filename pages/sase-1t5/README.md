# Bead: sase-1t5 — just \_lint-toobig fails on two oversized test files

[Bead Pages](../README.md) / sase-1t5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-9w.stop\_orchestrator\_main.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9w.stop_orchestrator_main.0/README.md) · **Size:** small
**Created:** 2026-11-16 22:04:14 EST · **Closed:** 2026-11-17 05:39:47 EST

## Description

\## CI failure

- **Node:** `just _lint-toobig`

The user-requested standalone `just _lint-toobig` run exited 1. It reported `tests/ace/tui/test_agent_hijack_action.py` at 1,092 lines and `tests/ace/tui/test_artifacts_post_paint_publication.py` at 1,201 lines, both above the 1,000-line limit. Split the test modules while preserving their coverage and import behavior, then rerun the standalone gate.

---

\## CI failure

- **Node:** `just _lint-toobig`

The gate compares static line counts to a fixed limit. This run reported 1,092 and 1,201 lines against 1,000, so the violations do not depend on timing or runtime conditions.

## Notes

[2026-11-17T10:39:47Z · sase-1t2.land] Verified resolved upstream by the sase-1t2 land agent: tests/ace/tui/test_agent_hijack_action.py was split by 178f57cc91 (now 84 lines plus _ingress 408, _ledger 330, _pending 336) and tests/ace/tui/test_artifacts_post_paint_publication.py by fbf8555011 (now 71 lines plus private modules). Both are under the 1,000-line toobig limit; the hijack half was also epic sase-1t2 DISCOVERED ISSUE #1.

## Lineage

```mermaid
flowchart TD
    n0["sase-1t5: just _lint-toobig fails on two oversized test files [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1t2.11.1.land][1] | Check overlap with monitor hijack epic sase-1t2.11.1 during landing | 1 |
| read-by | [agent:sase-1t2.land][2] | Need the candidate report | 1 |
| read-by | [agent:sase-1w8.land][3] | Check whether older toobig task covers test_agy_stream.py | 1 |
| read-by | [agent:toobig-a2.chop_batch_recovery.0][4] | Compare prior toobig split task with the current different oversized file | 1 |
| read-by | [agent:toobig-a6.test_projected_detail_retention.0][5] | Check whether the recent oversized-tests task already covers tests/axe/test_axe_chop_batch_recovery.py | 1 |
| read-by | [agent:toobig-ax.remote_attention.0][6] | Compare the existing toobig task with the current dispatch attention inbox violation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.11.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-a2.chop_batch_recovery.0/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-a6.test_projected_detail_retention.0/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ax.remote_attention.0/README.md

<!-- sase:referenced-by:end -->
