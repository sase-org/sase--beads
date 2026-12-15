# Bead: sase-qq — Retire plugin\_catalog\_scoped\_latest

[Bead Pages](../README.md) / sase-qq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `plugin_catalog_scoped_latest` · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qn.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qn.2/README.md) · **Size:** small
**Created:** 2026-08-18 21:21:12 EDT · **Closed:** 2026-08-21 11:59:41 EDT

## Flag

- **Key:** `plugin_catalog_scoped_latest`
- **Remove by date:** `2026-11-16`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Previously Closed

> ↺ Closed 2026-08-21T15:12:13Z · done
>
> (none)
>
> Reopened 2026-08-21T15:41:30Z by a status update

## Description

Eager PyPI latest-version enrichment is limited to installed plugins. The Updates > Plugins highlighted row lazily fetches latest for the current uninstalled entry through the detail debouncer. sase plugin show still fetches the requested plugin. sase plugin list stays installed-only unless -A|--all-latest.

---

\## Feature flag `plugin_catalog_scoped_latest` · beta

- **On:** Eager PyPI latest-version enrichment is limited to installed plugins. The Updates > Plugins highlighted row lazily fetches latest for the current uninstalled entry through the detail debouncer. sase plugin show still fetches the requested plugin. sase plugin list stays installed-only unless -A|--all-latest.
- **Off:** Every catalog entry is eagerly enriched from PyPI, including uninstalled plugins (the pre-scale per-entry network storm).

**Remove when:** The scoped path has soaked and phase guard has either flipped this flag on by default or deleted the full-eager branch.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-19T03:43:06Z · sase-qn.land] LANDING RECONCILIATION (epic sase-qn, 2026-08-19): the flag stays kind=beta / default off, and this is a recorded decision, not an oversight. The scoped O(installed) eager-enrichment path and the lazy highlighted-row fetch are fully implemented and tested in both states; tests/perf/check_plugin_catalog_scale_regression.py enforces the scoped curve (fetch_calls = installed_count = 5 at n=1000 and n=2000, and a linear enrich scan_work ceiling) through 'just plugin-catalog-scale-check' and the CI perf-floors job. Phase sase-qn.5 proposed converting beta -> sunset so scoped enrichment would be default-on; the land agent verified that is not currently possible: 'sase bead update' exposes only -b/--remove-by for a flag bead (no kind mutation), the registry-derived default is not independently settable, and flipping only the registry would fail sase.feature_flags.integrity with code=kind_mismatch. No separate task bead was filed for that conversion because this bead already owns the outcome: FlagTriage's Remove branch (delete the Off branch, make the On branch unconditional) achieves default-on scoped enrichment directly, which is the same end state. Until then the default remains the pre-scale full-eager path, so a 1000+ entry catalog still issues one PyPI probe per uninstalled entry unless a user opts in.

[2026-08-21T15:11:26Z · sase-ru.1] EVIDENCE (sase-ru.1): Live CLI 2026-08-21. Catalog 4 entries all installed (github, research-artifacts, telegram, bugyi-chops). sase plugin list -j online 2.10s and -o 0.96s: latest.checked=4, from_cache=true. sase -f plugin_catalog_scoped_latest plugin list -j 1.92s and -o 1.08s: same checked=4 (all installed so scoped==full). sase plugin list -A -j 2.00s: checked=4. sase plugin show github -j: found=true, latest.checked, version 0.2.6 editable/current. show nvim: found=false exit 1. just plugin-catalog-scale-check PASS: n=1000/2000 fetch_calls=5=installed_count, linear scan_work, TUI p95 under 16ms. Focused tests: test_plugin_latest, test_plugin_cli_list, test_plugins_browser_pane_detail (lazy fetch + already-checked skip).

[2026-08-21T15:12:13Z · sase-ru.1] Retired plugin_catalog_scoped_latest. Eager latest enrichment is installed-only by default; -A|--all-latest and enrich_with_latest(scope="all") remain the explicit full-catalog probe; sase plugin show still fetches the requested plugin; Updates > Plugins lazily fetches the highlighted uninstalled row. Verified 2026-08-21: plugin list online/offline/-A on a 4-installed catalog with latest.checked=4; show github found with latest.checked; just plugin-catalog-scale-check pass (n=1000/2000 fetch_calls=5, linear scan_work); focused CLI/TUI/latest tests passed.

[2026-08-21T15:42:16Z · sase-rm.13] Reopened during visual closeout verification on 2026-08-21 because tools/check_feature_flags rule 7 reported closed flag bead sase-qq while FeatureFlag.plugin_catalog_scoped_latest and its runtime branches still exist in this workspace. The flag-removal bead should stay open until the registry definition and remaining guarded behavior are actually removed on the landing tree.

[2026-08-21T15:59:41Z · sase-ru.1--1] Retired plugin_catalog_scoped_latest (re-close after sase-rm.13 reopened from a workspace that still had the registry member). Eager latest enrichment is installed-only by default; -A|--all-latest and enrich_with_latest(scope=all) remain the explicit full-catalog probe; sase plugin show still fetches the requested plugin; Updates > Plugins lazily fetches the highlighted uninstalled row. Verified: venv FeatureFlag has no plugin_catalog_scoped_latest; focused latest/CLI/TUI tests passed including default installed-only scope and lazy already-checked skip.

## Lineage

```mermaid
flowchart TD
    n0["sase-qq: Retire plugin_catalog_scoped_latest [closed]"]
```
