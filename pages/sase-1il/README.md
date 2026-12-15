# Bead: sase-1il — test\_agy\_usage\_probe\_collects\_four\_windows fails under the loaded check lane, passes in isolation

[Bead Pages](../README.md) / sase-1il

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h8.13.1.9.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1h8.13.1.9.land.md) · **Size:** large
**Created:** 2026-10-09 03:50:37 EDT · **Closed:** 2026-11-27 10:10:14 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-19m][1] | Sibling test in tests/llm_provider/test_agy_usage_probe.py with the same load-only failure shape; a shared probe-timeout fix may cover both |
| related | [bead:sase-1k7][2] | Adjacent load-only usage-probe flake in the llm_provider probe tests |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19m/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1k7/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase sase-1h8.13.1.9.7 (caps-docs, note #2) as a PROPOSED FOLLOW-UP. Filed by the sase-1h8.13.1.9 land agent. Not caused by sase-1h8.13.1.9: that epic changed only sase-core bead mutation/read-model code plus one docs/beads.md paragraph.

Test: `tests/llm_provider/test_agy_usage_probe.py::test_agy_usage_probe_collects_four_windows`. Root cause unknown. It looks load-induced: the failure appeared only under the saturated parallel lane.

---

\## Flake report

- **Test:** `tests/llm_provider/test_agy_usage_probe.py::test_agy_usage_probe_collects_four_windows`
- **Repro:** `sase tool run check`

Failed once in the phase's loaded sase tool run check lane on sase master: run 76866b1372fa463fd91c046ad05a348d, 2026-10-09 03:22Z, 40 min, 7 pytest workers, tree RSS peak 10.7 GiB. Phase sase-1h8.13.1.9.7 reported that it passed when rerun alone on the same tree. It passed in the land agent's full escalated lane on clean master bd830064ca (run 7d658c634fd39565484d98edcae94afa, 54111 passed). Observed fail rate: 1 of 2 full lanes, 0 serial failures. Its sibling test_agy_usage_probe_timeout_with_rate_limit_stderr_is_rate_limited has the same load-only shape (sase-19m).

## Notes

[2026-11-27T15:10:14Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: 4a7ce0f330 (2026-11-07) changed _run_agy_probe's default deadline (used by this test) from 5.0s to PROBE_HANG_GUARD_SECONDS (load-tolerant), fixing the success-path-deadline-under-load mechanism for usage probes; no failure record of this node in the 30-day full-run store (only sibling rate-limited node, owned elsewhere).

## Lineage

```mermaid
flowchart TD
    n0["sase-1il: test_agy_usage_probe_collects_four_windows fails under the loaded check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qn.5][1] | Need sibling AGY probe flake scope in case a shared timeout fix covers both | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qn.5/README.md

<!-- sase:referenced-by:end -->
