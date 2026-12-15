# Bead: sase-m9 — Supervisor-owned procs and the sase shell model

[Bead Pages](../README.md) / sase-m9

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.01x](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.01x.md) · **Assignee:** `sase-m9.land`
**Created:** 2026-08-14 19:16:40 EDT · **Closed:** 2026-08-16 14:48:34 EDT
**Plan:** [202608/supervised\_proc\_shells.md](https://github.com/sase-org/sase--plans/blob/main/202608/supervised_proc_shells.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/supervised_proc_shells.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-ne][2] | carries a DISCOVERED ISSUE note for the sibling defect in the same file: active_monitor_for_lane and monitor_blocking_start_for_lane (src/sase/monitor/store.py:143,165) do one full proc-store read per candidate. Both defects live on the... |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/supervised_proc_shells.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ne/README.md

<!-- sase:links:end -->

## Description

Every durable proc is detached and supervisor-owned, monitors are a proc-shell facade, ACE owns no proc execution, and SASE presents one coherent agent-and-shell taxonomy.

## Notes

[2026-08-15T22:26:45Z · sase-mc.5.land] DISCOVERED ISSUE: Proposed by phase sase-mc.5.2 and reproduced by land agent on current master 3b810036f: sase monitor show g6g21192dysz --all-lines crashes in list_monitors with ValueError because ace-run artifact 20260815145837 has agent_family_role=monitor but no monitor_id. This is unrelated to provider disabling and causally belongs to the active supervisor-owned proc/monitor-facade epic; monitor listing/show must tolerate or correctly classify legacy/malformed monitor-role artifacts.

[2026-08-15T22:38:23Z · sase-me--1] DISCOVERED ISSUE: Independently reproduced while finishing task sase-me on current master 5b4d5b3c6: sase monitor show vhy8mhvgd48q --all-lines crashes in list_monitors with ValueError because ace-run artifact 20260815145837 is not a monitor member. This blocks retained-log inspection for a completed monitor and corroborates the existing malformed monitor-role artifact report; causal owner is the active supervisor-owned proc/monitor-facade epic.

[2026-08-16T17:47:41Z · sase-n7.land] DISCOVERED ISSUE: monitor lane helpers do one full proc-store read per candidate record. src/sase/monitor/store.py:143 active_monitor_for_lane and :165 monitor_blocking_start_for_lane both loop over _monitor_records(project_name) and call should_reconcile_dead_supervisor(monitor) per candidate with no shared snapshot, so each candidate re-reads and re-parses the whole proc store. This became expensive when sase-m9.2.1.4 (8b4635ad1 'feat(monitor): run monitors through the shared proc service') put proc_shell_owns() -- a full proc-store read via get_proc() -- inside that guard. Callers are CLI start/inspect paths: src/sase/monitor/start.py:322 and src/sase/main/monitor_handler.py:399, not the TUI list. The fix primitive already exists: epic sase-n7 added sase.procs.store.read_proc_snapshot() plus snapshot= kwargs on get_proc(), proc_shell_owns(), should_reconcile_dead_supervisor(), and reconcile_dead_supervisor(); the lane helpers just need to read one snapshot per pass and thread it through, exactly as reconcile_dead_supervisors_for_records() and list_monitors() now do. Measured shape on the author's real state before sase-n7: 147 monitor records x ~101 procs = 14,847 Proc.from_dict calls per pass. Proposed by bead sase-n7.2 and routed here by sase-n7.land because sase-m9 introduced the expensive guard.

[2026-08-16T18:48:34Z · sase-m9.land] LANDED epic sase-m9 (Supervisor-owned procs and the sase shell model).

VERIFIED (step 1). Read all three phases, both closed child epics and their phases, and every note in the tree (sase-m9.1/.1.1/.1.1.1-.3, sase-m9.2/.2.1/.2.1.1-.6 incl. repair epic .6.1-.3, sase-m9.3/.3.1/.3.1.1-.5), then checked the source and the epic's commits rather than the reports. Taxonomy (4280bc990, e923dcb5d, 2265f2618, 76356cf57): SaseAgentRef lives at src/sase/sase_agent.py:38, glossary carries Sase Agent/Sase Shell/Proc Shell/Agent Shell, and grep finds no 'agent lane' left in src/, docs/, or sase/memory/. Proc-shell platform (152268b59, 11072ba5d, 1e242aa8b, 8b4635ad1, ca93686a6, ffce3c842, 4ba7ee812): 'sase proc run -N/--shell' addresses named shells and the sase-core-rs floor sits at the published proc-lifecycle release. ACE ownership (07e254a42, 0835b38d2, 7d7581a21, 8c4840458, ac5d95810): src/sase/ops/ holds the durable operation contracts, ProcObserver is a read-only daemon-thread projection, 'sase proc run' has no -d/--detached, and the retired token still emits its suppressed diagnostic. The two AST conformance gates that keep this true - tests/test_proc_submission_static_invariants.py and tests/ace/tui/test_proc_producer_inventory.py - both pass, so no post-epic commit reintroduced a callable producer or a legacy proc kind. 215 monitor/proc/ops/observer tests pass on master a892dce3a.

Epic-bead notes resolved. The two 'sase monitor show ... --all-lines' ValueError reports (sase-mc.5.land, sase-me--1) are fixed by e38874024; re-ran 'sase monitor show' for g6g21192dysz, vhy8mhvgd48q and 2v69a1dn60aa on the host store - all exit 0. The sase-n7.land N+1 report is fixed by this landing (below).

INTEGRATED (step 2). Reviewed the 153 non-epic commits since 2026-08-14 19:16 EDT for code that should now use, duplicate, or conflict with what this epic added. One real gap, exactly as routed to this epic by sase-n7.land: epic sase-n7 added sase.procs.store.read_proc_snapshot() plus snapshot= kwargs and threaded them through reconcile_dead_supervisors_for_records() and list_monitors(), but the monitor lane helpers were left behind while sase-m9.2.1.4 (8b4635ad1) had put proc_shell_owns() - a full proc-store read - inside their per-candidate guard. Fixed as ccbcb3557: active_monitor_for_lane and monitor_blocking_start_for_lane now share one lazily-read ProcStoreSnapshot per scan, so a scan does one store read instead of one per candidate and a lane with no monitor member does none. Regression tests fail against the old ordering (8 reads vs 1). The same commit thread-scopes the shared proc-store read counter in tests/monitor/test_monitor_store_reconcile.py, because sase-n7.4 (39bdd6772) moved reconciliation onto asyncio.to_thread and a background pass could otherwise inflate those counters (the class filed as task sase-nj). Reviewed and found already integrated, not conflicting: 2a587fff7 (phantom running procs) builds on this epic's observer/projection model; 6d9db4c26 / 3f3f61d14 / 9fe82045d / 39bdd6772 are sase-n7 perf work on the same guard; 1d83e7a64 (Agent Lane -> Agent Node) extends this epic's taxonomy consistently. Verification: fmt, ruff, mypy, keep-sorted, feature-flag schema, pyscripts, test-waits, changelog, patch/stitch terminology, toobig, SASE validation and committed-plan validation all pass; test-scoped ran 1489 passed / 1 failed / 3 skipped.

FOLLOW-UP DISPOSITIONS. Fixed in-epic: sase-core-rs proc-lifecycle floor (4ba7ee812); settlement crash recovery (ca93686a6, ffce3c842); stale sase-m9.3.1.2 Symvision entry and the inventory-test formatting break; SASE_PROC_* test hermeticity, malformed monitor-row enumeration, and session-worker projection (e38874024, with task sase-ml closed on that evidence); the start-ack supervisor-pid contract (71061cead); the lane-helper N+1 (ccbcb3557). Routed to task beads: sase-m7 (+1, FORCE_COLOR/ANSI substring assertions), sase-ma (Models effort-picker PNG drift), sase-ll (in-agent 'sase monitor start' misparsing '.N' phase-worker names), sase-j0 (test-cost/flake-baseline gate debt), sase-ng (retire the dead in-process launch/cleanup bodies and the vestigial proc_callable parameter), sase-ne (reconcile's locked settle path still runs a full-history index query per candidate via get_monitor - deliberately left out of ccbcb3557, which changes only the proc-store read and leaves the injected get_monitor callable untouched). Routed to other active epics: the Artifacts/Beads select_entry_target visual failure to sase-m6. Not epic-attributable and left with their owners: the 03a session-worker-visibility note is superseded by the e38874024 overlay, and the 03a 'no agent artifacts found' monitor-start report was resolved by the successful in-agent monitor z2awr5avszsa. Declined to create anything new for the two standing full-lane flake classes (sase-mv/sase-j7, sase-n5, sase-n6) - all already have ready beads.

NOT VERIFIED. 'just check-full' cannot reach pytest right now: it and plain 'just check' fail repo-wide at lint(symvision) on five stale sase-na.2 epic-symbol entries (Justfile 334-338) owned by in-progress phase sase-na.3, and tests/test_bead/test_cli_golden.py::test_bead_cli_golden_contract[stats] fails deterministically because the golden is stale against the core bead CLI's new 'Flags:' row from epic sase-nb. Both are recorded on their causal active epics (sase-na by 044--1 and by me; sase-nb by sase-n7.land) and neither is attributable to sase-m9. The last full pytest lane on this epic's tree, xbfsm7s2nb5e, had zero sase-m9-attributable failures once the start-ack node was fixed. A monitored 'just test' is being handed off to close that gap; its follow-up will record the outcome here and reopen only if a failure lands on this epic. No sase-m9 --epic-symbol entries remain in the Justfile, so nothing expires at this close.

[2026-08-16T19:11:27Z · sase-m9.land--1] POST-CLOSE VERIFICATION (exhaustive lane evidence that could not be collected before the 2026-08-16T18:48:34Z close, because just check-full cannot reach pytest while lint(symvision) fails repo-wide on the stale sase-na.2 epic symbols owned by in-progress phase sase-na.3).

RUN: monitor k8tezynyarfn, 'just test' at master ccbcb3557 (this epic's integration commit), 2026-08-16T18:54:55Z -> 19:03:28Z, 8m31s of a 60m budget.
RESULT: 7 failed, 31353 passed, 10 skipped, 73 warnings in 450.03s. Exit 1.
VERDICT: ZERO failures attributable to epic sase-m9. Epic stays closed; no reopen.

PER-FAILURE ATTRIBUTION

  1-6. tests/test_file_panel.py -- 6 nodes: test_render_static_file_result_renders_content, test_display_linked_diff_renders_banner_and_raw_content, test_live_diff_renders_all_lines_and_posts_line_count, test_live_diff_timestamp_refresh_reuses_cached_body, test_file_panel_pathological_cap_posts_explicit_range, test_linked_diff_full_rerender_keeps_banner.
     OWNER: sase-nk (task, READY, filed 2026-08-16 by agent 045) -- exact semantic duplicate, corroborated with +1 rather than a new task.
     ROOT CAUSE (verified in source, not assumed): commit ce1ad41a1 'fix(ace): stop the file panel from losing the reader's scroll position' routed all 8 body renders in file_panel/_display.py through the new _update_body seam. _update_body (file_panel/_content.py:136) does call self.update(renderable), so PRODUCTION IS CORRECT and the defect is test-only. ce1ad41a1 updated tests/ace/tui/widgets/file_panel/* and tests/ace/tui/test_agents_zoom_panel_files.py but left tests/test_file_panel.py stale; its _make_render_panel() MagicMock records panel._update

… and 1671 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-m9.1](sase-m9.1.md) | Sase agent and shell taxonomy | ✓ closed | xlarge | 2026-08-14 | 0 | 0 |
| [sase-m9.2](sase-m9.2.md) | Unified proc-shell platform | ✓ closed | xlarge | 2026-08-14 | 1 | 0 |
| [sase-m9.3](sase-m9.3.md) | Supervisor ownership for every ACE proc | ✓ closed | xlarge | 2026-08-14 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-m9: Supervisor-owned procs and the sase shell model [closed]"]
    n1["sase-m9.1: Sase agent and shell taxonomy [closed]"]
    n2["sase-m9.1.1: Sase agent and shell taxonomy migration [closed]"]
    n3["sase-m9.1.1.1: Canonical sase-agent projection and compatibility aliases [closed]"]
    n4["sase-m9.1.1.2: Shell glossary and generated terminology surfaces [closed]"]
    n5["sase-m9.1.1.3: Monitor agent CLI language and compatibility [closed]"]
    n6["sase-m9.2: Unified proc-shell platform [closed]"]
    n7["sase-m9.2.1: Unified proc-shell platform [closed]"]
    n8["sase-m9.2.1.1: Atomic proc schema and lifecycle [closed]"]
    n9["sase-m9.2.1.2: One detached proc service and supervisor [closed]"]
    n10["sase-m9.2.1.3: Named proc-shell addressing and CLI [closed]"]
    n11["sase-m9.2.1.4: Family-attached monitor facade and settlement [closed]"]
    n12["sase-m9.2.1.5: Service cutover and compatibility verification [closed]"]
    n13["sase-m9.2.1.6: Finish and land the unified proc-shell platform [closed]"]
    n14["sase-m9.2.1.6.1: Make crash-boundary settlement recovery deterministic [closed]"]
    n15["sase-m9.2.1.6.2: Require the published proc lifecycle bindings [closed]"]
    n16["sase-m9.2.1.6.3: Re-audit, verify, and close sase-m9.2.1 [closed]"]
    n17["sase-m9.3: Supervisor ownership for every ACE proc [closed]"]
    n18["sase-m9.3.1: Supervisor ownership for every ACE proc [closed]"]
    n19["sase-m9.3.1.1: Durable operation and result contracts [closed]"]
    n20["sase-m9.3.1.2: Migrate patch and agent proc producers [closed]"]
    n21["sase-m9.3.1.3: Migrate remaining durable ACE producers [closed]"]
    n22["sase-m9.3.1.4: Read-only ACE proc observation [closed]"]
    n23["sase-m9.3.1.5: Detached-option retirement and invariants [closed]"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
    n2 --> n5
    n0 --> n6
    n6 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n7 --> n11
    n7 --> n12
    n7 --> n13
    n13 --> n14
    n13 --> n15
    n13 --> n16
    n0 --> n17
    n17 --> n18
    n18 --> n19
    n18 --> n20
    n18 --> n21
    n18 --> n22
    n18 --> n23
    n1 -.-> n6
    n3 -.-> n4
    n3 -.-> n5
    n6 -.-> n17
    n8 -.-> n9
    n9 -.-> n10
    n9 -.-> n11
    n10 -.-> n11
    n11 -.-> n12
    n14 -.-> n16
    n15 -.-> n16
    n19 -.-> n20
    n19 -.-> n21
    n20 -.-> n22
    n21 -.-> n22
    n22 -.-> n23
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-m9.1.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.1.1.1/README.md) | [sase-m9.1.1.1](sase-m9.1.1.1.md) | 1 |
| [bbugyi200.athena.sase-m9.1.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.1.1.2/README.md) | [sase-m9.1.1.2](sase-m9.1.1.2.md) | 1 |
| [bbugyi200.athena.sase-m9.1.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.1.1.3/README.md) | [sase-m9.1.1.3](sase-m9.1.1.3.md) | 1 |
| [bbugyi200.athena.sase-m9.1.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m9.1.1.land.md) | [sase-m9.1.1](sase-m9.1.1.md) | 1 |
| [bbugyi200.athena.sase-m9.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m9.2.md) | [sase-m9.2](sase-m9.2.md) | 0 |
| [bbugyi200.athena.sase-m9.2.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.2.1.1/README.md) | [sase-m9.2.1.1](sase-m9.2.1.1.md) | 2 |
| [bbugyi200.athena.sase-m9.2.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.2.1.2/README.md) | [sase-m9.2.1.2](sase-m9.2.1.2.md) | 1 |
| [bbugyi200.athena.sase-m9.2.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.2.1.3/README.md) | [sase-m9.2.1.3](sase-m9.2.1.3.md) | 1 |
| [bbugyi200.athena.sase-m9.2.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.2.1.4/README.md) | [sase-m9.2.1.4](sase-m9.2.1.4.md) | 1 |
| [bbugyi200.athena.sase-m9.2.1.5](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-m9.2.1.5.md) | [sase-m9.2.1.5](sase-m9.2.1.5.md) | 1 |
| [bbugyi200.athena.sase-m9.2.1.6.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.2.1.6.1/README.md) | [sase-m9.2.1.6.1](sase-m9.2.1.6.1.md) | 1 |
| [bbugyi200.athena.sase-m9.2.1.6.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.2.1.6.2/README.md) | [sase-m9.2.1.6.2](sase-m9.2.1.6.2.md) | 1 |
| [bbugyi200.athena.sase-m9.2.1.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m9.2.1.6.land.md) | [sase-m9.2.1.6](sase-m9.2.1.6.md) | 2 |
| [bbugyi200.athena.sase-m9.3.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m9.3.1.1.md) | [sase-m9.3.1.1](sase-m9.3.1.1.md) | 1 |
| [bbugyi200.athena.sase-m9.3.1.2](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-m9.3.1.2.md) | [sase-m9.3.1.2](sase-m9.3.1.2.md) | 1 |
| [bbugyi200.athena.sase-m9.3.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m9.3.1.3.md) | [sase-m9.3.1.3](sase-m9.3.1.3.md) | 1 |
| [bbugyi200.athena.sase-m9.3.1.4](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-m9.3.1.4.md) | [sase-m9.3.1.4](sase-m9.3.1.4.md) | 1 |
| [bbugyi200.athena.sase-m9.3.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m9.3.1.5.md) | [sase-m9.3.1.5](sase-m9.3.1.5.md) | 1 |
| [bbugyi200.athena.sase-m9.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.3.1.land/README.md) | [sase-m9.3.1](sase-m9.3.1.md) | 1 |
| [bbugyi200.athena.sase-m9.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-m9.land/README.md) | [sase-m9](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4280bc9`](https://github.com/sase-org/sase/commit/4280bc990c59dd3c2558af442673b0c037015281) | refactor(agents): introduce canonical SaseAgentRef projection | [sase-m9.1.1.1](sase-m9.1.1.1.md) | 2026-08-14 19:59:18 EDT |
| sase | [`e923dcb`](https://github.com/sase-org/sase/commit/e923dcb5d104705db58ffdf402309b85aac160b5) | feat(monitor)!: rename monitor CLI lane-facing language to agent | [sase-m9.1.1.3](sase-m9.1.1.3.md) | 2026-08-14 20:27:09 EDT |
| sase | [`2265f26`](https://github.com/sase-org/sase/commit/2265f2618c149e6c29cada008d8121c7544b9332) | refactor: rename agent lane surfaces to sase agents | [sase-m9.1.1.2](sase-m9.1.1.2.md) | 2026-08-14 21:01:45 EDT |
| sase | [`76356cf`](https://github.com/sase-org/sase/commit/76356cf57d71e7574350f003f15caea0f50d9c0d) | docs: align shell taxonomy wording | [sase-m9.1.1](sase-m9.1.1.md) | 2026-08-14 21:36:53 EDT |
| sase-core | [`sase-core@6d7000a`](https://github.com/sase-org/sase-core/commit/6d7000ac8d07638f9541666de1edc09dcfd8574e) | feat(procs): add proc-shell lifecycle operations | [sase-m9.2.1.1](sase-m9.2.1.1.md) | 2026-08-15 06:53:32 EDT |
| sase | [`11072ba`](https://github.com/sase-org/sase/commit/11072ba5d56ba1968bf7c2f16df38ab31ff92c38) | feat(procs): expose proc-shell lifecycle facade | [sase-m9.2.1.1](sase-m9.2.1.1.md) | 2026-08-15 06:54:25 EDT |
| sase | [`152268b`](https://github.com/sase-org/sase/commit/152268b597d070c653fe022e88c9370352e07a08) | feat(procs): route submits through one typed supervisor service | [sase-m9.2.1.2](sase-m9.2.1.2.md) | 2026-08-15 07:37:40 EDT |
| sase | [`1e242aa`](https://github.com/sase-org/sase/commit/1e242aa8b9e8c6c4bc4213fa84526378ec3512a2) | feat(procs): address named proc shells from the CLI | [sase-m9.2.1.3](sase-m9.2.1.3.md) | 2026-08-15 08:12:12 EDT |
| sase | [`8b4635a`](https://github.com/sase-org/sase/commit/8b4635ad13e8caa76a004adee92d41c4322fd43c) | feat(monitor): run monitors through the shared proc service | [sase-m9.2.1.4](sase-m9.2.1.4.md) | 2026-08-15 09:25:57 EDT |
| sase | [`6683d4b`](https://github.com/sase-org/sase/commit/6683d4bcc25c173a5a5903e1884271f0acb3f937) | docs: document named proc shell addressing | [sase-m9.2.1.5](sase-m9.2.1.5.md) | 2026-08-15 10:09:31 EDT |
| sase | [`ca93686`](https://github.com/sase-org/sase/commit/ca93686a65d1ad53ecf1c94d024658750f05bb27) | build(deps): require proc lifecycle core bindings | [sase-m9.2.1.6.2](sase-m9.2.1.6.2.md) | 2026-08-15 11:28:02 EDT |
| sase | [`ffce3c8`](https://github.com/sase-org/sase/commit/ffce3c842846352f6b39e66066fdd30aaf9cd193) | fix(procs): recover proc-shell settlement while waiting | [sase-m9.2.1.6.1](sase-m9.2.1.6.1.md) | 2026-08-15 11:28:41 EDT |
| sase | [`4ba7ee8`](https://github.com/sase-org/sase/commit/4ba7ee812573024d48b201d223c7cc075903b3b0) | build(deps): require provider-disable core floor | [sase-m9.2.1.6](sase-m9.2.1.6.md) | 2026-08-15 12:56:20 EDT |
| sase-core | [`sase-core@1ecbc8c`](https://github.com/sase-org/sase-core/commit/1ecbc8c54af83e069b26aca148e102774fde756d) | fix(notifications): preserve snooze microsecond timestamps | [sase-m9.2.1.6](sase-m9.2.1.6.md) | 2026-08-15 13:22:27 EDT |
| sase | [`07e254a`](https://github.com/sase-org/sase/commit/07e254a42073f3367bba23b1beb893ad72f92635) | feat(ops): add durable operation contracts and producer inventory | [sase-m9.3.1.1](sase-m9.3.1.1.md) | 2026-08-15 16:39:31 EDT |
| sase | [`0835b38`](https://github.com/sase-org/sase/commit/0835b38d24fb0316d23e664b2d3d7a0ee079c49c) | feat(ace): migrate Patch and agent producers to durable argv | [sase-m9.3.1.2](sase-m9.3.1.2.md) | 2026-08-15 18:40:26 EDT |
| sase | [`7d7581a`](https://github.com/sase-org/sase/commit/7d7581a21cc7e3418979f09b2b17c8ec0daba0f6) | feat(ace): migrate remaining durable producers | [sase-m9.3.1.3](sase-m9.3.1.3.md) | 2026-08-15 18:56:54 EDT |
| sase | [`8c48404`](https://github.com/sase-org/sase/commit/8c48404581cabc8b49f1534ef4e64f542363141d) | feat(ace): observe durable procs read-only | [sase-m9.3.1.4](sase-m9.3.1.4.md) | 2026-08-15 21:06:05 EDT |
| sase | [`ac5d958`](https://github.com/sase-org/sase/commit/ac5d95810fc70758d6855d6012d828d9e73bcfb2) | feat(cli)!: retire detached proc mode | [sase-m9.3.1.5](sase-m9.3.1.5.md) | 2026-08-15 22:02:33 EDT |
| sase | [`05b497c`](https://github.com/sase-org/sase/commit/05b497c3022690161640ecfce2e495fb10db93c8) | docs: describe task-triage launches as unattributed procs | [sase-m9.3.1](sase-m9.3.1.md) | 2026-08-15 22:35:17 EDT |
| sase | [`ccbcb35`](https://github.com/sase-org/sase/commit/ccbcb3557e48cdc2cab9c5b70bec05bebcb0652d) | perf(monitor): share one proc-store snapshot per lane scan | [sase-m9](README.md) | 2026-08-16 14:44:29 EDT |
