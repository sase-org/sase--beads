# Bead: sase-od — Admin Center tab-number docs drift: Projects documented as 3 and Statistics as 4, actual numbers are 4 and 5

[Bead Pages](../README.md) / sase-od

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-o9.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-o9.land.md) · **Size:** small
**Created:** 2026-08-17 09:22:42 EDT · **Closed:** 2026-08-20 14:27:18 EDT

## Description

PROPOSED BY: closed phase bead sase-o9.5 (2026-08-17), whose docs pass corrected the Procs Tab number (5 -> 3) and recorded the remaining drift as a PROPOSED FOLLOW-UP. Verified independently by the sase-o9 land agent on master 26fefdab7.

GROUND TRUTH: `_TAB_SPECS` in src/sase/ace/tui/modals/config_center_catalog.py numbers the Admin Center tabs 1 Config, 2 Logs, 3 Procs, 4 Projects, 5 Statistics, 6 Updates, 7 XPrompts (confirmed by importing the module).

DRIFTED STATEMENTS (each tells the reader to press a key that opens the wrong tab):
  - docs/ace.md:2488 (## Projects Tab) — 'switch to the **Projects** tab with `3`' — should be `4`.
  - docs/ace.md:2548 (## Statistics Tab) — 'then press `4` or switch to **Statistics**' — should be `5`.
  - docs/telemetry.md:164 (## Admin Center Statistics tab) — 'then press `4` or select **Statistics**' — should be `5`.
  - docs/perf_runbook.md:593 — 'press `4` for Statistics, then press `0` followed by `8`' — should be `5`. (Not in sase-o9.5's report; found by the land agent while verifying it.)

ALREADY CORRECT, do not change: docs/ace.md:5198 Procs `3` (fixed by sase-o9.5), docs/ace.md:5363 Updates `6`, docs/ace.md:3176 XPrompts `7`.

ROOT CAUSE: the numbers are duplicated as prose in three docs with nothing tying them to `_TAB_SPECS`. The drift dates to at least 450644be7 (2026-06-27) and survived the tab renumbering in 5c83f7f2c (2026-07-20).

SCOPE: correct the four statements. Optionally add a cheap guard (a docs test or validator that reads `_TAB_SPECS` and asserts each documented open-key matches) so the next renumbering cannot silently re-drift the prose; the worker should judge whether that guard earns its keep.

VERIFICATION: `just fmt-md-check` plus a manual read of each corrected line against `_TAB_SPECS`.

## Notes

[2026-08-20T18:27:18Z · 08u] Verified on clean master b7bdd3185. The four documented keypresses now match _TAB_SPECS: Projects is 4 in docs/ace.md, Statistics is 5 in docs/ace.md and docs/telemetry.md, and docs/perf_runbook.md says press 5 for Statistics. Git blame attributes the corrected prose to 3078146fe (docs: refresh user-facing docs to match current CLI and ACE behavior). The complete drift named by this bead is gone.

## Lineage

```mermaid
flowchart TD
    n0["sase-od: Admin Center tab-number docs drift: Projects documented as 3 and Statistics as 4, actual numbers are 4 and 5 [closed]"]
```
