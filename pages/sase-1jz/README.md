# Bead: sase-1jz — Green Master Gate and Full CI with host-independent TUI goldens

[Bead Pages](../README.md) / sase-1jz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0zp](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0zp.md) · **Assignee:** `sase-1jz.land`
**Created:** 2026-10-11 13:15:13 EDT
**Plan:** [202610/ci\_green\_visual\_lane.md](https://github.com/sase-org/sase--plans/blob/main/202610/ci_green_visual_lane.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/ci_green_visual_lane.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1nx][2] | Adjacent visual readiness work; final-row drift is not yet proven to share the deck-race cause |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/ci_green_visual_lane.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nx/README.md

<!-- sase:links:end -->

## Description

Master Gate stays green on master, and a fresh Full CI on the landed tip passes every job, including visual-test on GitHub's UTC runners, without raised timeouts, skips, or goldens copied from CI.

## Notes

[2026-10-14T13:24:03Z · sase-1kx.land] DISCOVERED ISSUE: Release landing triage of sase-1kx.2 note #1 and predecessor sase-1kl.2 notes #1-3. The latest full TZ=UTC local check (1366 passing tests) still drifted agents_session_panel_turns_gate_90x40 by 14707 pixels: footer (/ ) blocks reflow (reported exact text: (/) blocks). This overlaps the semantic gate-footer capture work in sase-1jz.3. Predecessor tool_runs_session_rail starvation, turns_gate cleanup/scrollbar, and time/host capture proposals are recorded here for ownership; no new repeat is claimed for those older nodes. The release remaining-work plan will finish the three currently reported drift cases, including link_rail_agents_single_link_60x30 and intermittent plan_gate_tale_decisions_maxcopy_120x40, before a fresh Full CI proof. Do not close .3 from this note: no green Full CI yet. The selected stale_epic_1jz=notes decision remains in force.

[2026-10-14T19:23:34Z · sase-1kx.5.land] DISCOVERED ISSUE: Triage of sase-1kx.5.2 note #3. Full CI 38604579828 at d070e6b2dc17 independently reproduces agents_session_panel_turns_gate_90x40 (14707 changed pixels), the exact footer blocks reflow already recorded here. Expected has (/) blocks; candidate lacks it. The related agents_weighted_runner_capacity_expanded_80x32 also loses that action (16318 pixels), and agents_session_lane_neighbors_160x50 changes active Context/Reply card and scrollbar (3570 pixels). Reviewed actual images and source: action availability depends on focused_panel().card_blocks_navigable, while current fixtures wait on cleanup or visual idle without pinning that predicate. This is causal overlap with .3 semantic gate/footer/deck captures, not the old r/R/V keymap task. Evidence file:explicit:280388d2d1c4308e7a8bbe18. The release repair plan retains these acceptance blockers; do not close .3 or kill waiting agents from this note. Also observed archive summary 0 vs 2 members and artifacts detail scrollbar drift, retained within release visual acceptance.

[2026-10-15T02:33:43Z · sase-1kx.5.3.land] DISCOVERED ISSUE: Landing sase-1kx.5.3, triaging phase .2 note #2, independently read Full CI logs and images on 2465bc7a18. Run 38653006628 passed 1366 visual tests but drifted tool_runs_card_failed_120x40: summary-only run detail unavailable replaces the stages/triage/child/log tail (47766 pixels), directly overlapping .3 Tool Runs fast-path/detail work. The fixture still waits only for 3 NEW, which the placeholder contains. agents_renamed_generic_session_root_120x40 also changes Reply 2/2 to Context 1/2 despite select_navigable_main_card assertions (3617 pixels), overlapping deck semantic readiness. Earlier same-SHA run 38650800228 timed out on spread_deck_sticky at 15s; corroborated sase-1ii. Complete current image report file:explicit:3435087f16e0e38529c2fe7f. The remaining release plan will address these acceptance gaps; do not close .3 or kill waiting agents from this note. Preserve stale_epic_1jz=notes. Other current drifts are two top-bar labels and a real telemetry log leaking into a Logs fixture.

[2026-10-15T09:49:35Z · sase-1kx.5.3.3.land] DISCOVERED ISSUE: Landing sase-1kx.5.3.3 reviewed child sase-1kx.5.3.3.2 note #2 and the current Tool Runs source touched by phase sase-1jz.3 (4b99e45907). Full CI 38698824253 job 116305071749 on be73b6021a passes the loaded_run_ids fixture barrier but times out for lint (symvision); SVG remains run detail unavailable / summary retained. A deterministic real document/view probe paints placeholder and complete documents with the same summary digest: only one paint occurs, the stored document remains the placeholder, and stage text is absent. widget.py and loader.py assign the same summary signature to both content states; document_view.py dedupes it before replacing the document; update_display also skips newly complete details on that signature. This is directly related to phase .3 detail-loading remediation. The same release audit observes renamed-session Reply selection whose Main header remains Context with pending=None and single-Main automatic paged selection stuck in spread; these need controlled investigation, not an assumed shared root. Evidence and executable probe: file:explicit:9dbb8a7a761400203c1c56f0. Current release epic retains the repairs through its child plan; no duplicate task filed. Preserve accepted stale_epic_1jz=notes: no killing waiting agents, no force-closing successful phases, and do not waive release proof.

[2026-10-19T12:38:37Z · sase-1mk.9.7.land] RELEASE EVIDENCE ONLY (2026-10-19): Full CI 39229885153 passed at 850b9fdfcb and visual-test was included in the passing run. This release result does not supersede the separate host-independent golden work; keep this epic in progress. Evidence: file:explicit:588c932adae1aadce88ef449.

[2026-10-20T11:55:57Z · sase-1n7.land] DISCOVERED ISSUE: Landing triage from phase sase-1n7.2 note #1 (2026-10-19 20:46 EDT): test_agents_deck_blocks_spread_deck_sticky_png_snapshot timed out waiting for spread_active_card() == reply on both the phase tree and clean HEAD, leaving its golden skipped. This is the existing sase-1ii node explicitly owned by open phase sase-1jz.3; recorded +1 on sase-1ii. Relayed independent phase evidence, not a new lander rerun. No new task; no change to this epic or phase status.

[2026-10-20T21:28:32Z · 9n--2] DISCOVERED ISSUE: Independent 2026-10-20 deck-focus verification on HEAD b15cc3fb5b reproduces test_agents_decks_left_right_search_committed_png_snapshot at its 5s typing/match_spans wait with both the new source/test and the original committed source/test loaded by diagnostic import hook. This is the exact sase-1ii failure owned by phase .3; +1 recorded with baseline log. No new task or status change. Baseline log 🔒 baseline-search.log

[2026-10-20T23:32:17Z · 9n--3] DISCOVERED ISSUE: supplemental evidence for phase .3 from deck-focus verification. Monitor nfpjaqd6ax35 completed the six-module check and a capture using original git HEAD b15cc3fb5b production AND visual test source. Both sources fail the existing spread_deck_sticky and left_right_search_committed nodes. 43/46 captures match exactly; a scrollbar-only mismatch matches on an original-source repeat, while context_reply_no_files and single_main_paged vary between raw Launch visual decks and loaded Visual prompt body across unchanged-tree captures. The latter single-pane test does not split. No golden was refreshed. This is additional evidence for the existing capture/state work, not a new task. Detailed results and retained fingerprints: file:explicit:64a8834f1fb3cda84d4c2398.

[2026-10-20T23:47:10Z · 9n--3] DISCOVERED ISSUE: deck-focus conflict repair reproduced the split_spread_paged scrollbar-only capture instability described in sase-1ii note 1. The same tree produced two thumb positions; targeted check marked the node unstable after a matching recapture. The proposed image was inspected and reverted, so no unproven golden is being landed. Existing deck-races scope owns the investigation; no new task created.

[2026-10-24T12:53:01Z · sase-1nn.8.4.land] DISCOVERED ISSUE from sase-1nn.8.4.1 note 3, independently corroborated in Full CI 40077730487 at dc2cc11324: test_agent_session_gate_turns_narrow_png_snapshot matched only on attempt 2 and test_renamed_generic_agent_session_root_png_snapshot only on attempt 3. Full CI 40085700689 on the same SHA was check/clean (1123 unchanged) but renamed-session again required attempt 2. The phase local full visual ToolRun 6c6c6de53bcc53f90d06269cd485fd53 also recaptured both. These exact nodes are already covered by this epic notes 1-3 and phase .3 gate/footer/session semantic readiness; current tests still use select_navigable_main_card. No newly proven shared root cause is claimed, and no golden was regenerated. Retain this active-epic ownership, no duplicate task. Related sase-1ln receives supplementary evidence. Logs and source review: file:explicit:c12008cebe29a875c6afb8fe.

[2026-10-25T02:14:44Z · sase-1nn.8.4.3.land] DISCOVERED ISSUE: Landing sase-1nn.8.4.3, proposal .3 note 1 reports weighted_runner_capacity_expanded_80x32 drifting 14077px once in Full CI 40101618059, then passing 40108758095/40109539212 and local check. This exact capture is already causally covered by note 2 and phase .3 footer/navigation readiness; no new task. Proposal .3 note 3 also reports test_maxcopy_plan_gate_decisions_png_snapshot requiring 2 attempts in ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210, matching on unchanged tree; same capture already in note 1. Retained log file:explicit:57fd79de8bb8e8659718a4cd. No new pixel/root-cause assertion, no golden change, no phase closure.

## Attachments

- 🔒 baseline-search.log · text/plain · 1.25586 KiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1jz.1](sase-1jz.1.md) | Save-location picker mount race and host-isolated mini-macro location goldens | ✓ closed | small | 2026-10-11 | 1 | 1 |
| [sase-1jz.2](sase-1jz.2.md) | Pin every clock, zone, and hostname the visual fixtures observe | ✓ closed | medium | 2026-10-11 | 1 | 1 |
| [sase-1jz.3](sase-1jz.3.md) | Agents-deck capture races and the sase-1ii deck-state timeouts | ◐ in_progress | medium | 2026-10-11 | 1 | 1 |
| [sase-1jz.4](sase-1jz.4.md) | Full visual-lane rebaseline for the intended Models and dictionary-card changes | ◐ in_progress | medium | 2026-10-11 | 0 | 0 |
| [sase-1jz.5](sase-1jz.5.md) | Prove Master Gate and a fresh Full CI green on one SHA | ◐ in_progress | small | 2026-10-11 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1jz: Green Master Gate and Full CI with host-independent TUI goldens [in_progress]"]
    n1["sase-1jz.1: Save-location picker mount race and host-isolated mini-macro location goldens [closed]"]
    n2["sase-1jz.2: Pin every clock, zone, and hostname the visual fixtures observe [closed]"]
    n3["sase-1jz.3: Agents-deck capture races and the sase-1ii deck-state timeouts [in_progress]"]
    n4["sase-1jz.4: Full visual-lane rebaseline for the intended Models and dictionary-card changes [in_progress]"]
    n5["sase-1jz.5: Prove Master Gate and a fresh Full CI green on one SHA [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1jz.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jz.1.md) | [sase-1jz.1](sase-1jz.1.md) | 1 |
| [bbugyi200.athena.sase-1jz.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jz.2.md) | [sase-1jz.2](sase-1jz.2.md) | 1 |
| [bbugyi200.athena.sase-1jz.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jz.3.md) | [sase-1jz.3](sase-1jz.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e74b09e`](https://github.com/sase-org/sase/commit/e74b09e100dd01a896312929b7f10202caec41e4) | fix(ace-tui): deliver mounted choices in save-location picker and host-isolate mini-macro location goldens | [sase-1jz.1](sase-1jz.1.md) | 2026-10-11 15:41:37 EDT |
| sase | [`4b99e45`](https://github.com/sase-org/sase/commit/4b99e4590758080dccd35800c0053ae920c7d99a) | feat(agents-deck): record timed-out joined check outcome on sase-1jz.3 | [sase-1jz.3](sase-1jz.3.md) | 2026-10-11 15:47:03 EDT |
| sase | [`40dd537`](https://github.com/sase-org/sase/commit/40dd5371b9538c23302e99af20affe477b60a4af) | fix(pager): pin visual clocks and hide chrome rule with the time band | [sase-1jz.2](sase-1jz.2.md) | 2026-10-11 16:10:43 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0zw--code][1] | Check whether this active epic causally owns the two reported CI flakes | 1 |
| read-by | [agent:103][2] | Determine v0.18.0 release blockers for PyPI release research | 1 |
| read-by | [agent:9n--3][3] | Confirm ownership of split-view capture races found during conflict repair | 2 |
| read-by | [agent:research.22.final][4] | Check status of Track 0 installability beads named by researchers | 1 |
| read-by | [agent:research.22.grk][5] | Need Full CI green epic status for PyPI reliability research | 1 |
| read-by | [agent:research.2a.cld][6] | E3 readiness: check whether Track 0 stale epics/tasks were superseded | 1 |
| read-by | [agent:research.2a.final][7] | Check overlap/name collision with PyPI E3 trustworthy-signal epic | 1 |
| read-by | [agent:sase-1ou.6.land--3][8] | Check whether the active host-independent golden epic explicitly owns repeated archive-help scroll mismatch | 1 |
| read-by | [agent:toobig-8g.publication_revision_repair.0][9] | Need to assess whether the active host-independent TUI-goldens epic causally owns the ambient TERM rendering failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0zw.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.103/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.9n.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.22.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.22.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2a.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2a.final/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8g.publication_revision_repair.0/README.md

<!-- sase:referenced-by:end -->
