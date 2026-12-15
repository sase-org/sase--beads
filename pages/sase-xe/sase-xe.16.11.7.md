# Bead: sase-xe.16.11.7 — One Agents experience across machines

[Bead Pages](../README.md) / [sase-xe.16.11](sase-xe.16.11.md) / sase-xe.16.11.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0hv](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0hv.md) · **Assignee:** `sase-xe.16.11.7.land`
**Created:** 2026-09-09 15:49:25 EDT · **Closed:** 2026-09-27 00:06:48 EDT
**Plan:** [202609/unified\_agents\_across\_machines.md](https://github.com/sase-org/sase--plans/blob/main/202609/unified_agents_across_machines.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/unified_agents_across_machines.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/unified_agents_across_machines.md

<!-- sase:links:end -->

## Description

ACE presents one trustworthy Agents list across the local machine and every enrolled machine — with durable fleet-wide attention, explicit launch targets, and a Machines home — built on repaired Rust-owned fleet contracts and proven by live Athena-to-Apollo acceptance.

## Notes

[2026-09-11T11:07:52Z · 0j3--code] DISCOVERED ISSUE: During verification for the unrelated prose %if/%proc directive false-positive fix on 2026-09-11, just check stopped at lint (feature flags) after fmt, markdown fmt, keep-sorted, ruff, and mypy passed. tools/check_feature_flags reports: rule 8: live flag bead sase-z6 has no definition (key ace_unified_agents); created 2026-09-10T05:53:35Z by bbugyi200.athena.sase-xe.16.11.7.6. This is not a flake and not caused by my diff, which only touches xprompt directive parsing/tests plus the Rust typed-launch planner. It belongs here because this epic owns the unified Agents experience and phase .6 created the flag bead; no duplicate CI task was created.

[2026-09-11T11:33:19Z · 0j4--5] DISCOVERED ISSUE (corroboration): Independent reproduction during verification of the unrelated 202609/axe_restart_command.md plan (sase axe restart command implementation) on 2026-09-11. just check stopped at lint (feature flags) after fmt, markdown fmt, keep-sorted, ruff, and mypy all passed. tools/check_feature_flags reports the same: rule 8: live flag bead sase-z6 has no definition (key ace_unified_agents); created 2026-09-10T05:53:35Z by bbugyi200.athena.sase-xe.16.11.7.6. Diff under review only touches src/sase/axe/_restart_events.py, src/sase/axe/_process_restart.py, src/sase/axe/process.py, src/sase/axe/restart_render.py, src/sase/main/parser_ace.py, src/sase/main/axe_handler.py, tests/test_axe_restart*.py, docs/axe.md, docs/cli.md -- unrelated to this flag. Still reproducing ~1 day after the bead's creation, well past a normal cross-tree landing race window. No duplicate task bead created; corroborating the existing note #1 on this epic instead per sase_beads.md guidance.

[2026-09-14T12:19:51Z · sase-zn.9.land--2] DISCOVERED ISSUE: New full-parallel-lane flake in the Machines pane this epic's closed phase sase-xe.16.11.7.10 added: tests/ace/tui/test_machines_pane.py::test_status_check_is_user_triggered_and_records_observation failed once with KeyError 'apollo' at line 120 (pane._statuses['apollo'] missing after the status check settled) during the sase-zn.9 landing's just check-full test-cost lane on 2026-09-14 (monitor hx7zy0pk3ve8), then passed 3/3 isolated reruns on the same tree — classic fails-under-the-full-parallel-lane, passes-in-isolation. Credible mechanism in src/sase/ace/tui/modals/machines_pane.py:_handle_status_worker_state (lines 329-362): _checking_alias is cleared for ANY terminal worker state, but _statuses is recorded only on SUCCESS with a tuple result, so a CANCELLED/ERROR settle (or a lost result) under lane load releases the test's 'not pane._checking_alias' wait before any status was recorded. The landing diff (sase-zn.9) never touches this pane or test. No matching task bead exists (searched machines_pane/test_status_check and swept 1w of tasks); routed here per the active-epic branch instead of creating a task, since this epic owns the pane.

[2026-09-15T21:26:37Z · sase-xe.16.11.7.16.5.5.land] ANCESTOR LANDING STOP after closing child chain sase-xe.16.11.7.16.5.5 -> .16.5 -> .16: this parent is not ready and remains open. Phase sase-xe.16.11.7.13 is still IN_PROGRESS with its original live-dispatch freshness/visibility/stop/persistence/focus acceptance failures and proposed follow-ups. Child epic sase-xe.16.11.7.14 remains IN_PROGRESS because nested repair epic .14.6 has not landed. Child epic sase-xe.16.11.7.15 remains IN_PROGRESS for its already-waiting land agent even though all of its phases, including live acceptance .15.7, are now closed. I did not close or force any of these sibling branches. The .16 fleet ghost-row/read-compat chain is fully closed, post-close Symvision passed at each level, and its three linked plans are marked done.

[2026-09-22T15:15:45Z · sase-168.land] DISCOVERED ISSUE (from epic sase-168 land; proposed by sase-168.1, sase-168.2, sase-168.3): the durable cross-fleet attention inbox (phase sase-xe.16.11.7.7) fetches only the first inventory page (limit=100) per host and never follows page.next_cursor, so hosts with >100 pending requests are only partially mirrored. sase-168.1 (commit 54d19bee6) made _payload_is_fresh_complete in src/sase/dispatch/attention_inbox.py treat has_more/next_cursor pages as incomplete so absences no longer auto-dismiss, but later-page requests are still never created. sase-core 19ee7a0 lifted the 200-row cap, so apollo (115 visible TaskTriage rows at sase-168 planning time) will page once it deploys that build. Remediation: follow next_cursor per host in the TUI inventory poll (src/sase/ace/tui/actions/agents/_remote_attention.py::_poll_fleet_attention_inventory) and reconcile the union as one complete inventory.

[2026-09-27T04:06:48Z · sase-1aq.10.7.5.5] ancestor_landing land audit 2026-09-27: all 13 phases closed (.13 live acceptance closed by sase-1aq.10.7.5.3 with requirement-to-evidence note); child epics .14/.15 landed and closed this turn, .16 already closed; no live owner; epic-symbols clean; tree clean. Notes #1-2 (flag rule 8): obsolete, sase-z6 retired. Note #3 (machines-pane full-lane flake): carried as PROPOSED FOLLOW-UP on sase-1aq.10.7.5.5. Note #4 (11d-ago landing stop): superseded — .13 closed, .14/.15 chains landed now. Note #5 (attention next_cursor paging): still open, carried as PROPOSED FOLLOW-UP on sase-1aq.10.7.5.5. Requirement-to-evidence: one Agents list/follow/output/stop/restart/picker/freshness/bridge -> .7.6+.7.13 closed by live_matrix on matched 0.34.73 builds with live Athena->Apollo proof. Plan unified_agents_across_machines.md -> done.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.grk][1] | Need existing remote Agents-tab parity scope, remaining fleet gaps, and resource-related beads before recommending MacBook TUI driver design | 1 |
| read-by | [agent:sase-168.land][2] | Need the epic scope | 1 |
| read-by | [agent:sase-1aq.10.7.2][3] | Need full dispatch child chain for viewer_matrix audit | 3 |
| read-by | [agent:sase-1aq.10.7.5.5][4] | ancestor_landing audit: read remaining notes | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-168.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.5.5/README.md

<!-- sase:referenced-by:end -->
