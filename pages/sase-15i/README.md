# Bead: sase-15i — test\_grok\_usage\_probe\_invalid\_explicit\_percent\_is\_malformed\[0\] fails under the full parallel lane, passes focused

[Bead Pages](../README.md) / sase-15i

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-14n.land.md) · **Size:** large
**Created:** 2026-09-21 14:27:51 EDT · **Closed:** 2026-11-17 11:03:06 EST

## Previously Closed

> ↺ Closed 2026-10-27T13:02:24Z · canceled
>
> not reproducing in 1,071 full-lane runs over 30 days; +1 to reopen
>
> Reopened 2026-11-05T23:52:05Z by a +1 from @sase-1qz.6.1.4.1.land

## Description

Proposed by phase sase-14n.11 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the recorded check run 3865ea76dfdcbd04e659b85a6b347220 (just check; the scoped lane had 44235 passed) failed this node under parallel host load. The node passed when rerun focused on the same tree. The phase diff (doctor model-advisory alias pools, src/sase/doctor/checks_providers_advisory.py) does not touch the Grok usage probe. Observed fail rate: 1 failure under the parallel lane, 0 when run focused.

---

\## Flake report

- **Test:** `tests/llm_provider/test_grok_usage_probe.py::test_grok_usage_probe_invalid_explicit_percent_is_malformed[0]`
- **Repro:** `.venv/bin/python -m pytest -q tests/llm_provider/test_grok_usage_probe.py`

Proposed by phase sase-14n.11 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the recorded check run 3865ea76dfdcbd04e659b85a6b347220 (just check; the scoped lane had 44235 passed) failed this node under parallel host load. The node passed when rerun focused on the same tree. The phase diff (doctor model-advisory alias pools, src/sase/doctor/checks_providers_advisory.py) does not touch the Grok usage probe. Observed fail rate: 1 failure under the parallel lane, 0 when run focused.

## Notes

[2026-10-27T13:02:24Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_grok_usage_probe_invalid_explicit_percent_is_malformed has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

[2026-11-17T16:03:06Z · 1dg] Backlog triage: fixed by 4a7ce0f330 (2026-11-07) — _run_grok_probe default deadline raised from 5s to PROBE_HANG_GUARD_SECONDS, which was the reopen evidence (reason_code timeout). No ledger failure after 11-05.

## +1 Evidence

> **+1** by `sase-1qz.6.1.4.1.land` · 2026-11-05 18:52:05 EST
> **Observed since:** 2026-11-05 17:57:37 EST
>
> Recurrence in sase tool run check fcac742d3ac24af70bf5d7ddaa5e739a (sase-1qz.6.1.4.1 land, HEAD fb61982a41 + hijack-recovery-only diff, 2026-11-05): under the scoped parallel lane (60219 passed) two Grok probe nodes on worker gw2 failed — test_grok_usage_probe_explicit_ineligible_accounts_are_not_applicable[Enterprise] (outcome 'error' instead of 'not_applicable') and test_grok_usage_probe_absent_config_without_evidence_is_malformed (reason_code 'timeout' instead of 'malformed_payload'), i.e. the fake grok probe subprocess hit its timeout under host load. Focused rerun of tests/llm_provider/test_grok_usage_probe.py on the same unchanged tree: 31 passed. The diff under test does not touch the Grok usage probe.

## Lineage

```mermaid
flowchart TD
    n0["sase-15i: test_grok_usage_probe_invalid_explicit_percent_is_malformed[0] fails under the full parallel lane, passes focused [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1nk.2][1] | Compare the existing full-parallel Grok probe timeout issue with this check failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nk.2/README.md

<!-- sase:referenced-by:end -->
