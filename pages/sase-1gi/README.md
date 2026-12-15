# Bead: sase-1gi — test\_agent\_run\_stops\_on\_a\_new\_item flakes under full just check when nested mypy output leaks

[Bead Pages](../README.md) / sase-1gi

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1g4.1.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1g4.1.1.land.md) · **Size:** large
**Created:** 2026-10-05 01:18:34 EDT · **Closed:** 2026-10-26 13:59:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-114][1] | Closed fix for a different nested-diagnostics leak (run_silent stage-one). Do not treat that close as this node |
| related | [bead:sase-1g4.1.1.4][2] | Proposing phase note #6 |
| related | [bead:sase-1k8][3] | Sibling nested-run flake in tests/tool/test_known_continuation.py; nested mypy output leaking into the parent extractor may share a cause |
| related | [bead:sase-j7][4] | sase-j7 note #86 records this full-lane/pass-isolation observation; not confirmed process-global |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-114/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g4/sase-1g4.1.1.4.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1k8/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1g4.1.1.4 note #6 during surface verification of epic sase-1g4.1.1.

just check ToolRun 5f4761a962676903e627a36a4d0b5365 failed this node under the 14-worker lane. Nested simulated mypy output src/unique.py:9 never-seen-before leaked into the parent extractor as NEW, and the nested run stopped with helper_error instead of new_item/unknown_item. Isolation pytest passed (0.77s call). Fail rate was not measured beyond that one full-lane failure and one isolation pass. unique.py is nested fixture output, not a source file. The surface diff does not touch known-continuation.

Closed sase-114 fixed a different nested-diagnostics leak (SASE_MONITOR_DIAGNOSTICS_DIR / tools/run_silent stage-one contamination) and is not this node. sase-j7 note #86 already records this observation; it is not a confirmed process-global leak, so this stays node-specific.

---

\## Flake report

- **Test:** `tests/tool/test_known_continuation.py::test_agent_run_stops_on_a_new_item`
- **Repro:** `just check`

Proposed by sase-1g4.1.1.4 note #6 during surface verification of epic sase-1g4.1.1.

just check ToolRun 5f4761a962676903e627a36a4d0b5365 failed this node under the 14-worker lane. Nested simulated mypy output src/unique.py:9 never-seen-before leaked into the parent extractor as NEW, and the nested run stopped with helper_error instead of new_item/unknown_item. Isolation pytest passed (0.77s call). Fail rate was not measured beyond that one full-lane failure and one isolation pass. unique.py is nested fixture output, not a source file. The surface diff does not touch known-continuation.

Closed sase-114 fixed a different nested-diagnostics leak (SASE_MONITOR_DIAGNOSTICS_DIR / tools/run_silent stage-one contamination) and is not this node. sase-j7 note #86 already records this observation; it is not a confirmed process-global leak, so this stays node-specific.

## Notes

[2026-10-26T17:59:21Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. e5c02dc8a4 (10-18, sase-1mk.9.5) gives the triage helper a 2s ToolRun store busy_timeout so writer-lock contention no longer stops nested runs with helper_error; retained failures pair helper_error with 'tool run store is busy'; last failure 10-16.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gi: test_agent_run_stops_on_a_new_item flakes under full just check when nested mypy output leaks [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jy.land][1] | Judge whether test_agent_run_continues_past_all_known_stage flake shares sase-1gi root cause | 1 |
| read-by | [agent:sase-1ph.2][2] | close time for drift check sase-1ph.2 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.2/README.md

<!-- sase:referenced-by:end -->
