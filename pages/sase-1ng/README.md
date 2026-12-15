# Bead: sase-1ng — Contract manifest budget exceeds its cap after a new marked test

[Bead Pages](../README.md) / sase-1ng

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.99--4` · **Size:** medium
**Created:** 2026-10-20 16:43:04 EDT · **Closed:** 2026-10-26 13:56:33 EDT

## Description

\## CI failure

- **Node:** `tests/test_contract_manifest.py::test_contract_set_manifest_entry_budget_has_no_hidden_headroom`

ToolRuns 75613688b95536aaaa6fd075fb4c9073 and 37526937388d05b5dbe54f6869a0452f both escalated `just check` to the full lane and failed this node. The latter reports `tests/contract_manifest.txt contains 85 entries, over the 84-entry contract-set budget`; `tests/test_github_actions_release_steward.py` is newly selected and present in the working manifest. The budget assertion names `tests/test_validate_test_environment_tool.py` as the entry over budget. Re-curate the contract set by value per second and update its measured-cost comment/cap as appropriate.

---

\## CI failure

- **Node:** `tests/test_contract_manifest.py::test_contract_set_manifest_entry_budget_has_no_hidden_headroom`

It failed in two separate full-lane just check ToolRuns with the same deterministic 85-versus-84 entry count; the latest traceback names the same over-budget manifest entry.

## Notes

[2026-10-26T17:56:33Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. d1a04e6250 (2026-10-25) re-measured the contract-set budget to 88; tests/contract_manifest.txt has 88 entries and test_contract_set_manifest_entry_budget_has_no_hidden_headroom passes on HEAD.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ng: Contract manifest budget exceeds its cap after a new marked test [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:99--5][1] | Check the existing budget-overage task for duplicate scope and its recorded evidence | 1 |
| read-by | [agent:sase-1nf.10.1.1][2] | Cite existing beads for baseline check failures before closing retry-policy | 1 |
| read-by | [agent:sase-1nf.7--2][3] | Need whether this open CI bead already tracks the contract-manifest flake from just check | 1 |
| read-by | [agent:sase-1pj.2.1.3][4] | Check existing tracker for a reproduced baseline contract manifest failure | 1 |
| read-by | [agent:sase-1pj.4.1.land][5] | Candidate duplicate for stale contract manifest follow-up (test_core_finalizer_handoff.py) | 1 |
| read-by | [agent:toobig-8u.agent_list_render_rail.0][6] | Need whether the contract-manifest budget bead covers current staleness | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.99.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nf.7.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.2.1.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.4.1.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8u.agent_list_render_rail.0/README.md

<!-- sase:referenced-by:end -->
