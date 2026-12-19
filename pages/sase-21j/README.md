# Bead: sase-21j — Warmup GC test leaves onboarding and archive shelf refresh tasks pending under xdist

[Bead Pages](../README.md) / sase-21j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1oo--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1oo.md) · **Size:** large
**Created:** 2026-12-19 12:23:39 EST

## Description

\## Flake report\n\n- **Test:** `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`\n- **Repro:** `sase tool run check` (scoped xdist lane); isolated rerun passed.\n\nToolRun `8e7275d0f7509be068a9c8f63097c85d` failed once in the loaded scoped lane with `sase-agents-onboarding-plugins` and `sase-archive-shelf` pump-free tasks still pending at the drain assertion. The exact test passed immediately afterward in serial mode (0/1 serial failures). The signature is distinct from the existing fleet-refresh pending task and SAVEALL retained-object reports; investigate why these refresh tasks outlive the test drain.

---

\## Flake report

- **Test:** `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
- **Repro:** `sase tool run check (scoped xdist lane)`

1 failure in the scoped xdist run (ToolRun 8e7275d0f7509be068a9c8f63097c85d), then 1/1 exact serial rerun passed. No serial reproduction. Failure left sase-agents-onboarding-plugins and sase-archive-shelf pump-free tasks pending; distinct from existing fleet-refresh and GC object signatures.

## Lineage

```mermaid
flowchart TD
    n0["sase-21j: Warmup GC test leaves onboarding and archive shelf refresh tasks pending under xdist [open]"]
```
