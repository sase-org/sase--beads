# Bead: sase-1k9 — test\_muse\_usage\_probe\_missed\_mint\_is\_a\_timeout\_not\_absence reports 'usage probe timed out' instead of muse\_usage\_mint\_timeout under a loaded check lane

[Bead Pages](../README.md) / sase-1k9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md) · **Size:** large
**Created:** 2026-10-11 19:13:38 EDT · **Closed:** 2026-10-19 08:39:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ua][1] | Closed sibling flake in the same test file with the same load-sensitive probe-deadline shape; its in-process/longer-deadline fix is the likely template |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ua/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/llm_provider/test_muse_usage_probe.py::test_muse_usage_probe_missed_mint_is_a_timeout_not_absence`
- **Repro:** `sase tool run check (scoped lane under host load)`

Proposed by sase-1jy.6 (note #2, epic sase-1jy). Check ToolRun 32e8e4c2b9d90ae40cb2cabe525de157 (2026-10-11, loaded host) failed at tests/llm_provider/test_muse_usage_probe.py:203 with "assert 'usage probe timed out' == 'muse_usage_mint_timeout'" (triaged NEW): the outer probe timeout fired before the mint timeout it is meant to classify. It passed in isolation on both the epic tree and a clean base, and the file passed in full on master d289b664a6 in the land agent's rerun. Fail rate: 1 loaded-lane failure, 0 serial failures.

## Notes

[2026-10-18T15:08:40Z · sase-1mk.5] Root cause: the missed-mint test ran the probe in an isolated worker under a 2.0s whole-probe deadline, so worker and fake-CLI interpreter start-up shared one wall clock with the mint wait; a loaded host spent it before the first request (reproduced by delaying worker start 1.4s). Fixed in phase sase-1mk.5: the test now runs in-process with a 1.0s mint wait and a 60s deadline, so start-up latency cannot reach the budget. No production change; production timeout behavior is untouched.

[2026-10-19T12:39:24Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.5; 56,425 checks passed and nine -n 8 stress runs were stable. Release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## +1 Evidence

> **+1** by `sase-1kh.land` · 2026-10-13 11:20:00 EDT
> **Observed since:** 2026-10-13 10:57:23 EDT
>
> Relayed independent evidence proposed by phase sase-1kh.3 note #1: check ToolRun d56f2c2ab1ea33c7551a9a0b7a8aeb83 failed the exact missed-mint timeout node, and the phase reports clean-base reproduction and run-to-run wobble. At master 1a638eac95 the lander serially reran the recorded phase3 nodes and this node passed. The original retained summary does not preserve its assertion, so no new timeout-cause claim is made. No epic commit changes the Muse probe.
>
> **References:** file:explicit:5a1c98b7060a59115e90bd29

## References

- file:explicit:5a1c98b7060a59115e90bd29

## Lineage

```mermaid
flowchart TD
    n0["sase-1k9: test_muse_usage_probe_missed_mint_is_a_timeout_not_absence reports 'usage probe timed out' instead of muse_usage_mint_timeout under a loaded check lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1em--code][1] | Check whether the muse probe flake is the same root cause | 1 |
| read-by | [agent:sase-1jy.land][2] | Confirm status and links after filing follow-up | 1 |
| read-by | [agent:sase-1mk.5][3] | Root-causing this flake for phase sase-1mk.5 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1em.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.5/README.md

<!-- sase:referenced-by:end -->
