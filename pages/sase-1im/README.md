# Bead: sase-1im — test\_cross\_test\_config\_reader\_is\_reported\_as\_poisoning fails under the loaded check lane, passes in isolation

[Bead Pages](../README.md) / sase-1im

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h8.13.1.9.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1h8.13.1.9.land.md) · **Size:** large
**Created:** 2026-10-09 03:50:43 EDT

## Description

Proposed by epic phase sase-1h8.13.1.9.7 (caps-docs, note #2) as a PROPOSED FOLLOW-UP. Filed by the sase-1h8.13.1.9 land agent. Not caused by sase-1h8.13.1.9: that epic changed only sase-core bead mutation/read-model code plus one docs/beads.md paragraph.

Test: `tests/test_config_reader_probe.py::test_cross_test_config_reader_is_reported_as_poisoning`. Root cause unknown. It looks load-induced: the failure appeared only under the saturated parallel lane.

---

\## Flake report

- **Test:** `tests/test_config_reader_probe.py::test_cross_test_config_reader_is_reported_as_poisoning`
- **Repro:** `sase tool run check`

Failed once in the phase's loaded sase tool run check lane on sase master: run 76866b1372fa463fd91c046ad05a348d, 2026-10-09 03:22Z, 40 min, 7 pytest workers, tree RSS peak 10.7 GiB. Phase sase-1h8.13.1.9.7 reported that it passed when rerun alone on the same tree. It passed in the land agent's full escalated lane on clean master bd830064ca (run 7d658c634fd39565484d98edcae94afa, 54111 passed). Observed fail rate: 1 of 2 full lanes, 0 serial failures.

## Lineage

```mermaid
flowchart TD
    n0["sase-1im: test_cross_test_config_reader_is_reported_as_poisoning fails under the loaded check lane, passes in isolation [ready]"]
```
