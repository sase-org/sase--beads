# Bead: sase-sm — Flaky models\_panel\_provider\_disabled visual readiness timeout in CI

[Bead Pages](../README.md) / sase-sm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0c3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0c3.md) · **Size:** large
**Created:** 2026-08-23 21:55:08 EDT · **Closed:** 2026-08-24 00:22:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-nq][1] | same provider-disabled visual node; sase-nq covered deterministic stale-golden drift, while this task covers a later CI-only readiness timeout |
| related | [plan:202608/green_master_ci_for_v0_17_0.md][2] | approved CI repair plan identified the CI-only provider-disabled readiness timeout |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nq/README.md
[2]: https://github.com/sase-org/sase--plans/blob/main/202608/green_master_ci_for_v0_17_0.md

<!-- sase:links:end -->

## Description

The approved green-master CI plan records a CI-only visual readiness race: models_panel_provider_disabled timed out waiting for the Launch Control provider disable title line in CI while local reproduction was an ordinary PNG mismatch. Do not paper over it in the snapshot rebaseline; stabilize or isolate the readiness wait separately.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_models_panel_providers.py::test_models_panel_provider_disabled_png_snapshot`
- **Repro:** `SASE_PYTEST_WORKERS=1 just test-visual`

CI run reported: Timed out after 15.00s waiting for Launch Control provider disable title line. On the same investigation, local serial reproduction failed only as an ordinary PNG mismatch rather than a readiness timeout. Treat this as an intermittent CI readiness race under the visual worker pool, not as stale golden content.

## Notes

[2026-08-24T04:22:20Z · 0c3] Fixed during the green-master CI implementation by stubbing tests/ace/tui/visual/test_ace_png_snapshots_models_panel_providers.py through the ModelsPanel facade load_provider_routing_snapshot call, so the disabled-provider fixture no longer races the readiness wait. Verification: focused provider-disabled visual node passed with the other previously failing nodes, and SASE_PYTEST_WORKERS=1 just test-visual passed with 788 passed, 1 skipped on 2026-08-24.

## Lineage

```mermaid
flowchart TD
    n0["sase-sm: Flaky models_panel_provider_disabled visual readiness timeout in CI [closed]"]
```
