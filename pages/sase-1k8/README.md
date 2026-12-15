# Bead: sase-1k8 — test\_agent\_run\_continues\_past\_all\_known\_stage ends undetermined (1 KNOWN) instead of no\_new\_failures under a loaded check lane

[Bead Pages](../README.md) / sase-1k8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md) · **Size:** large
**Created:** 2026-10-11 19:13:32 EDT · **Closed:** 2026-10-26 13:59:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1gi][1] | Sibling nested-run flake in tests/tool/test_known_continuation.py; nested mypy output leaking into the parent extractor may share a cause |
| related | [bead:sase-1l6][2] | Adjacent ToolRun triage evidence failure; shared root unproved, coordinate recording or settlement changes |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gi/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l6/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_known_continuation.py::test_agent_run_continues_past_all_known_stage`
- **Repro:** `sase tool run check (scoped lane under host load)`

Proposed by sase-1jy.4 (note #2, epic sase-1jy). Check ToolRun 681db15274b695a8d9477d2b51e843cb (2026-10-11, loaded host) failed: the nested run printed 'lint (mypy) failed/1 ... verdict: undetermined — 1 KNOWN; exit 1' where the test asserts 'verdict: no_new_failures' (triaged NEW). It passed in isolation on the clean tree, and tests/tool/test_known_continuation.py passed in full on master d289b664a6 in the land agent's rerun. Fail rate: 1 loaded-lane failure, 0 serial failures. Same file as sase-1gi (nested mypy output leaking into the parent extractor), but a different symptom; the shared cause is unconfirmed.

## Notes

[2026-10-26T17:59:53Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Its own +1 traced 'undetermined - 1 KNOWN' to triage helper_error from store lock contention, which e5c02dc8a4 (10-18) fixes with a 2s busy_timeout; the last stress failure predates that commit; none since.

## +1 Evidence

> **+1** by `sase-1mk.9.land` · 2026-10-18 23:53:09 EDT
> **Observed since:** 2026-10-18 23:43:46 EDT
>
> Independent recurrence proposed by phase sase-1mk.9.5 (note #1, epic sase-1mk.9) on 2026-10-18 and triaged by the sase-1mk.9 land agent. A 20-iteration -n 8 stress loop over tests/tool/test_known_continuation.py plus tests/fakey/test_provider_drain_e2e.py failed once, in iteration 16: tests/tool/test_known_continuation.py::test_agent_run_continues_past_all_known_stage stopped with helper_error and yielded 'undetermined — 1 KNOWN'. The other 19 iterations were clean (30 passed each). After the scoped check rebuilt the linked sase-core-rs 0.42.0 extension, the node passed in the scoped check and in a standalone -n 8 rerun. Phase commit e5c02dc8a4 added a 2s ToolRun store busy_timeout to the triage helper, so a recurrence after that commit means a different helper failure than SQLite writer-lock contention.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k8: test_agent_run_continues_past_all_known_stage ends undetermined (1 KNOWN) instead of no_new_failures under a loaded check lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jy.land][1] | Confirm status and links after filing follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md

<!-- sase:referenced-by:end -->
