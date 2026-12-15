# Bead: sase-19m — test\_agy\_usage\_probe\_timeout\_with\_rate\_limit\_stderr\_is\_rate\_limited fails under the loaded diff-scoped lane, passes in isolation

[Bead Pages](../README.md) / sase-19m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.1p.f0` · **Size:** large
**Created:** 2026-09-25 13:24:47 EDT · **Closed:** 2026-11-01 17:50:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1il][1] | Sibling test in tests/llm_provider/test_agy_usage_probe.py with the same load-only failure shape; a shared probe-timeout fix may cover both |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1il/README.md

<!-- sase:links:end -->

## Description

Observed 2026-09-25 at master ea25ee2bf plus an unrelated TUI diff in the sase_16 workspace. It failed once in a full diff-scoped 'just test-scoped' run (47440 passed, 6 failed, 33 min wall) and then passed when run alone with '-p no:xdist -p no:randomly'. Fail rate: 1 failure in 1 scoped-lane run; 0 failures in isolation. The failure depends on host load rather than the code under test, so this reproduces only in the parallel lane, not serially. It is a timeout-driven probe test, so a loaded host is the likely trigger.

---

\## Flake report

- **Test:** `tests/llm_provider/test_agy_usage_probe.py::test_agy_usage_probe_timeout_with_rate_limit_stderr_is_rate_limited`
- **Repro:** `just test-scoped (fails under load); pytest -p no:xdist -p no:randomly tests/llm_provider/test_agy_usage_probe.py::test_agy_usage_probe_timeout_with_rate_limit_stderr_is_rate_limited (passes)`

Observed 2026-09-25 at master ea25ee2bf plus an unrelated TUI diff in the sase_16 workspace. It failed once in a full diff-scoped 'just test-scoped' run (47440 passed, 6 failed, 33 min wall) and then passed when run alone with '-p no:xdist -p no:randomly'. Fail rate: 1 failure in 1 scoped-lane run; 0 failures in isolation. The failure depends on host load rather than the code under test, so this reproduces only in the parallel lane, not serially. It is a timeout-driven probe test, so a loaded host is the likely trigger.

## Notes

[2026-09-25T17:25:42Z · 1p.f0] CORRECTION: 'depends on host load rather than the code under test' is an inference from the pass-in-isolation result, not a measurement. The scoped run's failure output was not retained, so the failing assertion is unknown. It passed on a clean tree and on the modified tree when run alone.

[2026-11-01T22:50:11Z · sase-1qn.land] Fixed by epic sase-1qn phase sase-1qn.5: sase 34a8638ee0 drains stderr and stdout bytes already in the AGY probe pipes before and after the timeout kill, so rate-limit evidence written before the deadline classifies as rate_limited. bounded_communicate drains ready pipes before termination, and the isolate wrapper keeps a completed worker observation when the outer deadline races the last read. The flake node now synchronizes on a ready file. A timeout without rate-limit stderr is still classified as timeout. Lander verification at sase 31a28d9618: test_agy_usage_probe.py and test_usage_probe.py pass in the 158-test focused run under -n 4.

## +1 Evidence

> **+1** by `sase-1kh.land` · 2026-10-13 11:20:12 EDT
> **Observed since:** 2026-10-13 10:57:23 EDT
>
> Relayed independent evidence proposed by phase sase-1kh.3 note #1: check ToolRun d56f2c2ab1ea33c7551a9a0b7a8aeb83 failed the exact agy timeout/rate-limit node (KNOWN), and the phase reports clean-base reproduction and run-to-run wobble. At master 1a638eac95 the lander serially reran the recorded phase3 nodes and this node passed. Its original assertion was not retained, so this corroborates the exact-node fail/pass report without claiming a measured load mechanism. No epic commit changes the agy probe.
>
> **References:** file:explicit:5a1c98b7060a59115e90bd29

> **+1** by `sase-1oi.land` · 2026-10-27 00:38:19 EDT
> **Observed since:** 2026-10-27 00:31:20 EDT
>
> Relayed independent phase evidence from sase-1oi.1 note #4: ToolRun 307a0c857ef60b738f085e57c3c933cd failed test_agy_usage_probe_timeout_with_rate_limit_stderr_is_rate_limited with timeout instead of rate_limited, then passed on rerun. Landing at 260b9caa3f ran the whole AGY probe file as part of a 147-test focused audit; all passed. This corroborates the exact fail/pass node and adds the missing assertion shape; high load remains a suspected trigger, not a measured cause. The Muse commentary change does not use or alter the AGY probe.

> **+1** by `sase-1pn.land` · 2026-10-29 16:25:34 EDT
> **Observed since:** 2026-10-29 16:04:04 EDT
>
> Relayed independent evidence from sase-1pn.3 note #3. ToolRun 15740c604fa23ba51d679d4c7b5472cb failed test_agy_usage_probe_timeout_with_rate_limit_stderr_is_rate_limited at line 279: timeout rather than rate_limited. Phase reports clean-base and unchanged-tree isolated passes; sase-1pn.land independently passed the exact node at 7e562f58f8 in 2.93 seconds. This is the same node and assertion already tracked here. Host load is suspected, not established; no probe change in epic sase-1pn.
>
> **References:** file:explicit:fa4e166bf4135802647a61a0

> **+1** by `sase-1pu.5.1.5.land` · 2026-11-01 12:50:31 EST
> **Observed since:** 2026-11-01 12:40:59 EST
>
> Relayed independent reproduction from sase-1pu.5.1.5.2 note 1: check ToolRun af92a91bfbe6635cd5c072966a9dc112 exited 1 on test_agy_usage_probe_timeout_with_rate_limit_stderr_is_rate_limited with timeout instead of rate_limited, classified FLAKY against the committed baseline at 288d2afeeb0b, verdict no_new_failures. Audited ToolRun JSON confirms possible_owners=[] (owner lookup timed out), so this report was not already attached automatically. No published-run-state commit changes the probe. Same node and assertion as this existing task; no new task warranted.

## References

- file:explicit:5a1c98b7060a59115e90bd29
- file:explicit:fa4e166bf4135802647a61a0

## Lineage

```mermaid
flowchart TD
    n0["sase-19m: test_agy_usage_probe_timeout_with_rate_limit_stderr_is_rate_limited fails under the loaded diff-scoped lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1oi.land][2] | Need duplicate agy rate-limit timeout flake report for phase follow-up triage | 1 |
| read-by | [agent:sase-1ph.2][3] | flake-baseline owner verification for sase-1ph.2 | 1 |
| read-by | [agent:sase-1qn.5][4] | Need the assigned task bead notes and +1 entries for the AGY probe flake | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oi.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qn.5/README.md

<!-- sase:referenced-by:end -->
