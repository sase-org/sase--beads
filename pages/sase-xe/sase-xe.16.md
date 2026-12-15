# Bead: sase-xe.16 — Complete remote dispatch - target bootstrap, tailnet discovery, canonical machine init, and the live Apollo proof

[Bead Pages](../README.md) / [sase-xe](README.md) / sase-xe.16

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.08c](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.08c.md) · **Assignee:** `sase-xe.16.land`
**Created:** 2026-09-08 10:21:31 EDT · **Closed:** 2026-09-27 00:07:27 EDT
**Plan:** [202609/remote\_dispatch\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202609/remote_dispatch_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/remote_dispatch_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:831bc61700629257ea205a90 | attached via sase artifact create --bead |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/remote_dispatch_completion.md

<!-- sase:links:end -->

## Description

Finish the remote dispatch feature epic sase-xe shipped incompletely, ending with a live proof: a normally installed Apollo that Athena discovers over the tailnet, explicitly enrolls through `sase machine init` after a target-local `sase machine bootstrap`, and immediately manages - launching 1-3 remote agents with %dispatch:apollo and driving them from Athena's TUI. Also lands the acceptance-hardening remainder (provider isolation, offline fleet fixture, PNG snapshots, fleet benches) reconciled from the sase-xe landing's stashed child plan draft.

## Notes

[2026-09-09T01:12:56Z · sase-xe.16.land] LANDING AUDIT (sase-xe.16.land): reviewed the epic record/plan, all ten children and every note, core commit 9adb209, Python phase commits 5015d76e9/18b0a91a2/ace9e2cd4/f081f2303/338e3b349/8c4f8fd22/6ae983ddc/7ee2e5177/890660e25, actual gateway/PyO3, discovery/provider runtime, machine setup, Fleet projection/fixtures/visuals/bench/fault tests and docs. Compared all commits from first child commit 8c4f8fd22 through HEAD 890660e25 plus core post-9adb209 history; fetched origin/master equals HEAD. Queue commits c235300c6/0770357cd already preserve dispatch/queue incompatibility; usage/model-alias/leader-key, sidecar/artifact-link and stitch changes do not complete the gaps below.

NOT COMPLETE: reopened sase-xe.16.10, whose own note #7 says operational proof is blocked and #8 is an automatic close. Fresh SSH confirms Apollo loopback gateway healthy/protocol 1 but No serve config. No live enrollment, dispatch launch, TUI management, or restart-resilience evidence exists yet. Ancestor sase-xe reopened with the phase and has a blocker note.

REPRODUCED GAPS: injecting a detailed tailnet_status_unavailable error into the actual candidates adapter makes canonical init return exit 0, errors=(), nothing_to_enroll=True; mocked submit_proc failure makes _run_scoped_chezmoi_apply call untracked apply_chezmoi and return success; unrelated service health {status:ok,service:unrelated} classifies unknown rather than unrelated/incompatible. Source inspection also confirms add/repair bypass activation, repair deletes the old local credential before applied-overlay verification, TUI setup guidance still teaches direct add, pure discovery/reconciliation/family-promotion decisions live in Python contrary to the core boundary, and the purported host-hang and instance-reuse tests return prewritten mocked decisions. Fleet stress scenarios share one delayed static response rather than exercising transitions during navigation. These are remaining epic work, captured in the child draft sase_plan_remote_dispatch_landing_remaining.md with parent_bead=sase-xe.16.

VERIFICATION SO FAR: just install completed (core/LSP 0.32.50); 74 focused setup/dispatch/Fleet/federation/mutation/keymap tests passed in 2.33s; 89 provider/bootstrap/doctor/parser/Fleet-model/directive contract+parity tests passed in 4.73s. No complete landing gate is claimed. Sase-y9 received the successful pin/parity evidence required by phase .2. Epic-symbol checks for both sase-xe.16 and sase-xe report none; rerun at real close.

ALL PROPOSED FOLLOW-UP OUTCOMES: .2#1 and .7#1 missing research -> both exact audited reads succeed after sanctioned research-sidecar open, so content restoration declined; independent missing-clone classification evidence corroborates existing sase-u3 (+1). .5#1 keymap failure -> current whole module passed, ref:plan o/O correctly expect no grouping, no new task without reproduction. .6#1 direct-add activation -> absorbed into remaining epic integration, extended to repair because canonical recovery depends on it. .8#1 Grok probe -> existing sase-y5 note #3, supplementary note names proposing bead; clan-summary -> +1 on existing sase-xb naming .8 and its historical unchanged rerun. .10#6 eligibility helper -> already fixed by 5b8ee98ce, new task declined. Non-proposal .9 verification failures remain already-recorded sase-j7#66 and sase-xb phase +1. No distinct new task was warranted; /sase_new_task searches and recent-task/active-epic sweeps completed.

HANDOFF: validate/revalidate/propose only the remaining-work child. Original .10 stays open until the new live phase supplies every original acceptance item, then close it normally on evidence before parent readiness. Parent closure, post-close symvision, linked plan status done and full ancestor audit stay with landing, not child implementation phases. Never force a successful close.

[2026-09-09T01:28:02Z · sase-xe.16.land--1] MONITOR COMPLETION / PLAN HANDOFF: kfbm6fy1sy53 completed just check at 2026-09-09T01:19:57Z with exit 0 in 4m46s. Every formatting/lint/SASE/committed-plan lane passed, including Symvision; scoped tests selected 64/3648 files and passed. The advisory published core-floor probe reported stale_actionable (0.32.46 lacks 13 bindings released in 0.32.47-0.32.50), not a failed just check lane. Exact retained evidence is file:explicit:831bc61700629257ea205a90. /sase_new_task searches across statuses, recent-task sweep, active-epic/child inspection and source/commit checks routed the warning to active causal epics sase-yh (six retry/origin bindings) and sase-yj (three queue bindings); the same coordinated floor bump covers four eligibility bindings introduced by dd1f829c2. Older tasks sase-wg/sase-xn cover distinct already-exceeded floors and were not corroborated; no duplicate task created. This adds no remote-dispatch implementation scope: its prepared setup-integration phase already requires a published floor carrying all consumed bindings. Scratch plan sase_plan_remote_dispatch_landing_remaining.md remains unchanged, parent_bead=sase-xe.16, five medium phases with explicit dependencies; validate --explain and revalidate both pass with zero warnings. Tracked source tree is clean. Submit this child plan now; original live phase .10 and both epics remain open. Preserve all original proposal dispositions in note #1 plus this warning outcome for the eventual close note; no full landing gate or operational completion is claimed.

[2026-09-09T16:19:52Z · sase-xe.16.11.land] LANDING BLOCKER from sase-xe.16.11.land: The child remains incomplete. Its fault phase .11.3 and live phase .11.5 were reopened after source verification: the healthy-host fixture actually fast-fails, and live receipt/visibility/output/stop were explicitly unmet before automatic commit closure. Mandatory Fleet Rust-contract, count/freshness/pagination, trust and launch-recovery gaps are recorded in .11 note LANDING AUDIT / REMAINING WORK and planned in sase_plan_remote_dispatch_contract_and_acceptance.md (parent_bead=sase-xe.16.11). Original .16.10 stays open. No ancestor or plan status has been marked done; resume only after complete child evidence and normal phase readiness checks.

[2026-09-10T21:58:46Z · 0ix.f0--4] DISCOVERED ISSUE: 11 tests fail on current master, reproduced 2026-09-10 in workspace sase_21 while verifying an unrelated usage-limit provider diff (no ace/tui/fleet/fleet_contract files touched). Confirmed pre-existing via git stash -u (diff removed, same failures) for a representative sample; all 11 are in fleet/agents-catalog test files unrelated to that diff's scope.

Failing nodes:
- tests/ace/tui/test_agents_fleet_refresh_laziness.py::test_agents_refresh_hydrates_catalog_in_focus_mode, ::test_fleet_refresh_apply_defers_behind_active_navigation, ::test_fleet_catalog_refresh_requests_legal_pages_and_logical_keys
- tests/ace/tui/test_fleet_agents.py::test_project_fleet_agents_marks_followed_and_preserves_machine_sections, ::test_project_fleet_agents_maps_pending_attention_onto_local_statuses, ::test_offline_fleet_fixture_projects_rows_counts_and_diagnostics, ::test_followed_batch_family_promotions_promote_explicit_singleton, ::test_project_fleet_agents_reads_worker_catalog_page_rows, ::test_project_fleet_agents_reads_followed_batch_entry_summaries, ::test_merge_catalog_pages_keeps_authoritative_counts_and_second_page_rows
- tests/test_fleet_contract_counts_sase_core_rs.py::test_count_contract_deduplicates_current_instances_and_buckets

Sample assertion (test_agents_refresh_hydrates_catalog_in_focus_mode): expected catalog rows ['local-work', 'sase-main'] but got only ['local-work'] — a 'sase-main' row the fixture expects is missing from the built fleet-agents list. This also reproduces unchanged against a throwaway worktree at this repo's origin/master tip (4a862d6ea, 'feat(ace-tui): render status subgroup banners in by-machine agent grouping' — one of the 4 commits this workspace was behind), so it is not explained by workspace staleness.

Separately, test_count_contract_deduplicates_current_instances_and_buckets fails with ValueError('summary family_role is inconsistent with row_kind') from the fleet_count_logical_agents Rust binding when given a monitor-row summary alongside agent-role summaries — may be the same class or a distinct fleet-contract regression; flagging alongside the others since it is also fleet/catalog-shaped and unrelated to my diff.

Routing here rather than filing a new CI task bead given flag sase-z6 (ace_unified_agents, created by this epic's phase .7.6) covers exactly this fleet/agents-catalog surface.

[2026-09-14T01:59:27Z · sase-zt.6.5.land] DISCOVERED ISSUE: PROPOSED BY sase-zt.6.5.3 note #6. Current selection-health reports tests/gateway/test_bootstrap_issue.py::test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway from dirty-tree full-lane records; it passed the phase final full test-cost run. No exact task matched. Routed here because this active epic owns remote bootstrap and real gateway acceptance; this is historical gate evidence, not a fresh reproduction.

[2026-09-14T02:05:31Z · sase-zt.6.5.land] NODE-ID UPDATE for the sase-zt.6.5.3 note #6 proposal routed here: the current collectable ID is tests/dispatch/test_machine_bootstrap_real_gateway.py::test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway.

[2026-09-25T22:51:20Z · sase-17d.12.2--3] DISCOVERED ISSUE: tests/core/test_machine_setup_facade.py::test_classify_tailnet_discovery_never_infers_pin fails on clean HEAD: fixture health_observations fleet.supported_protocol_versions=[1] yields candidate detail "compatibility=incompatible; fleet protocol version is unsupported" instead of compatibility=compatible. installation_pin and machine_selector stay empty as asserted. Isolation 0.08s, also failed full just check ToolRun 181640206aaedbb9cd6afd796ecec0bd. Unrelated to spread-inspection; owned by this tailnet-discovery epic.

[2026-09-27T04:07

… and 821 more characters

## Dependencies

- **Blocks:** [sase-1ae.4](../sase-1ae/sase-1ae.4.md) ✓ · ⧖ 2026-09-26
- **Blocks:** [sase-ya](../sase-ya/README.md) ✓ · ⧖ 2026-09-07

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0sz][1] | Trace the unresolved remote-dispatch and memory-task blockers | 1 |
| read-by | [agent:research.d.cld][2] | Audit memory bead sase-ya: check in-progress child epic scope | 1 |
| read-by | [agent:research.d.final][3] | Check child/land state of epics blocking memory beads for consolidated audit | 3 |
| read-by | [agent:sase-17d.12.land][4] | Need the epic scope | 1 |
| read-by | [agent:sase-1aq.10.5][5] | publish_memory gate check on landed contracts | 1 |
| read-by | [agent:sase-1aq.10.7.2][6] | Need dispatch chain status for viewer_matrix landing audit | 1 |
| read-by | [agent:sase-1aq.10.7.5.5][7] | ancestor_landing audit: census note headers | 5 |
| read-by | [agent:sase-1aq.10.7.5.6][8] | dispatch_memory scope check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0sz/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.5/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.2/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.5.5/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.5.6/README.md

<!-- sase:referenced-by:end -->
