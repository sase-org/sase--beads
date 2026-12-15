# Bead: sase-144 — Update-toast PNG goldens fail fix-tui-screenshots determinism check: footer SVC STOPPED chip position differs between two captures

[Bead Pages](../README.md) / sase-144

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.0s.f0--code` · **Size:** large
**Created:** 2026-09-20 12:15:33 EDT · **Closed:** 2026-10-26 13:57:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-119][1] | Another golden failing the fix-tui-screenshots determinism verification (verify_hash_mismatch); same impact of zero goldens written |
| related | [bead:sase-14q][2] | Different root cause, same class: snapshot goldens capturing live host state |
| related | [bead:sase-19w][3] | same startup-toast PNG node; sase-144 is the footer hash mismatch, this task is the 5s notifications timeout under load |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-119/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14q/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19w/README.md

<!-- sase:links:end -->

## Description

fix-tui-screenshots update mode refuses to write any golden when two captures of one golden differ; startup_update_toast_120x40 differs only in the footer SVC chip position, intermittently. See the flake report body.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_update_toast.py::test_startup_update_toast_png_snapshot`
- **Repro:** `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_update_toast.py`

Observed 2026-09-20 on host apollo in agent workspace sase_16 at master d949f060e while regenerating PNG goldens. `just fix-tui-screenshots` captures each golden, then re-runs a bounded verification pass and refuses to write anything if the two captures of any golden hash differently.

Diagnosed instance -- `tests/ace/tui/visual/snapshots/png/startup_update_toast_120x40.png`: the two captures differ only in the bottom-right footer chip `SVC STOPPED` (added by the Services-tab host chrome work, 92dd554c4); it is drawn right-aligned in one capture and several cells further left in the other (6379 differing pixels, bbox x=1168..1461, y=994..1016). Same-tree runs: 3 attempts to update the full ace visual suite failed the determinism pass (once on the `flags_narrow` 'SUNSET' wait, once on this golden, once on the batch below), while an isolated per-file batch passed on the next try, so this is intermittent, not a stable mismatch.

Also failed verify_hash_mismatch at least once, root cause NOT diagnosed: `post_update_toast_120x40.png`, `startup_update_toast_grouped_commits_120x40.png`, `config_center_logs_tab_120x40.png`, `config_center_logs_tab_toasts_120x40.png`. Host load average was 16-19 on 16 cores (sibling workspace test runs) during the failing runs, so load may be the trigger; serial reproduction was not attempted.

Impact: a single non-deterministic golden makes the updater write zero goldens for the whole batch, forcing per-file batching or -k deselection. Suggested direction: make the footer service chip settle (or be stubbed) before capture in the update-toast fixtures, like the other top-bar sources in patch_startup_loaders.

Related: sase-119 (another verify_hash_mismatch golden).

## Notes

[2026-09-20T16:25:28Z · sase-12z.5.land] PARTIALLY FIXED BY sase-12z.5 — re-verify the two toast nodes before launching a worker. This report's base is master d949f060e (2026-09-20 07:34), which predates 9a56fc129 (phase sase-12z.5.2, on master since 10:02). That phase hit the identical verify_hash_mismatch on startup_update_toast_120x40.png and post_update_toast_diffstat_120x40.png with the same 6379-pixel footer STOPPED-badge signature, diagnosed it as a stale Textual auto-width cache (Widget content width is cached per container width and Static.update does not clear it), and landed stabilize_toast_frame in tests/ace/tui/visual/_ace_png_snapshot_waits.py, applied to the startup and post-update toast snapshots. Evidence from the sase-12z.5 land agent on 2026-09-20 at master 624a29ea7 (athena, workspace sase_29): a targeted check-only run over the plan/update/post-update toast files is 14 passed with created=0 updated=0 unchanged=21 stale=0, and a complete 'just test-visual' run is 972 passed / 1 skipped, created=0 updated=0 unchanged=709 stale=0. Left open because this bead also names config_center_logs_tab_120x40.png, config_center_logs_tab_toasts_120x40.png and startup_update_toast_grouped_commits_120x40.png as undiagnosed verify_hash_mismatch instances, and the phase note records the same stale-auto-width class still unmitigated in KeybindingStatusMixin._update_status (candidate fix: call clear_cached_dimensions()).

[2026-10-26T17:57:54Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Diagnosed SVC STOPPED chip mismatch (Textual cached auto-width) fixed by stabilize_toast_frame in 9a56fc1294 (09-20T14:46Z, after the d949f060e observation) and used by test_startup_update_toast_png_snapshot; no reports since. The separate 5s notification wait timeout on the same node is sase-19w.

## Lineage

```mermaid
flowchart TD
    n0["sase-144: Update-toast PNG goldens fail fix-tui-screenshots determinism check: footer SVC STOPPED chip position differs between two captures [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17d.12.land][1] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md

<!-- sase:referenced-by:end -->
