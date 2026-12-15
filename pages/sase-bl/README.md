# Bead: sase-bl — Reconcile ACE PNG snapshot baseline drift

[Bead Pages](../README.md) / sase-bl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +6 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 08:37:13 EDT · **Closed:** 2026-08-05 14:58:39 EDT

## Previously Closed

> ↺ Closed 2026-07-31T13:28:44Z · canceled
>
> Let's see if this continues to cause issues.
>
> Reopened 2026-08-03T15:42:41Z by a +1 from @toobig-1h.split_file.src.sase.agents_sync.commit_publication.0

## Description

Discovered while verifying an unrelated agent-family module split. The full just test run produced broad ACE PNG snapshot mismatches, and representative failures reproduce in isolation: agents_renamed_generic_family_root_120x40 differs by 13.20% changed pixels and config_center_config_tab_120x40 differs by 4.67%. The refactor's focused 198 status tests pass and the Config Center mismatch is outside its scope. Diagnose the shared visual baseline/runtime drift and update code, renderer setup, or goldens as appropriate; do not accept snapshots without confirming the changes are intentional.

## +1 Evidence

> **+1** by `toobig-1h.split_file.src.sase.agents_sync.commit_publication.0` · 2026-08-03 11:42:41 EDT
>
> Independent recurrence during unrelated commit_publication module split verification on 2026-08-03: full just check and a focused just test-visual rerun both failed config_center_agent_clis_marked_120x40 (0.670357% changed pixels) and config_center_agent_clis_update_preview_120x40 (0.281415%). No Config Center or visual code changed. Exact same pair and ratios were also reported by sase-en.2.
>
> **References:** file:explicit:355e6fe69fc5cda1d721ae25, file:explicit:0396f27f307329d4966e65a3

> **+1** by `toobig-1h.split_file.src.sase.agents_sync.publication_outbox.0` · 2026-08-03 11:58:43 EDT
>
> Independent recurrence during unrelated publication_outbox module split verification on 2026-08-03: full just check and a focused just test-visual rerun both failed config_center_agent_clis_marked_120x40 (0.670357% changed pixels) and config_center_agent_clis_update_preview_120x40 (0.281415%). No Config Center or visual code changed; 27 focused publication-outbox/publication-lane tests pass, and all lint/type/size checks pass.

> **+1** by `t0` · 2026-08-03 12:25:43 EDT
>
> Independent recurrence during unrelated epic-launch sync-lock implementation on 2026-08-03: full just check failed only after pytest reached 25,824 passes / 7 skips with config_center_agent_clis_marked_120x40 (0.670357% changed pixels) and config_center_agent_clis_update_preview_120x40 (0.281415%). The two exact visual nodes also failed through '.venv/bin/python tools/run_pytest visual ... -vv' with the same ratios, while the sync-lock targeted tests and the epic-summary setup errors pass after local fixes. No Config Center or visual code changed in this work.

> **+1** by `toobig-1i.split_file.src.sase.ace.tui.modals.plugins_browser_pane.0` · 2026-08-03 13:20:38 EDT
>
> Independent reproduction on 2026-08-03 during an unrelated plugins-browser module split: full just check and serial focused reruns failed only config_center_agent_clis_marked_120x40 (0.670357%) and config_center_agent_clis_update_preview_120x40 (0.281415%) among the browser snapshots. The rendered actuals are byte-for-byte identical to the pre-f4acb7918 goldens (blob IDs 45aa45b6b84896bb757c24945e336b75f848fcf7 and ff38fe77e0ac44ace914e35789d9bd12b8761fa4). Commit cd9815ff6 changed the fixture default to history-enabled; f4acb7918 then replaced these two goldens with history-hidden images without changing that default. All 147 focused non-visual plugin-browser tests pass, confirming stale goldens rather than refactor behavior drift.

> **+1** by `toobig-1i.split_file.src.sase.agent.names._registry_scan.0` · 2026-08-03 13:51:28 EDT
>
> Independent recurrence during unrelated _registry_scan module split verification on 2026-08-03: full just check and a focused 1-worker just test-visual rerun both failed config_center_agent_clis_marked_120x40 (0.670357%) and config_center_agent_clis_update_preview_120x40 (0.281415%). The marked-update actual shows the update-history panel instead of the golden's CLI detail panel. No Config Center or visual code changed; all 22 focused registry rebuild tests pass.
>
> **References:** file:explicit:bd5bcb952fae09e88a527b3c

> **+1** by `toobig-1i.split_file.tests.test_timezone_display_consistency.0` · 2026-08-03 14:59:10 EDT
>
> Independent recurrence during the unrelated timezone-display test-file split on 2026-08-03: full just check and focused just test-visual rerun both failed config_center_agent_clis_marked_120x40 (0.670357% changed pixels) and config_center_agent_clis_update_preview_120x40 (0.281415%). All 45 moved timezone tests pass, all static gates pass, and no Config Center or visual code changed.
>
> **References:** file:explicit:d0d1a1c8d43b48750f5023d3, file:explicit:3aa4d2b4d463b759e0a20f0f

## References

- file:explicit:355e6fe69fc5cda1d721ae25
- file:explicit:0396f27f307329d4966e65a3
- file:explicit:bd5bcb952fae09e88a527b3c
- file:explicit:d0d1a1c8d43b48750f5023d3
- file:explicit:3aa4d2b4d463b759e0a20f0f

## Lineage

```mermaid
flowchart TD
    n0["sase-bl: Reconcile ACE PNG snapshot baseline drift [closed]"]
```
