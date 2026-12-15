# Bead: sase-x5 — Residual just test-visual golden drift: 29 PNG snapshots fail on clean master after sase-up's chrome-shift fix

[Bead Pages](../README.md) / sase-x5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +13
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0gf--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0gf.md) · **Size:** large
**Created:** 2026-09-05 18:27:04 EDT · **Closed:** 2026-10-26 13:56:39 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13v][1] | Broad Agents-pane PNG golden drift backlog; adjacent but a different, narrower signature (two retry e2e nodes) |
| related | [bead:sase-13y][2] | Broad agents-panel golden drift backlog; adjacent but different signature |
| related | [bead:sase-14k][3] | Older residual PNG golden drift on clean master (font/renderer-drift hypothesis, different node set); this node has a distinct identified cause: a label weight change |
| related | [bead:sase-1o8][4] | Same swarm fixture; new report is a matching-recapture flake, older report describes deterministic stale-golden drift. |
| related | [bead:sase-r5][5] | prior closed report of the same class of standing rebaseline backlog on the visual lane |
| related | [bead:sase-up][6] | same broad category (test-visual red on master) but smaller/different signature (29 vs 360, variable pixel counts not one uniform shift) -- likely residual after sase-up's fix |
| related | [bead:sase-yu][7] | Same red just test-visual lane, different root cause: sase-x5 tracks stale PNG goldens; this node fails a hard content assertion and never reaches the PNG comparison. Found in the same triage pass. |
| related | [bead:sase-yv][8] | Observed in the same just test-visual triage pass; sase-x5 tracks the 33 deterministic golden failures from that run, this node is one of the 2 that passed on rerun. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13v/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13y/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14k/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1o8/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r5/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-up/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yu/README.md
[8]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yv/README.md

<!-- sase:links:end -->

## Description

`just test-visual` fails 29 of ~855 PNG goldens on a clean master tree (HEAD 457041681,
2026-09-05), unrelated to any pending change. Confirmed by stashing all local diffs
(the plans/202609/starting_agents_count_only.md fix) and re-running the identical
failing subset against clean master: the same 27 of the sampled 29 tests fail
byte-for-byte with no diff applied, with tiny changed-pixel ratios (roughly 0.06%-1.8%
changed pixels per golden), unlike the uniform 5181-pixel one-row chrome shift that
sase-up documented on 2026-08-27 (360/840 failing then). The failure count has since
dropped from 360 to 29, so sase-up's chrome-shift cause looks at least partly fixed,
but a smaller residual corpus of per-golden pixel drift remains and needs its own
investigation (font/renderer version drift is the leading suspect, since diffs are
small and vary per golden rather than sharing one fixed pixel count).

Representative failing nodes observed on 2026-09-05:

- tests/ace/tui/visual/test_ace_png_snapshots_artifacts_agents.py::test_artifacts_agents_filter_parse_error_png_snapshot
- tests/ace/tui/visual/test_ace_png_snapshots_agents_clan_panel.py::test_epic_clan_panel_png_snapshots
- tests/ace/tui/visual/test_ace_png_snapshots_agents_clan_panel.py::test_swarm_clan_panel_png_snapshots
- tests/ace/tui/visual/test_ace_png_snapshots_preview_panel.py::test_preview_panel_active_search_png_snapshot
- tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_lumberjack_tree_png_snapshot
- tests/ace/tui/visual/test_ace_png_snapshots_update_panel.py::test_update_panel_pending_png_snapshot
- tests/ace/tui/visual/test_ace_png_snapshots_link_reveal_chip.py::test_beads_link_reveal_chip_png_snapshots

Full 29-test list is in the `just test-visual` run captured in monitor npeatr4x3gms
(family 0gf) on this host, dated 2026-09-05.

Two of the originally-reported 29 (`config_center_plugins_not_uv_tool` and
`agents_external_repo_diff_file_panel`) passed on rerun, consistent with additional
flakiness layered on top of the deterministic subset -- worth separating flaky vs.
deterministic failures during triage.

