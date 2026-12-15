# Bead: sase-16m — just check fails at lint (toobig): tests/service/test\_service\_host\_scenarios.py has 1242 lines (limit 1000)

[Bead Pages](../README.md) / sase-16m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5v.agent\_enter\_targets.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5v.agent_enter_targets.0/README.md) · **Size:** small
**Created:** 2026-09-22 18:03:34 EDT · **Closed:** 2026-10-26 13:52:22 EDT

## Description

\## CI failure

- **Node:** just _lint-toobig

Found while splitting src/sase/ace/tui/actions/agents/_agent_enter_targets.py into focused modules. just toobig reports 'VIOLATION: tests/service/test_service_host_scenarios.py has 1242 lines (limit: 1000)'. That test file is untouched by the split (git status shows only the enter-targets modules and their test changed), so the violation is pre-existing. Remediation per the gate: split the oversized scenario file into smaller modules.

---

\## CI failure

- **Node:** `just _lint-toobig`

Deterministic line-count gate failure on a file untouched by the working tree changes; line counts do not vary between runs.

## Notes

[2026-10-26T17:52:22Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 3a6c187233 split test_service_host_scenarios.py into themed modules (the file is gone), and 'toobig tests 1000 850 700' reports every file within the 700 info limit on HEAD.

## +1 Evidence

> **+1** by `sase-16h.land` · 2026-09-22 19:53:50 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Relayed by sase-16h.land from PROPOSED FOLLOW-UP sase-16h.4#1; independently reproduced at master 4022cfe59: just _lint-toobig still reports tests/service/test_service_host_scenarios.py at 1242 lines (limit 1000), failing the toobig stage of just check.

## Lineage

```mermaid
flowchart TD
    n0["sase-16m: just check fails at lint (toobig): tests/service/test_service_host_scenarios.py has 1242 lines (limit 1000) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18j.10.land][1] | Need how a toobig CI failure task was scoped | 1 |
| read-by | [agent:toobig-8q.statistics_pane_helpers.0][2] | Compare this prior toobig task with the newly found oversized test file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18j.10.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8q.statistics_pane_helpers.0/README.md

<!-- sase:referenced-by:end -->
