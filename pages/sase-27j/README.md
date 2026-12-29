# Bead: sase-27j — test\_models\_panel\_title\_shows\_disabled\_provider\_line sometimes reads a title without the disabled provider

[Bead Pages](../README.md) / sase-27j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26u--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26u.md) · **Size:** large
**Created:** 2026-12-29 12:04:21 EST

## Description

`test_models_panel_title_shows_disabled_provider_line` failed once in a full scoped run and then passed on the same tree.

The test applies a provider snapshot by hand, pauses, and reads the panel title. The title was plain `Launch Control`, without `disabled providers: CLAUDE until cleared`.

The cause is not confirmed. One possible cause is the panel's own background snapshot worker finishing after the hand-applied snapshot and replacing it. sase-1aj fixed that kind of race for the bucket alias actions.

---

\## Flake report

- **Test:** `tests/test_models_panel_provider_routing.py::test_models_panel_title_shows_disabled_provider_line`
- **Repro:** `sase tool run check`

Failed in 1 of 3 full scoped runs on 2026-12-29 (parallel workers, base b47cc1db1e). Passed 3 of 3 when its file ran alone, serially, on the same tree.

## Lineage

```mermaid
flowchart TD
    n0["sase-27j: test_models_panel_title_shows_disabled_provider_line sometimes reads a title without the disabled provider [open]"]
```