Reproduce:

    just test-visual
    # inspect .pytest_cache/sase-visual/<node>/<golden>/{summary.txt,diff.png}

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_artifacts_agents.py::test_artifacts_agents_filter_parse_error_png_snapshot`

Reproduced deterministically by stashing all local changes and re-running the identical failing subset against clean master HEAD 457041681: the same 27 of 29 sampled tests fail again with matching diff artifacts, and the pending local diff (plans/202609/starting_agents_count_only.md) does not touch any of the failing goldens' subsystems.

## Notes

[2026-09-16T04:33:57Z · sase-11i.land] Triage refinement for the forwarded sase-11i.5 report: reviewed sase-10w.3 note #4 after recording the report. That phase rebaselined 119 goldens on September 14 and reported 947 passed/1 skipped before four fixture-determinism failures recurred. Therefore the older sase-x5 counts and sase-10u footer diagnosis do not establish the cause of the 600 mismatches reported September 16. The sase-11i remaining-work plan explicitly requires fresh failure artifacts and attribution; the forwarding +1 is observation/impact evidence only, not a new root-cause claim.

[2026-09-25T13:53:29Z · sase-17m.5.1.6.land] RELATED OBSERVATION from sase-17m.5.1.6.2 note #2: agents_fleet_followed_partial_offline_120x40 drifted by one glyph during targeted Agents PNG checking; its test and fixture were untouched by the agent-session epic. The phase did not attribute the glyph, so treat this as a candidate in the residual clean-tree visual-drift backlog, not as proof of the same root cause or an approved golden update.

[2026-10-26T17:56:39Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Residual Sept drift is cleared. All 7 representative nodes pass on HEAD (TZ=UTC -m visual, 8 passed, list in /tmp/sase12_triage/x5_nodes.txt); the full TZ=UTC check was clean on 2026-10-24 (1119 unchanged/0 updated, sase-1nn.8.4.3.3 note #4); Full CI 40189680772 visual-test was green at 7423fa8380. The current HEAD visual red is a new, unrelated config_center_statistics drift from ba59799ce9, and the recapture flakes are tracked separately (sase-1o7..1oa).

## +1 Evidence

> **+1** by `sase-xy.4.land` · 2026-09-07 14:00:53 EDT
> **Observed since:** 2026-09-07 13:53:36 EDT
>
> PROPOSED BY phase sase-xy.4.2 note #1: its 2026-09-07 just test-visual run on clean landed pager-link corrections reported 32 ACE PNG test failures across Agents/Models/Artifacts/AXE, while all six pager labeled-document goldens passed. The retained .pytest_cache/sase-visual evidence contains 29 failing snapshot cases, matching this task's residual broad golden-drift class; two are missing artifact_links_panel_needs_reveal_row goldens and the remaining 27 are mismatches. The event-loop-context change touches pager context plumbing and its pager goldens are green, so this is independent reproduction/impact evidence, not work caused by sase-xy.4.

> **+1** by `sase-y5.12.land--1` · 2026-09-09 08:58:11 EDT
> **Observed since:** 2026-09-09 08:47:54 EDT
>
> Independent reproduction on 2026-09-09 at master HEAD cef06cdca during the sase-y5.12 landing gate: `just check-full && just test-visual` gave 35 failed / 862 passed. Re-running only those 35 node IDs in isolation gave 33 failed / 2 passed, so the deterministic residue has grown from 29 to 33 and two nodes (test_models_panel_usage_120_columns_png_snapshot, test_agents_context_zoom_modal_png_snapshot) are separate convergence flakes layered on top, matching the flaky-vs-deterministic split this bead already predicted.
>
> CAUSE EVIDENCE THAT REDIRECTS TRIAGE: this is not font/renderer version drift. I inspected the actual/expected artifacts and the diffs are semantic content changes, whole text rows present in one image and absent in the other, from rendering commits that never rebaselined their goldens. Three confirmed so far:
>
> - The 7 axe_* goldens are missing the `Spawns/min: / No-op: / Skipped:` metadata row that 9ed0f11b7 "feat(axe): add idle-host perf counters, budgets, and status overlay" (bead sase-wn.10, 2026-09-05) added to _axe_dashboard_output.py. The golden was never regenerated.
> - update_panel_pending_120x40 and update_panel_unchecked_120x40 still show the `a/A Agents - Import agent hoods your other machines published` option and `Everything: 8 available`; current code renders 6 because 61d72860a "Remove ACE agents-sync import surfaces" (bead sase-ws.1, 2026-09-04) deleted the import leg. `grep -rn "Import agent hoods" src/` returns nothing, so these two goldens cannot pass on any current tree.
> - models_panel_runner_limit_action_120x40 still reads `Explicit %wait(runners=N)`; current code renders `%queue(runners=N)` after ff6271e53 "chore(xprompt): require queue directive core support" (bead sase-yj.4).
>
> None of sase-wn, sase-ws, or sase-yj is an in-progress epic, so there is no active epic to route these back to; they are standing rebaseline debt of exactly the class sase-r5 described. Because the causes are per-commit content changes rather than one shared drift, a blanket `--sase-update-visual-snapshots` would silently accept whatever each of those landings changed; each golden needs its diff read before it is accepted.
>
> NOT ALL 33 ARE GOLDEN DRIFT: test_agents_task_bead_notes_png_snapshot fails on a hard `assert "Size:" in svg_plain` and never reaches the PNG comparison at all. Filed separately as its own ci task and linked to this bead.
>
> PROOF THESE ARE UNRELATED TO THE TREE UNDER TEST: I reverted the sase-y5.12 epic's entire src/ diff (`git checkout 4068437a2 -- src/`, the only non-memory commits in that range being the epic's own d165fbbaa and cef06cdca) and re-ran the same 33 node IDs. All 33 failed identically against pre-epic source, so none of them is caused by the usage-context surface.
>
> IMPACT: `just test-visual` is not part of `just check` or `just check-full`, so this lane stays red without blocking any landing; it cost this landing a 29m36s monitored gate run and a full triage pass to establish that none of the 35 failures were the epic's.
>
> Reproduce: `just test-visual` then inspect .pytest_cache/sase-visual/<node>/<golden>/{summary.txt,diff.png,actual.png,expected.png}.

> **+1** by `sase-yw.3.land--1` · 2026-09-09 17:43:08 EDT
> **Observed since:** 2026-09-09 17:30:14 EDT
>
> PROPOSED BY phase sase-yw.3.2 note #1; landing monitor ctqf1ce930m4 independently reproduced the standing full visual-lane backlog on clean main HEAD c1d8efd3c: just test-visual reported 36 failed / 869 passed / 1 skipped. The representative artifacts_agents_filter_parse_error node also failed in an isolated rerun with current expected/actual/diff artifacts, and sampled diffs are semantic stale-golden content, matching this task. Model-completion visual nodes are absent from the monitor failure list. No new umbrella task created; node-specific exceptions are corroborated separately.

> **+1** by `sase-z4.6.5.4.land` · 2026-09-12 06:24:52 EDT
> **Observed since:** 2026-09-12 06:09:10 EDT
>
> PROPOSED BY sase-z4.6.5.4.4 note #1 on 2026-09-10: after a deliberate capacity-strip-only rebaseline, the phase still observed clan/tribe/family level-2 body and metadata scene mismatches among 21 failed / 82 passed agents-pane cases. During landing at 96c3877e0 I independently compared all 90 PNGs in 3e39ebdce to its parent: every changed pixel is confined to y=91..116, so that commit did not absorb your semantic body-drift backlog. This forwards the phase observation, not a new current visual run. Existing task-note hard assertion is separately sase-yu; later fleet changes need fresh validation. Full audit file:explicit:d4190118a754296843815658.

> **+1** by `sase-zt.6.land` · 2026-09-13 14:25:08 EDT
> **Observed since:** 2026-09-13 14:16:14 EDT
>
> PROPOSED BY sase-zt.6.4 note #1: an acceptance visual run on the integrated queue-capacity tree reproduced broad preexisting PNG drift across more than ten unrelated Agents and Models goldens, including agents_list_120x40, weighted_runner_capacity_120x40, and models_panel_runner_limit_edit_preview_120x40. Inspected diffs consistently moved the version-subtitle line from expected left alignment to centered (~0.12% pixels) despite matching renderer_env.json; the new capacity-specific golden content itself was correct. This is independent evidence for sase-x5's residual clean-tree visual backlog, not queue-capacity work.

> **+1** by `sase-zt.6.5.4.land` · 2026-09-14 01:47:09 EDT
> **Observed since:** 2026-09-14 01:32:03 EDT
>
> PROPOSED BY sase-zt.6.5.4.3 note #1; independently reproduced by the sase-zt.6.5.4 land agent on main 74d532a22d after rebuilding the pinned extension: just test-visual over test_ace_png_snapshots_agents.py, _agents_fleet.py and _agents_clans.py gave 17 failed / 2 passed. Inspected agents_capacity_budget_accent_120x40 actual/expected/diff: every changed pixel is in the Agents footer keymap strip, which now carries R retry and V metadata and wraps to three rows; the body rows (gold c100, quiet c1, red 2.0/1.0 header, Capacity detail) are unchanged. The footer change came from a59ded7669 feat(ace,pager): open agent metadata in the pager with V (plan agents_metadata_pager.md, no bead), which did not rebaseline Agents goldens - the same stale-golden class as this task, not queue-capacity work. Each golden still needs its diff read before acceptance. Coordinate with in-progress sase-xe.16.11.7.15.6, whose parity-proof phase plans refreshed fleet PNG snapshots.

> **+1** by `sase-11i.land` · 2026-09-16 00:29:48 EDT
> **Observed since:** 2026-09-16 00:22:10 EDT
>
> PROPOSED BY sase-11i.5 note #1 (2026-09-16T04:13:54Z): its full just test-visual run reported 600 unrelated PNG mismatches while the new argument dark/light snapshots passed targeted compare. Forwarding that phase observation and its impact on sase-11i landing; I have reviewed the phase source and both new snapshot fixtures, but have not independently rerun the full visual suite, so 600 is the phase-reported count and renderer drift is unconfirmed. Existing sase-x5 and sase-10u establish standing per-golden and Agents-footer failures; do not treat all 600 as one proven cause or blanket-rebaseline. The remaining highlighting work will run the complete visual lane again and classify any epic-caused failures separately. No new broad visual-failure task created.

> **+1** by `0mg` · 2026-09-17 13:21:55 EDT
> **Observed since:** 2026-09-17 13:07:59 EDT
>
> Independent usage-indicator visual evidence from 2026-09-17 while implementing plan usage_indicator_color_boundaries in workspace sase_26: after refreshing only the two intentional palette goldens, the requested usage visual pair still failed 14 of 16. I inspected representative artifact top_bar_usage_groups_weekly_dark: expected header title sase ace (v0.7.1), actual sase tui (v0.7.1); the usage badges themselves were identical. This is stale-golden visual backlog evidence, not caused by the usage color-boundary patch. The two palette snapshots pass individually after the intentional update.

> **+1** by `0a` · 2026-09-17 14:31:27 EDT
> **Observed since:** 2026-09-17 13:06:09 EDT
>
> Independent reproduction while implementing agents_grouping_picker on 2026-09-17: targeted visual subset command `just test-visual tests/ace/tui/visual/test_ace_png_snapshots_agents.py tests/ace/tui/visual/test_ace_png_snapshots_agents_clans.py tests/ace/tui/visual/test_ace_png_snapshots_agents_group_clan_collapse.py tests/ace/tui/visual/test_ace_png_snapshots_agents_group_lane_collapse.py tests/ace/tui/visual/test_ace_png_snapshots_agents_panel_clan_collapse.py` failed 19/19 after installing the visual extra. Representative artifact agents_stopped_status_120x40 showed expected title `sase ace (v0.7.1)`, actual `sase tui (v0.7.1)`, with 250 changed pixels; the grouping-picker patch only changed test key sequences from `o,o` to `o,s` and did not touch the app title. I did not update unrelated PNG goldens.

> **+1** by `sase-123.land` · 2026-09-17 21:04:58 EDT
> **Observed since:** 2026-09-17 20:57:56 EDT
>
> Landing sase-123: forwarding PROPOSED FOLLOW-UP from phase sase-123.1 note #1 (2026-09-17 09:53 EDT). That phase saw broad just test-visual mismatches and reproduced a representative actual PNG with the pre-promotion renderer arguments, excluding the rasterizer move as its cause. This is inherited observation/impact evidence, not a fresh full-suite reproduction or attribution of all mismatches to one cause. Reviewed existing sase-x5/sase-10u and later commit fd626ec222 (sase-126.2), whose close note reports a green full visual lane after fixture fixes and reviewed rebaselining. No duplicate task; eventual screenshot landing should rerun the visual lane and attribute any current residual separately.

> **+1** by `sase-123.7.land` · 2026-09-17 23:56:53 EDT
> **Observed since:** 2026-09-17 23:44:45 EDT
>
> PROPOSED BY sase-123.7.1 note 2 and sase-123.7.5 note 1: inherited full-visual counts are 107/106 Agents golden mismatches. Landing audit at 80336097ad independently ran test_ace_png_snapshots_agents.py::test_agent_list_png_snapshot plus renderer/glyph/fingerprint cases: 273 passed, one Agents mismatch (2756/1520532 pixels). Inspected actual and expected: actual includes (p) after view: file and shifts the group hint; expected lacks (p). Re-rendered the actual SVG using the pre-consolidation function from d22e820215^ and current runtime renderer: identical bytes, matching actual and differing from golden. This is one fresh semantic-golden failure plus inherited counts, not attribution of all 106/107 to one cause. Do not apply sase-10u old r/R/V-footer diagnosis to this node or blanket-regenerate. Audit file:explicit:e8b9c4338d74ab54ee9e348b; actual file:explicit:89b3629330021159e922d710; expected file:explicit:a276711d01074f55e3581a95. Artifact snapshots succeeded; bead attachments were rejected by the dirty hidden plans clone.

> **+1** by `sase-17m.5.1.land` · 2026-09-25 04:32:18 EDT
> **Observed since:** 2026-09-25 04:11:18 EDT
>
> Proposed by sase-17m.5.1.5 note #2 (epic sase-17m.5.1 land): tests/ace/tui/visual/test_ace_png_snapshots_agents_clan_panel.py::test_swarm_clan_panel_png_snapshots failed its full just fix-tui-screenshots run with a pending_workers=_load 30s convergence timeout and zero pixel drift, reproducing identically on the clean base tree; unrelated to the agent-session rename.

> **+1** by `sase-1bn.land` · 2026-09-28 02:15:45 EDT
> **Observed since:** 2026-09-28 00:19:34 EDT
>
> Independent reproduction (sase-1bn.land tale, sase_10 workspace, 2026-09-28): stashing all node-rail-tale diffs and rerunning the targeted subset against clean master reproduces mismatches on 11/12 goldens (only agents_node_rail_by_status_120x40 is a genuine epic-caused change): agents_decks_collapsed_single_120x40, agents_decks_collapsed_split_120x40, agents_retry_completed_chain_120x40, agents_retry_countdown_120x40, agents_retry_exhausted_120x40, agents_retry_running_fallback_120x40, agents_retry_selected_detail_120x40, agents_retry_e2e_completed_chain_120x40, agents_retry_e2e_countdown_120x40, agents_retry_e2e_plan_session_countdown_120x40, agents_retry_e2e_running_fallback_120x40. Spot-checked agents_retry_e2e_completed_chain: the diff is a real UI change (spread/pagination '1/2' replaced by cards/Reply navigation with new Ctrl+J/Ctrl+K and P footer bindings), unrelated to node-rail. Left these 11 goldens untouched (reverted to committed bytes) rather than folding unrelated drift into the node-rail tale's commit.

## Lineage

```mermaid
flowchart TD
    n0["sase-x5: Residual just test-visual golden drift: 29 PNG snapshots fail on clean master after sase-up's chrome-shift fix [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17m.5.1.6.2][1] | Need to know why test_swarm_clan_panel_png_snapshots fails on master before deciding whether to touch its golden | 1 |
| read-by | [agent:sase-1ou.6.land--3][2] | Check whether the repeated visual-CI failures have an existing canonical owner or retired umbrella | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.5.1.6.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
