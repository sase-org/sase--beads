# Bead: sase-12n — just check fails at lint (pyscripts): tools/sase\_bead references violate closer-dir rule

[Bead Pages](../README.md) / sase-12n

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mp--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mp.md) · **Size:** small
**Created:** 2026-09-18 05:54:06 EDT · **Closed:** 2026-10-26 13:51:23 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17b][1] | Earlier Rule 2 closer-dir instance for a different tool (tools/sase_bead); same gate, distinct remediation target |
| related | [bead:sase-17c][2] | Earlier Rule 2 closer-dir instance for a different tool (tools/sase_bead); same gate, distinct remediation target |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17b/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17c/README.md

<!-- sase:links:end -->

## Description

just check failed in this workspace at lint (pyscripts). The command reached tools/pyscripts-260801 and emitted Rule 2 closer-dir errors because tools/sase_bead is referenced from six tests under tests/ace/tui even though tests/ace/tui/tools/ exists: tests/ace/tui/actions/test_prompt_config_hub_open.py, tests/ace/tui/actions/test_prompt_memory_panel_open.py, tests/ace/tui/modals/test_memory_panel_adapter.py, tests/ace/tui/test_memory_panel_catalog.py, tests/ace/tui/widgets/test_agent_display_header_summary_lanes.py, and tests/ace/tui/widgets/test_prompt_memory_panel_entry.py. My notification-backlog change did not touch those files or tools/sase_bead; focused notification tests passed.

---

\## CI failure

- **Node:** `tools/pyscripts-260801::Rule 2 tools/sase_bead closer-dir references`

This is a deterministic static lint failure, not a runtime/flaky test: just check stopped before pytest at lint (pyscripts), and the reported Rule 2 path relationships are fixed by the repository tree rather than timing.

## Notes

[2026-09-20T16:38:33Z · sase-12z.5.land] NO LONGER REPRODUCES at master 624a29ea7 (2026-09-20, checked by the sase-12z.5 land agent on athena, workspace sase_29). 'just _lint-pyscripts' runs tools/pyscripts-260801 to completion and prints 'All scripts/ and tools/ directories are valid!', and 'sase tool run check' shows a green 'lint (pyscripts)' stage. The Rule 2 closer-dir errors depended on tests/ace/tui/tools/ existing; that directory no longer exists in the tree, so tools/sase_bead references from tests under tests/ace/tui are no longer closer-dir violations. This also resolves the DISCOVERED ISSUE note on epic sase-12z, which reported the same rule firing for tools/fix_tui_screenshots, tools/run_pytest and tools/render_visual_snapshot_failure_report. Left open rather than closed because I did not identify the commit that removed the directory and there is no regression guard preventing it from coming back; triage may want one.

