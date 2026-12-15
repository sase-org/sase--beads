# Bead: sase-on — Task-bead gate thresholds and stale-backlog cleanup

[Bead Pages](../README.md) / sase-on

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04x](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04x.md) · **Assignee:** `sase-on.land`
**Created:** 2026-08-17 11:47:54 EDT · **Closed:** 2026-08-17 16:15:44 EDT
**Plan:** [202608/task\_bead\_gate\_thresholds.md](https://github.com/sase-org/sase--plans/blob/main/202608/task_bead_gate_thresholds.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/task_bead_gate_thresholds.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/task_bead_gate_thresholds.md

<!-- sase:links:end -->

## Description

A ready task bead earns a TaskTriage gate only once it has at least `bead.task_triage.min_plus_ones` +1 reports, every gate already raised below that bar is canceled and its notification dismissed, and the sub-threshold remainder is swept by a new hourly chop that raises one multi-select BeadStaleCleanup gate as soon as `bead.task_triage.stale_cleanup_min_beads` beads have sat below the bar for `bead.task_triage.stale_after_days` days.

## Notes

[2026-08-17T18:21:24Z · sase-oo.land--1] DISCOVERED ISSUE: 'just symvision' (and therefore 'just check') is currently red on master 88a840063 because four of this epic's own Justfile --epic-symbol entries are now unnecessary: sase-on(create_bead_stale_cleanup_gate), sase-on(get_task_triage_stale_after_days), sase-on(get_task_triage_stale_cleanup_min_beads), and sase-on(stale_task_bead) each fail with 'symbol is already properly used. Remove this unnecessary --epic-symbol entry.' The wiring landed in b34d0d3b6 (withhold TaskTriage gates below a configurable +1 bar) and 671eea0cc (close reviewer-selected beads from the BeadStaleCleanup gate), so the exemptions became stale as soon as those phases landed rather than at epic close. Found by the land agent for epic sase-oo while running the post-close 'just symvision' confirmation; no sase-oo entries exist and nothing else in the whitelist fails. Whoever lands this epic should drop those four lines (see the Symvision epic-whitelist policy in sase/memory/symvision.md); a mid-epic phase could also drop them now to un-red the shared gate.

[2026-08-17T18:30:00Z · toobig-2y.split_file.tests.history.test_prompt_placeholders.0--1] DISCOVERED ISSUE (corroboration): independently reproduced at 2026-08-17T18:27Z on workspace sase_18 — an unrelated tests-only change (splitting tests/history/test_prompt_placeholders.py) had its mandatory 'just check' go red at lint (symvision) on the same four entries: sase-on(create_bead_stale_cleanup_gate), sase-on(get_task_triage_stale_after_days), sase-on(get_task_triage_stale_cleanup_min_beads), sase-on(stale_task_bead), Justfile lines 332-335. All four now have real non-test consumers in src/sase/scripts/sase_chop_bead_stale_cleanup.py. Second agent blocked by this in under 10 minutes, so the shared gate is actively costing unrelated agents; dropping the four lines mid-epic (rather than waiting for land) would un-red it now.

[2026-08-17T20:15:44Z · sase-on.land--2] VERIFIED (steps 1-2 of the landing).

PHASES: all five of sase-on.1..5 closed with resolution done; every child note read and confirmed addressed.

CODE VERIFIED at HEAD 423669549 against what each phase reported: the bead.task_triage config block (min_plus_ones=1, stale_after_days=7, stale_cleanup_min_beads=10) with fail-open accessors in src/sase/bead/config.py and matching entries in src/sase/config/sase.schema.json; shared predicates task_gate_suppressed/stale_task_bead in src/sase/bead/task_triage_policy.py; suppression plus cancel (reason task_bead_below_plus_one_threshold) wired into src/sase/scripts/sase_chop_bead_task_triage.py; the BeadStaleCleanup gate kind end to end (spec/preview/response/validation/adapter, panel 'beads', auto_policy forbidden); the close_bead_stale_cleanup host effect grouped per project through bead_store_mutation; the hourly bead_stale_cleanup chop in src/sase/scripts/sase_chop_bead_stale_cleanup.py registered in default_config.yml housekeeping (timeout 2m) and in pyproject [project.scripts]; the shared enabled-project inventory in src/sase/scripts/_bead_gate_projects.py used by BOTH chops; BeadStaleCleanup present in notifications/priority.py and notification_gates/debug.py; docs in configuration.md, axe.md, beads.md, notifications.md. Epic commits: 3cfc5ddf4, b34d0d3b6, 671eea0cc, 9f5147be3, 8c63f5e12, 423669549.

INTEGRATION reviewed against the 13 non-epic commits landed since 3cfc5ddf4: no conflicts and no duplication. The completion catalog (aca2b7ac6) enumerates no gate kinds or chops; the merged-config cache fix (5e58fb1c8) is compatible with the new fail-open accessors; the glossary work (5ccb38d72/eaafcbe72/f6d757e2c/a383212a2) and the root -f/-F feature-flag options (f5565edda) do not touch bead triage. BeadStaleCleanup correctly stays out of ace/tui _GATE_TAB_ACTIONS because it declares panel 'beads', exactly like BeadSnooze.

EPIC SYMBOLS: both DISCOVERED ISSUE notes (stale sase-on --epic-symbol Justfile lines) are resolved — dropped in 9f5147be3, then again in 423669549 after the glossary rebase reintroduced them. 'sase bead epic-symbols sase-on' reports none, re-confirmed immediately before this close.

FOLLOW-UP TRIAGE, all five PROPOSED FOLLOW-UP notes: (a) sase-on.2, flag bead sase-om lacked a registry definition — RESOLVED, src/sase/feature_flags/registry.py now defines completion_refresh_on_update; (b) sase-on.2, 'sase init memory --check' drift — RESOLVED, just validate green on all five checks; (c) sase-on.3, validate_sase_core_rs schema 5 vs 6 — RESOLVED by commit 24936ffee (also tracked as closed task sase-oq); (d) sase-on.5, stale sase-op.3 epic-symbols — RESOLVED by re-keying those Justfile lines to still-open epic sase-op; (e) sase-on.1, test_logs_pane flake — already-tracked baselined debt owned by closed bead sase-jb with the mechanism owned by in-progress epic sase-j7, so recorded as a supplementary note on sase-jb rather than a +1, because sase-jb names its reopen bar as 'needs de-baselining or starts failing outside the parallel lane' and this was the ordinary parallel-lane symptom it is baselined for. No new task bead was warranted for any of the five.

LAND GATE: 'just check-full' at 423669549 (monitor j529c27q5gye) passed every lint gate — fmt, keep-sorted, ruff, mypy, feature flags, pyscripts, test waits, changelog, patch/stitch terminology, symvision, toobig, SASE validation, committed plans — and the suite ran 32563 passed / 13 skipped with ONE failure: tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet, on the post-exit assertion 'all(worker.is_finished for worker in app.workers)'. That failure is what turned test-cost and therefore check-full red. JUDGED NOT CAUSED BY THIS EPIC, on four pieces of evidence: this epic's commits touch zero src/sase/ace/** files and zero ACE tests; the node passes 1/1 alone and 5/5 as a whole module; co-running this epic's new bead/chop tests with tests/test_ace_testing.py passes (94 passed); and the failing run's own global leak detector reported 0 poisoning changes across 0 tests. 'just test-contention -- tests/test_ace_testing.py' additionally tallied 0 failures across 3 repeats, which says the trigger is cross-file whole-suite interaction rather than load on that file. It is a first-sighting flake — not in tests/reproducible_flake_baseline.txt and no prior failure record exists for the node — so it is filed as ready task sase-oz (size large, RELATED notes to retired umbrella sase-ct, epic sase-j7, shape-siblings sase-og/sase-oe, and prior-art commit 2959d3992), and recorded as a DISCOVERED ISSUE on epic sase-j7 whose acceptance covers this class.

An earlier check-full attempt (monitor ac42h7qnvwgr) is not a second data point: it passed every gate through 'committed plans' and was then killed by a 20m idle timeout inside the output-captured test-cost step, not by a red.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-on.1](sase-on.1.md) | Threshold config and TaskTriage suppression | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-on.2](sase-on.2.md) | BeadStaleCleanup gate contract | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-on.3](sase-on.3.md) | BeadStaleCleanup host effects | ✓ closed | small | 2026-08-17 | 1 | 1 |
| [sase-on.4](sase-on.4.md) | bead\_stale\_cleanup chop | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-on.5](sase-on.5.md) | Documentation sweep and full verification | ✓ closed | small | 2026-08-17 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-on: Task-bead gate thresholds and stale-backlog cleanup [closed]"]
    n1["sase-on.1: Threshold config and TaskTriage suppression [closed]"]
    n2["sase-on.2: BeadStaleCleanup gate contract [closed]"]
    n3["sase-on.3: BeadStaleCleanup host effects [closed]"]
    n4["sase-on.4: bead_stale_cleanup chop [closed]"]
    n5["sase-on.5: Documentation sweep and full verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n4
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-on.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-on.1/README.md) | [sase-on.1](sase-on.1.md) | 1 |
| [bbugyi200.athena.sase-on.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-on.2/README.md) | [sase-on.2](sase-on.2.md) | 1 |
| [bbugyi200.athena.sase-on.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-on.3/README.md) | [sase-on.3](sase-on.3.md) | 1 |
| [bbugyi200.athena.sase-on.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-on.4/README.md) | [sase-on.4](sase-on.4.md) | 1 |
| [bbugyi200.athena.sase-on.5](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-on.5.md) | [sase-on.5](sase-on.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3cfc5dd`](https://github.com/sase-org/sase/commit/3cfc5ddf48b48dbbc7f379fd8ef46c3586543660) | feat(gates): add BeadStaleCleanup notification gate contract | [sase-on.2](sase-on.2.md) | 2026-08-17 12:35:24 EDT |
| sase | [`b34d0d3`](https://github.com/sase-org/sase/commit/b34d0d3b6d85a821c7aac94e422e486eda77ae80) | feat(bead): withhold TaskTriage gates below a configurable +1 bar | [sase-on.1](sase-on.1.md) | 2026-08-17 12:39:35 EDT |
| sase | [`671eea0`](https://github.com/sase-org/sase/commit/671eea0ccf6093840c99fbaf2071c14018b63c30) | feat(bead): close reviewer-selected beads from the BeadStaleCleanup gate | [sase-on.3](sase-on.3.md) | 2026-08-17 13:07:10 EDT |
| sase | [`9f5147b`](https://github.com/sase-org/sase/commit/9f5147be365219e79fd4a3a85128c939e2cc5e00) | feat(axe): add hourly bead\_stale\_cleanup chop | [sase-on.4](sase-on.4.md) | 2026-08-17 13:48:55 EDT |
| sase | [`8c63f5e`](https://github.com/sase-org/sase/commit/8c63f5e121069b264f75863ff57a43d1d80de153) | docs(beads): document task-triage thresholds and stale-cleanup rollout | [sase-on.5](sase-on.5.md) | 2026-08-17 14:17:28 EDT |
| sase | [`4236695`](https://github.com/sase-org/sase/commit/423669549dafc56db81051a6de57c93b8d7384c0) | chore: drop resolved sase-on epic-symbol whitelist leftovers | [sase-on.5](sase-on.5.md) | 2026-08-17 14:45:30 EDT |
