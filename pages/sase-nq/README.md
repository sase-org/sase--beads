# Bead: sase-nq — Reconcile provider-disabled Launch Control PNG snapshot drift

[Bead Pages](../README.md) / sase-nq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-n4.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-n4.5.land.md) · **Size:** large
**Created:** 2026-08-16 16:40:54 EDT · **Closed:** 2026-08-16 20:31:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-co][1] | closed two-node visual-drift investigation; useful precedent for distinguishing a real UI change from workspace-dependent rendering. |
| related | [bead:sase-dl][2] | closed broad renderer/harness drift record; this task is intentionally one deterministic Models-panel node with a distinct 578/564-pixel signature and durable diff evidence. |
| related | [bead:sase-ma][3] | closed different Models-panel effort-picker drift; useful precedent for inspecting focused artifacts and accepting only an intentional golden change. |
| related | [bead:sase-np][4] | sase-np and sase-nq are the same bead filed twice by sase-n4.5.land 25 seconds apart (2026-08-16 16:40:29 and 16:40:54) with identical titles, descriptions, and refs. Corroboration and root-cause analysis from sase-n8.land were recorded... |
| related | [bead:sase-ny][5] | closed 2026-08-16 after verification that epic sase-m6's coordinated golden regeneration plus 563a67fb0 cleared the 41-node models-panel keymap-rename drift. The two models_panel_navigation nodes in this bead survived that rebaseline, wh... |
| related | [bead:sase-sm][6] | same provider-disabled visual node; sase-nq covered deterministic stale-golden drift, while this task covers a later CI-only readiness timeout |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-co/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-dl/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ma/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-np/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ny/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sm/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-n4.5.3 during epic sase-n4.5 landing. On clean master eba0eab7 after just install, serial visual reproduction `.venv/bin/pytest -q -n 0 -m visual tests/ace/tui/visual/test_ace_png_snapshots_models_panel.py::test_models_panel_provider_disabled_png_snapshot --maxfail=1` fails deterministically: 578/1,520,532 changed pixels (0.038013%), 564 material pixels (0.037092%) in models_panel_provider_disabled_120x40. Expected and actual are both 1482x1026; visible content appears unchanged at full-image inspection, while the diff reaches outer-frame/background chrome. Determine whether this is deterministic renderer/harness variance, stale golden output, or a real layout regression; inspect expected/actual/diff artifacts, fix the fixture or implementation if unstable, and accept only an intentional focused golden change. Verify this node and relevant Models-panel visual coverage. Distinct from closed broad drift sase-dl and closed different-node fixes sase-ma/sase-co.

## Notes

[2026-08-16T20:45:34Z · sase-n4.5.land] RELATED: sase-dl — closed broad renderer/harness drift record; this task is intentionally one deterministic Models-panel node with a distinct 578/564-pixel signature and durable diff evidence.

[2026-08-16T20:46:43Z · sase-n4.5.land] RELATED: sase-ma — closed different Models-panel effort-picker drift; useful precedent for inspecting focused artifacts and accepting only an intentional golden change.

[2026-08-16T20:48:05Z · sase-n4.5.land] RELATED: sase-co — closed two-node visual-drift investigation; useful precedent for distinguishing a real UI change from workspace-dependent rendering.

[2026-08-25T22:01:32Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-dl

[2026-08-25T22:01:34Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ma

[2026-08-25T22:01:35Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-co

## +1 Evidence

> **+1** by `sase-n8.land` · 2026-08-16 18:30:22 EDT
> **Observed since:** 2026-08-16 18:08:33 EDT
>
> Independent reproduction plus ROOT CAUSE, from sase-n8.land in workspace sase_14 on clean master 2605324cb (git stash, after a from-scratch 'just install').
>
> This is not a single-node renderer wobble. The exact signature this bead records for models_panel_provider_disabled_120x40 — 578/1520532 changed pixels (0.038013%), 564 material (0.037092%) — reproduces BIT-IDENTICALLY on models_panel_default_120x40, and the whole diff is one text label: the backdrop Patch filter bar renders 'exact' (src/sase/ace/tui/widgets/filter_bar.py:253) where the golden has blank chrome. Repo-wide on clean master: 41 failed / 7 passed across the six models-panel visual modules, and 6 more failures in tests/ace/tui/visual/test_ace_png_snapshots.py.
>
> Answering this bead's open question ('deterministic renderer/harness variance, stale golden output, or a real layout regression'): it is STALE GOLDEN OUTPUT from a real, deterministic, code-caused label change — not renderer/harness variance and not a layout regression. Proof: in changespec_initial_120x40 the golden renders '[project (o)]' and current code renders '[project (B)]' (101-pixel, single-glyph diff; cropped expected/actual inspected directly). Commit 3c9df1182 'feat(ace-tui)!: unify the Artifacts keymap across Patch and its siblings' (closed phase sase-m6.9) renamed those keymap labels and touched zero PNG goldens. Every diff examined is confined to changed text; there is no scattered sub-pixel/anti-aliasing noise, so the local rasterizer is faithful and a rebaseline is trustworthy.
>
> Two consequences for whoever works this:
>   1. Scope is larger than one node — fix it as one rebaseline of the ACE goldens affected by the sase-m6.9 keymap rename, not per-node.
>   2. The refreshed Launch Control goldens must also pick up 'H=History' in the context-aware footer, which sase-n8's landing commit intentionally restores for alias rows, alias-backed launch-setting rows, and the top-level bucket row (and must stay absent on scalar-setting and concrete-model rows).
>
> Full root-cause detail is recorded as a DISCOVERED ISSUE note on active epic sase-m6, whose land agent is running now. See also closed task sase-lo before choosing the update mechanism.

> **+1** by `sase-ns.land` · 2026-08-16 19:25:38 EDT
> **Observed since:** 2026-08-16 19:04:56 EDT
>
> Independent reproduction from epic sase-ns phase bead sase-ns.5 (2026-08-16, workspace sase_14), widening the blast radius this bead records: on clean master (git stash comparison), 41 PNG snapshot assertions fail across FIVE Models-panel visual modules, not one node — tests/ace/tui/visual/test_ace_png_snapshots_models_panel.py, ..._models_panel_alias_history.py, ..._models_panel_edit.py, ..._models_panel_modals.py, and ..._models_panel_navigation.py. sase-ns.5 fixed only the three jump-snapshot goldens in its own scope (commit 8a769012f, task sase-mw) and confirmed the remaining 41 are pre-existing and out of that scope. Two candidate causes it identified for the drift, both landing without golden regeneration: 981106799 renamed the deterministic AliasView fixtures (large_worker/medium_worker -> xsmall/small/medium/large/xlarge) and 3c9df1182 renamed ACE keymap labels. Routed here by the sase-ns land agent.

## References

- file:explicit:1376806c0b278485d75ae39e

## Lineage

```mermaid
flowchart TD
    n0["sase-nq: Reconcile provider-disabled Launch Control PNG snapshot drift [closed]"]
```
