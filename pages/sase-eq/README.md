# Bead: sase-eq — Isolate bead path-resolution tests from ambient ancestor stores

[Bead Pages](../README.md) / sase-eq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-en.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-en.land.md) · **Size:** small
**Created:** 2026-08-03 10:42:49 EDT · **Closed:** 2026-08-27 09:43:48 EDT

## Previously Closed

> ↺ Closed 2026-08-05T19:01:58Z · canceled
>
> Backlog triage 2026-08-05: deliberately deprioritized, not fixed, and not re-verified at master 0e40decdc. The project owner capped the reviewable task backlog at five, and these are narrow-scope follow-ups that did not make the cut: sase-ec (chat payload row recency ranking in the at-reference menu), sase-ef (source-free 'sase agent prompts validate' project disambiguation), sase-eq (bead path-resolution tests picking up an ambient /tmp/sdd/beads ancestor store — environment-dependent, not an xdist flake, so not consolidated onto sase-ct), sase-ex (legacy artifact created_at offset normalization, bounded to --since/date: bucketing near local midnight), and sase-f8 (stale generated memory shims and sidecar guide in the separate gh_bobs-org__bob-cli project, which additionally needs the owner's explicit memory-file permission). Scope and evidence stay readable here, and a +1 with fresh evidence reopens any of them automatically.
>
> Reopened 2026-08-25T02:55:50Z by a +1 from @sase-sq.7.1.land

## Description

Proposed by phase bead sase-en.4 and reproduced by the sase-en land audit on the integrated master tree. When /tmp/sdd/beads exists, five otherwise unrelated tests resolve that ambient ancestor instead of their tmp_path fixture: tests/test_bead/test_cli_changespec.py::test_create_plan_stores_sibling_workspace_plan_path_relative_to_primary, tests/test_bead/test_cli_golden.py::test_bead_cli_golden_contract[init], tests/test_bead/test_cli_resolution.py::test_workspace_context_rejects_primary_outside_pytest_sandbox, tests/test_bead/test_cli_resolution.py::test_plain_checkout_non_sidecar_record_falls_back_to_legacy_resolution, and tests/main/test_bead_fast_path_context.py::test_lightweight_context_uses_primary_vc_store_over_primary_non_vc_in_vc_mode. In one focused run all five failed while the adjacent contention regression passed. Scope: make these path-resolution tests and fixtures deterministic in the presence of an ambient ancestor bead store, preserving production legacy-resolution semantics and pytest's deny-by-default write containment.

## Notes

[2026-08-27T13:43:48Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. Reproduced the bead's precondition directly: created /tmp/sdd/beads, ran all five named nodes (test_cli_changespec.py::test_create_plan_stores_sibling_workspace_plan_path_relative_to_primary, test_cli_golden.py::test_bead_cli_golden_contract[init], test_cli_resolution.py::test_workspace_context_rejects_primary_outside_pytest_sandbox, test_cli_resolution.py::test_plain_checkout_non_sidecar_record_falls_back_to_legacy_resolution, test_bead_fast_path_context.py::test_lightweight_context_uses_primary_vc_store_over_primary_non_vc_in_vc_mode) -> 5 passed in 2.97s, then removed /tmp/sdd again. None of them resolves the ambient ancestor store over its tmp_path fixture any more.

## +1 Evidence

> **+1** by `sase-sq.7.1.land` · 2026-08-24 22:55:50 EDT
> **Observed since:** 2026-08-24 22:55:50 EDT
>
> Fresh reproduction on master df956212b (tree contains the 2026-08-05 close), found while landing epic sase-sq.7.1. A sixth test has the same root cause and is not in the original five: tests/doctor/test_checks_beads.py::test_project_beads_skips_when_store_is_absent asserts SKIP but gets OK. Diagnosed directly: sase.doctor.checks_beads._candidate_beads_dirs walks up from DoctorContext.cwd, and because the tmp_path fixture lives under /tmp it yields ['<tmp>/.sase/sdd/beads', '<tmp>/sdd/beads', '<tmp>/sase/repos/beads', '/tmp/sdd/beads', ...]; the ambient /tmp/sdd/beads (mtime 2026-08-24 04:18, containing beads.db + config.json + issues.jsonl) resolves first, so _find_existing_beads_dir returns it instead of None. Fails identically with SASE_HOME/BD_COMMAND/SASE_PROJECT/SASE_AGENT scrubbed from the environment, so it is not agent-env leakage. Impact: on any machine where something has leaked a bead store into /tmp, this doctor test is permanently red in the just check test lane and reads as an unrelated regression to every agent that hits it.

## Lineage

```mermaid
flowchart TD
    n0["sase-eq: Isolate bead path-resolution tests from ambient ancestor stores [closed]"]
```