[2026-10-26T17:51:23Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 4b3699f0dc (2026-09-24, "ignore cache-only script directories in pyscripts lint") fixed the root cause. With an untracked tests/ace/tui/tools/__pycache__ present in this workspace, "python tools/pyscripts-260801" still prints "All scripts/ and tools/ directories are valid!" (exit 0), and lint is green in Master Gate 40335100398 at HEAD.

## +1 Evidence

> **+1** by `0mo--code` · 2026-09-18 06:05:18 EDT
> **Observed since:** 2026-09-18 05:35:12 EDT
>
> Independent reproduction in workspace sase_25 while implementing quiet completed machine onboarding: main repo just check rebuilt linked sase_core_rs 0.34.50, passed fmt/keep-sorted/ruff/mypy/feature flags, then failed deterministically at lint (pyscripts) with Rule 2 closer-dir errors for tools/sase_bead references from the same six tests under tests/ace/tui. My diff touches machine-init planning/docs/tests and linked core review policy, not tests/ace/tui or tools/sase_bead.

> **+1** by `0n1--code` · 2026-09-18 14:01:39 EDT
> **Observed since:** 2026-09-18 13:49:25 EDT
>
> Independent reproduction during clan_single_member_status_label implementation verification on 2026-09-18 in workspace sase_26: just check passed fmt, keep-sorted, ruff, mypy, and feature flags, then failed deterministically at lint (pyscripts). tools/pyscripts-260801 reported Rule 2 closer-dir errors for tools/fix_tui_screenshots from tests/ace/tui/visual/_visual_capture.py, _visual_maintenance_cli.py, and test_fix_tui_screenshots.py, plus tools/run_pytest from tests/ace/tui/visual/_visual_maintenance.py, _visual_maintenance_run.py, and _visual_maintenance_types.py, because tests/ace/tui/tools/ exists. My diff touches clan status projection, focused clan/runner-slot tests, and docs/ace.md; it does not touch tests/ace/tui/visual or top-level tools references. This is deterministic static lint, not a flake.

> **+1** by `sase-zr.7.1.1.5.4.land` · 2026-09-19 07:53:21 EDT
> **Observed since:** 2026-09-19 07:37:53 EDT
>
> PROPOSED FOLLOW-UP from sase-zr.7.1.1.5.4.1 note #2, independently reproduced 2026-09-19 in workspace sase_11 while landing sase-zr.7.1.1.5.4: just _lint-pyscripts failed at tools/pyscripts-260801 Rule 2 closer-dir because tests/ace/tui/tools/ exists. Current failures: tools/fix_tui_screenshots from tests/ace/tui/visual/_visual_capture.py, _visual_maintenance_cli.py, test_fix_tui_screenshots.py; tools/run_pytest from _visual_maintenance.py, _visual_maintenance_run.py, _visual_maintenance_types.py; tools/render_visual_snapshot_failure_report from _visual_maintenance_run.py. This epic did not touch those files. Deterministic static lint, not a flake.

> **+1** by `0w--code` · 2026-09-19 11:48:23 EDT
> **Observed since:** 2026-09-19 10:43:52 EDT
>
> Independent reproduction 2026-09-19 in workspace sase_17 while implementing plan:202609/check_full_explicit_only.md: just check passed fmt, keep-sorted, ruff, mypy, and feature flags, then failed at lint (pyscripts). tools/pyscripts-260801 Rule 2 closer-dir: tools/fix_tui_screenshots from tests/ace/tui/visual/_visual_capture.py, _visual_maintenance_cli.py, test_fix_tui_screenshots.py; tools/run_pytest from _visual_maintenance.py, _visual_maintenance_run.py, _visual_maintenance_types.py; tools/render_visual_snapshot_failure_report from _visual_maintenance_run.py, because tests/ace/tui/tools/ exists. Confirmed on a stashed clean tree as well; this tale did not touch those files. Deterministic static lint, not a flake.

> **+1** by `sase-165.6.f0` · 2026-09-22 11:54:02 EDT
> **Observed since:** 2026-09-22 11:12:54 EDT
>
> Independent reproduction on master 7c763a2e7 during fix_ten_master_check_failures verification: sase tool run check stopped at lint (pyscripts) with 8 Rule 2 closer-dir errors for tools/fix_tui_screenshots, tools/run_pytest, and tools/render_visual_snapshot_failure_report referenced from tests/ace/tui/visual/*. This time the closer dir was NOT tracked: git ls-files tests/ace/tui/tools/ is empty and the directory held only an ignored __pycache__/ (likely materialized by local pytest runs). Removing that cache makes tools/pyscripts-260801 print All scripts/ and tools/ directories are valid. Impact: gate failure blocks check before the test lane on trees whose test runs created that cache; consider making Rule 2 ignore untracked/ignored directories.

## Lineage

```mermaid
flowchart TD
    n0["sase-12n: just check fails at lint (pyscripts): tools/sase_bead references violate closer-dir rule [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-5y.beads_navigation.0][1] | Need the candidate pyscripts report to check for semantic duplicate | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5y.beads_navigation.0/README.md

<!-- sase:referenced-by:end -->
