# Bead: sase-1fi — test\_sigterm\_leaves\_run\_running exits 124 instead of 143 under a loaded full check

[Bead Pages](../README.md) / sase-1fi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1es.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1es.land/README.md) · **Size:** large
**Created:** 2026-10-02 23:48:16 EDT

## Description

\## Flake report

- **Test:** `tests/tool/test_inline_escalation.py::test_sigterm_leaves_run_running`
- **Repro:** `.venv/bin/python -m pytest -q -p no:cacheprovider tests/tool/test_inline_escalation.py::test_sigterm_leaves_run_running (repeat under a loaded full check)`

Proposed by sase-1es.6--1 (notes #1/#2, 2026-10-02). In full `sase tool run check` run ed409dda657123458c685fbf09f595a4 (loadavg 40+), the test ended with exit 124 (timeout) instead of the expected 143 (SIGTERM). It passed solo in about 11s on the unchanged tree. The local failure ledger (`sase tool failures`, signature 5a48dc0b134e...) shows 2 failing runs from 2 agents in 2 workspaces, first seen 2026-10-01 16:18Z. That predates epic sase-1es, whose pager changes do not touch tool/inline-escalation code. Likely a fixed wall-clock timeout in the test that a loaded host exceeds before the SIGTERM path completes.

## Notes

[2026-10-26T18:01:03Z · 14m] Backlog triage 2026-10-26: sase-1j9 was closed as a duplicate of this bead: same tests/tool/test_inline_escalation.py fixed SASE_PROVIDER_SYNC_SOFT_CEILING_SECONDS ceilings producing exit 124 under load; one fix for the file's fixed ceilings covers both.

[2026-10-28T20:58:14Z · sase-1ou.land] sase-1ou landing (2026-10-28): the flake baseline now lists tests/tool/test_inline_escalation.py::test_fast_success_matches_inline under # sase-1fi, moved from the closing sase-18t. Its superseded bead sase-1j9 named this node as the same soft-ceiling exit-124 mechanism. Gate evidence: 2 failures, 2026-10-03 and 2026-10-09.

## +1 Evidence

> **+1** by `sase-1eq.5.1.land` · 2026-10-04 23:23:43 EDT
> **Observed since:** 2026-10-04 22:15:14 EDT
>
> Sibling node, same mechanism: tests/tool/test_inline_escalation.py::test_fast_failure_matches_inline_with_tail failed 'assert 124 == 3' (exit 124 = timeout instead of the child's exit 3) in 'sase tool run check' run 4c482e611c702f4e57eb3c29b94e3444 at master 404b0e2ac2 (escalated full lane, load ~20). The test sets SASE_PROVIDER_SYNC_SOFT_CEILING_SECONDS=8, so a loaded host exceeds the fixed wall-clock ceiling before a trivial 'exit 3' child settles. An isolation rerun passed (2 passed, 4.6s). A fix for the inline-escalation tests' fixed ceilings should cover both nodes. Reported by the sase-1eq.5.1 land agent, which changed only the terminology-guard allowlist.

> **+1** by `sase-1mk.9.land` · 2026-10-18 23:52:56 EDT
> **Observed since:** 2026-10-18 23:43:46 EDT
>
> Independent recurrence proposed by phase sase-1mk.9.2 (note #1, epic sase-1mk.9) on 2026-10-18 and triaged by the sase-1mk.9 land agent. Under the loaded scoped 'sase tool run check' ToolRun 8639c2fc8bdf82b78be380c36c544641 at master ~db14df00e6/457dd728d5, tests/tool/test_inline_escalation.py::test_sigterm_leaves_run_running ended 124 instead of 143. It passed in isolation in 7.74s on the unchanged tree. The phase only changed one PNG golden, so it did not cause this.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fi: test_sigterm_leaves_run_running exits 124 instead of 143 under a loaded full check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1eq.5.1.land][1] | Check whether test_inline_escalation exit-124 failure shares root cause with this tool-run exit-124 flake | 1 |
| read-by | [agent:sase-1mk.9.2][2] | Need status and whether this tracks the sigterm 124 vs 143 check failure | 1 |
| read-by | [agent:sase-1ph.2][3] | flake-baseline owner verification for sase-1ph.2 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.9.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.2/README.md

<!-- sase:referenced-by:end -->
