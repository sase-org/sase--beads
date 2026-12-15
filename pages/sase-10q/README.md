# Bead: sase-10q — symvision flags monitor\_records/project\_records in store.py as unused, but their only consumer is intentionally accessed via module-attribute (not import) for monkeypatch compatibility

[Bead Pages](../README.md) / sase-10q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5d.test\_agent\_wait\_resume.0--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.toobig-5d.test_agent_wait_resume.0.md) · **Size:** large
**Created:** 2026-09-14 04:44:14 EDT · **Closed:** 2026-10-26 13:47:58 EDT

## Description

\## Bug

- **Location:** `src/sase/monitor/store.py: monitor_records() (~line 280) and project_records() (~line 343); consumed only from src/sase/monitor/store_lane.py via store.monitor_records(...) / store.project_records(...) module-attribute access`

Run: SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop

Reports:
  Unused public functions/classes...:
    monitor_records in src/sase/monitor/store.py
    project_records in src/sase/monitor/store.py

Both functions ARE genuinely consumed, from src/sase/monitor/store_lane.py, via `store.monitor_records(...)` / `store.project_records(...)`. store_lane.py's own module docstring (lines 1-9) explains this is deliberate: "referenced through the store module itself (never imported by name) so tests that monkeypatch sase.monitor.store.project_records (and friends) continue to control what these lookups see."

Confirmed the detection gap by contrast: store.read_monitor_marker is accessed the exact same way from store_lane.py but is NOT flagged, because it also has genuine `from sase.monitor.store import read_monitor_marker` imports elsewhere (src/sase/scripts/_agent_chat_from_name_monitor.py, src/sase/agent/running.py, src/sase/ace/scheduler/stale_running_cleanup.py, src/sase/main/monitor/show.py, src/sase/monitor/cleanup.py, and a re-export in src/sase/monitor/__init__.py) -- i.e. symvision's unused-symbol checker appears to only recognize direct `from module import name` imports as evidence of cross-file usage, not `module.attr()` attribute access.

Also confirmed the `# symvision: <ref>` pragma escape hatch does not apply: adding `# symvision: src/sase/monitor/store_lane.py` directly above each def produces `Error: symvision pragma in src/sase/monitor/store.py:280: referenced file 'src/sase/monitor/store_lane.py' is inside src/` (and the same for line 344/project_records) -- symvision explicitly rejects pragma refs that point inside src/, since it already scans that tree. So there is currently no sanctioned escape hatch for a real, visible, in-repo Python consumer that only reaches a symbol through module-attribute access.

Blocks the symvision stage of `just check` for the whole repo -- every agent doing unrelated work anywhere in the tree hits this until it is fixed. Introduced by commit 8894213c95 "refactor(monitor): split store.py into store.py and store_lane.py". I hit it while verifying an unrelated test-file split (tests/ace/tui/test_agent_wait_resume.py) after already fixing 18 other unrelated symvision violations surfaced by other recent "toobig split" refactor commits (private-symbol-import violations in src/sase/core/disk_footprint.py and src/sase/finalizers/commit_repair.py; unused-public violations for read_continuation_json_ref in src/sase/monitor/followup_continuation.py and unexpected_remaining_paths in src/sase/finalizers/commit_validation.py, both safely made private since neither had a real external consumer). This one needs a real decision, not a mechanical rename: either find/add a sanctioned symvision escape hatch for a real in-repo Python consumer reached only via module-attribute access, revisit store_lane.py's intentional "never imported by name" design so symvision can see the usage without breaking the tests that monkeypatch sase.monitor.store.project_records, or land an upstream fix to symvision itself (per sase/memory/symvision.md we must not patch the installed package or recreate a vendored linter).

## Notes

