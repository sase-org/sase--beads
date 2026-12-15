# Bead: sase-u8 — perf-floors scan\_agent\_artifacts.synthetic\_6p\_200pp.scan\_facade exceeded once then passed

[Bead Pages](../README.md) / sase-u8

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0e6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0e6.md) · **Size:** large
**Created:** 2026-08-26 08:59:01 EDT · **Closed:** 2026-09-18 12:14:03 EDT

## Description

\## Flake report

- **Test:** `perf-floors::scan_agent_artifacts.synthetic_6p_200pp.scan_facade`
- **Repro:** `GitHub Actions run 32923010097 perf-floors job`

Observed once in GitHub Actions run 32923010097: rust median 285269.89us against absolute ceiling 281973.47us, 1.2% over. The two following CI runs passed the perf-floors job. The approved CI repair plan treats it as hosted-runner variance against an anchor that already carries a documented per-anchor exemption, and explicitly says not to retune it in the CI-green repair. No local reproduction was attempted in this turn.

## +1 Evidence

> **+1** by `sase-um.9.5.land` · 2026-08-29 14:13:58 EDT
> **Observed since:** 2026-08-29 14:00:20 EDT
>
> Second perf-floors anchor with the identical signature, found during epic sase-um.9.5 and proposed by phase bead sase-um.9.5.3 (note #7) on 2026-08-28. Full CI run 33226037754, perf-floors job 99030887383, SHA 1a1463028: tests/perf/phase7_check_regression.py evaluate_query_many.synthetic_1000_specs.persistent_query_keystroke reported a rust median of 193.90us against the 2.90x ceiling 193.44us — 0.46us (0.24%) over, while still beating the live Python path (~5292us) by ~27x. Every other Phase 7E, launch, view-hints, disk-load, and catalog floor passed in the same job, and the anchor passed on the following runs. Same root cause and same desired remediation as this bead: hosted-runner variance measured against a tight per-anchor absolute ceiling, where retuning the anchor would hide the noise instead of making the gate resistant to a single noisy sample. Recorded here rather than as a second bead because a fix that only moves the scan_facade ceiling would leave this anchor red on the next noisy runner.

## Lineage

```mermaid
flowchart TD
    n0["sase-u8: perf-floors scan_agent_artifacts.synthetic_6p_200pp.scan_facade exceeded once then passed [closed]"]
```