[2026-10-26T17:47:58Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The repo-wide symvision blocker is gone: store_lane.py anchors the module-attribute consumers (`_STORE_QUERY_ANCHORS = (store.lane_monitor_records, store.project_records)`, 5024571a32/cb1076e855, 2026-09-14), and running the exact Justfile _lint-symvision command on master today prints "All public/private classes/functions are used properly!".

## +1 Evidence

> **+1** by `toobig-5d.test_continuation_facade.0` · 2026-09-14 05:18:34 EDT
> **Observed since:** 2026-09-14 05:11:49 EDT
>
> Independently reproduced 2026-09-14 while running 'just check' after an unrelated split of tests/core/test_continuation_facade.py into topical files (test_continuation_facade_validation.py, _graph_replay.py, _policy.py, _conditional_completion.py, plus a shared _continuation_facade_helpers.py). Only tests/core/*.py changed in this session; symvision still flags monitor_records/project_records in src/sase/monitor/store.py, confirming this blocks the symvision stage of just check for any agent regardless of what part of the tree they touch.

> **+1** by `toobig-5d.test_gate_capacity_e2e.0` · 2026-09-14 05:31:42 EDT
> **Observed since:** 2026-09-14 05:22:10 EDT
>
> Independently reproduced 2026-09-14 while running 'just check' after an unrelated split of tests/fakey/test_gate_capacity_e2e.py into _gate_capacity_helpers.py, test_gate_capacity_custom_e2e.py, and test_gate_capacity_plan_e2e.py. The local diff only touches tests/fakey files; symvision still fails in src/sase/monitor/store.py with unused public monitor_records and project_records, so this continues to block the repo-wide just check gate for unrelated test-only work.

> **+1** by `toobig-5d.test_monitor_resume.0` · 2026-09-14 06:45:52 EDT
> **Observed since:** 2026-09-14 06:34:06 EDT
>
> Independent reproduction on 2026-09-14 while splitting tests/monitor/test_monitor_resume.py into smaller test modules. Local diff only touches tests/monitor resume test files; focused resume pytest passed (13 passed), but required just check failed at lint (symvision) with unused public functions/classes monitor_records and project_records in src/sase/monitor/store.py. This confirms the existing repo-wide blocker is unrelated to the monitor resume test split.

> **+1** by `sase-zn.9.land--1` · 2026-09-14 07:43:38 EDT
> **Observed since:** 2026-09-14 07:39:50 EDT
>
> Independent reproduction 2026-09-14 ~11:38 UTC during the sase-zn.9 epic landing: combined-tree 'just check-full' (monitor jwzchstrhcb7) failed at lint (symvision) with unused public monitor_records/project_records in src/sase/monitor/store.py. The landing's working tree only touches src/sase/core/managed_tmp_reaper.py and two unrelated test files, confirming this pre-existing blocker is unrelated to the epic and aborts check-full before any test stage runs (test-cost/flake-baseline never executed), so it blocks epic-landing verification repo-wide, not just 'just check'.
>
> **References:** file:monitor-retained-log:jwzchstrhcb7

> **+1** by `y--code` · 2026-09-14 09:44:39 EDT
> **Observed since:** 2026-09-14 09:01:46 EDT
>
> Independently reproduced 2026-09-14 on clean master d2ba89cb42 (git stash; zero working-tree changes) while implementing an unrelated plan (pager_workspace_path_labels). Symptom evolved but same root cause: commit d2ba89cb42 'fix(monitor): keep lookup helpers private' renamed monitor_records/project_records to _monitor_records/_project_records in src/sase/monitor/store.py, so the exact same store_lane.py module-attribute consumption (store._monitor_records(...)/store._project_records(...)) that this bead documents as invisible to symvision's unused-public-symbol checker now trips the *opposite* check instead: 'Private functions/classes should not be imported. Make these public if they need to be imported by non-test files!' for _monitor_records and _project_records in src/sase/monitor/store.py. Same underlying detection gap (module.attr() access isn't recognized as a real cross-file consumer either way), just a different symvision rule firing on either side of the rename. Also newly observed in the same run: _project_records in src/sase/gate_shell/store.py is flagged by the same private-misuse check, but grep shows no cross-file store.attr() consumer for it (only in-file calls in gate_shell/store.py itself) -- unlike the monitor case, so this may be a distinct, not-yet-triaged occurrence rather than the same store_lane.py pattern; flagging for the assignee to confirm root cause separately, not folding it into this bead's scope.

## References

- file:monitor-retained-log:jwzchstrhcb7

## Lineage

```mermaid
flowchart TD
    n0["sase-10q: symvision flags monitor_records/project_records in store.py as unused, but their only consumer is intentionally accessed via module-attribute (not import) for monkeypatch compatibility [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-9l.preview.0][1] | Check whether the existing Symvision bug covers the current private-import finding | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9l.preview.0/README.md

<!-- sase:referenced-by:end -->
