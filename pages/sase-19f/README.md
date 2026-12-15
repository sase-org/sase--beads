# Bead: sase-19f — %queue capacity multiplier (\<M\>x)

[Bead Pages](../README.md) / sase-19f

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.1o` · **Assignee:** `sase-19f.land`
**Created:** 2026-09-25 12:24:33 EDT · **Closed:** 2026-09-26 09:43:25 EDT
**Plan:** [202609/queue\_capacity\_multiplier.md](https://github.com/sase-org/sase--plans/blob/main/202609/queue_capacity_multiplier.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/queue_capacity_multiplier.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/queue_capacity_multiplier.md

<!-- sase:links:end -->

## Description

The `%queue` / `%q` capacity argument accepts a multiplier `<M>x` (at most two decimal places). Admission resolves it as M times the machine's effective `max_running_agents` budget. Every `#research_swarm` agent authors `%q(1.5x, w=0.25)`, so on a machine whose effective budget is 5 each research agent gets a capacity of 7.5.

## Notes

[2026-09-25T22:51:26Z · sase-17d.12.2--3] DISCOVERED ISSUE: tests/ace/tui/widgets/test_directive_arg_completion.py::test_queue_capacity_completion_describes_limit fails on clean HEAD: expected "This launch's capacity budget, replacing max_running_agents" but metadata is "...max_running_agents, or <M>x multiplier of this machine's max_running_agents budget". Reproduced isolation 0.01s and under full just check (ToolRun 181640206aaedbb9cd6afd796ecec0bd). Caused by this epic's multiplier copy; TUI/CLI display phase sase-19f.4 should update the assertion.

[2026-09-26T01:12:03Z · sase-17m.land] DISCOVERED ISSUE (sase-17m land agent, 2026-09-25, master 266c8b37b/eba6b80d0): 6beedbc11 (sase-19f.3, queue capacity multiplier plumbing) made AgentInfo require a queue_capacity_multiplier positional argument, but test fakes were not updated. Under sase tool run check (ToolRun 7263b9ee3f7bc48d3764693f0b934ba6, escalated full lane: 47643 passed), 7 test modules fail collection with 'TypeError: AgentInfo.__new__() missing 1 required positional argument: queue_capacity_multiplier': test_axe_run_agent_failed_fork_admission.py, test_axe_run_agent_runner_deferred_workspace_{flow,outcomes}.py, test_axe_run_agent_runner_retry_loop.py, test_axe_run_agent_runner_started_at.py, test_run_agent_runner_clan_summary_refresh.py, test_run_agent_workspace_identity.py. Also 4 nodes in tests/test_run_agent_runner_wait_queue.py fail with "'types.SimpleNamespace' object has no attribute 'queue_capacity_multiplier'" (SimpleNamespace AgentInfo fakes). The collection errors also make tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection fail, because pytest -m contract --collect-only exits 2. All of these reproduce on a clean tree with changes stashed.

[2026-09-26T01:18:39Z · sase-19i.4--5] DISCOVERED ISSUE: Independent corroboration from sase-19i.4 just check (ToolRun 1d771ea94f12cc992e8fd84cedcfa051) on origin/master 013a17072. Same 7-module AgentInfo collection TypeError for missing queue_capacity_multiplier; wait_queue nodes fail with SystemExit(1); contract_manifest collect-only exits 2. Local repro: tests/_axe_run_agent_runner_retry_helpers.py AGENT_INFO still omits the field. Already recorded on this epic by sase-17m.land (note #2).

[2026-09-26T08:37:31Z · sase-19f.land] LANDING AUDIT / INTERRUPTION (2026-09-26): Reviewed epic and all five child notes plus sase-core commits f55c63b/96e42d9, sase plumbing 6beedbc11, research plugin 416c5b1, and later master changes. Core parsing/admission/plumbing and research template are present. The phase sase-19f.4 note reports TUI/CLI surfaces but there is no phase-4 commit and current source has no queue_capacity_multiplier in src/sase/ace or src/sase/integrations; phase 4 is materially incomplete despite its closed status. Proposing a nested epic for only those missing surfaces with parent_bead sase-19f. Keep parent open until it lands. Follow-ups: phase 1/2 clean-base Clippy warnings routed to active green-CI epic sase-10w (new note); phase 3 xprompts.md memory correction filed as task sase-1ac per memory-write policy and original plan deferral; phase 3 _OwnerRecordLookup private import no longer exists (declined as already fixed); phase 5 published core floor corroborated on existing release-and-ratchet task sase-10d (+1, PyPI 0.34.73 predates parse commit). Epic notes #1-3: completion assertion updated; test-fake field repaired in fffdaeb3e, existing task sase-1a5 still needs closure after verification. Three sase-19f epic-symbol entries remain intentionally pending the surface implementation. Parent plan remains wip.

[2026-09-26T13:43:25Z · sase-19f.6.4.land] Final ancestor landing recheck: reviewed prior landing audit note #4, all five phase notes, nested epic sase-19f.6 and its descendants, linked plan, and post-child drift. The earlier false-positive phase-4 close was repaired by commits 73c47eb84f, 5f676a28e8, 2f88d1eaa7 and d365706297; current TUI/CLI source carries, renders and edits authored multipliers, with loaded explicit=false display fixed. Focused display/projection/edit suite passed 39/39; new commits 6f18d28292 and 972acbe902 do not change queue capacity integration. All descendants are closed, child plans are done, this plan and links validate, and epic-symbols is empty. Prior follow-ups remain correctly routed: core clean-base Clippy to active sase-10w note #8; xprompts memory correction task sase-1ac done; _OwnerRecordLookup import vanished, so no task; research plugin published core floor on ready task sase-10d (+1); completion assertion updated; AgentInfo fake regressions fixed in fffdaeb3e and task sase-1a5 closed. New child-phase flake proposals were triaged on sase-19f.6 as tasks sase-1ak, sase-1al and +1 on sase-nr; closed sase-19x.4 Symvision entries are recorded on active causal epic sase-19x. Post-close just symvision on the descendants reports only those three unrelated 19x.4 stale exemptions. Required check ToolRun d190e80c5ed4c9e63deb9662cd86a27f classified them KNOWN and remains active in core setup.

[2026-09-26T14:32:03Z · sase-19f.6.4.land] Final check settlement for nested landing: ToolRun d190e80c5ed4c9e63deb9662cd86a27f exited 1 with verdict no_new_failures (12 KNOWN signatures): 48000 passed, 27 skipped, 14 failures in unrelated ACE startup/chrome/project-tag/semicolon tests, plus the three stale sase-19x.4 Symvision exemptions already routed to active sase-19x. No queue-multiplier tests failed; the semicolon flake recurrence was added to task sase-1al. Focused multiplier tests passed 39/39, linked plans are done and validate, and all sase-19f epic-symbol lists are empty. Full details recorded on child epic sase-19f.6.4.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-19f.1](sase-19f.1.md) | Rust multiplier syntax, formatting, launch wires, and editor metadata | ✓ closed | medium | 2026-09-25 | 1 | 1 |
| [sase-19f.2](sase-19f.2.md) | Rust admission resolution, scan records, and fleet contract | ✓ closed | medium | 2026-09-25 | 1 | 1 |
| [sase-19f.3](sase-19f.3.md) | sase launch, persistence, admission, and continuation plumbing | ✓ closed | medium | 2026-09-25 | 1 | 1 |
| [sase-19f.4](sase-19f.4.md) | TUI and CLI display plus capacity editing surfaces | ✓ closed | medium | 2026-09-25 | 0 | 0 |
| [sase-19f.5](sase-19f.5.md) | Research swarm authors a 1.5x capacity multiplier | ✓ closed | small | 2026-09-25 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-19f: %queue capacity multiplier (&lt;M&gt;x) [closed]"]
    n1["sase-19f.1: Rust multiplier syntax, formatting, launch wires, and editor metadata [closed]"]
    n2["sase-19f.2: Rust admission resolution, scan records, and fleet contract [closed]"]
    n3["sase-19f.3: sase launch, persistence, admission, and continuation plumbing [closed]"]
    n4["sase-19f.4: TUI and CLI display plus capacity editing surfaces [closed]"]
    n5["sase-19f.5: Research swarm authors a 1.5x capacity multiplier [closed]"]
    n6["sase-19f.6: Finish queue multiplier display and editing surfaces [closed]"]
    n7["sase-19f.6.1: Carry multiplier through TUI agent models and loaders [closed]"]
    n8["sase-19f.6.2: Render multiplier capacity and expose agent-list JSON [closed]"]
    n9["sase-19f.6.3: Accept and preserve multiplier capacity in wait and directive editors [closed]"]
    n10["sase-19f.6.4: Show loaded queue multipliers on TUI capacity surfaces [closed]"]
    n11["sase-19f.6.4.1: Render loaded multipliers on the remaining TUI surfaces [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n6 --> n7
    n6 --> n8
    n6 --> n9
    n6 --> n10
    n10 --> n11
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-19f.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-19f.1/README.md) | [sase-19f.1](sase-19f.1.md) | 1 |
| [bbugyi200.apollo.sase-19f.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-19f.2/README.md) | [sase-19f.2](sase-19f.2.md) | 1 |
| [bbugyi200.apollo.sase-19f.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-19f.3.md) | [sase-19f.3](sase-19f.3.md) | 1 |
| [bbugyi200.apollo.sase-19f.6.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-19f.6.1.md) | [sase-19f.6.1](sase-19f.6.1.md) | 1 |
| [bbugyi200.apollo.sase-19f.6.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-19f.6.2/README.md) | [sase-19f.6.2](sase-19f.6.2.md) | 1 |
| [bbugyi200.apollo.sase-19f.6.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-19f.6.3.md) | [sase-19f.6.3](sase-19f.6.3.md) | 1 |
| [bbugyi200.apollo.sase-19f.6.4.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-19f.6.4.1.md) | [sase-19f.6.4.1](sase-19f.6.4.1.md) | 1 |
| [bbugyi200.apollo.sase-19f.6.4.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-19f.6.4.land/README.md) | [sase-19f.6.4](sase-19f.6.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f55c63b`](https://github.com/sase-org/sase-core/commit/f55c63bc90fe5811bc381103b038a137f8a767dd) | feat(queue): parse and format %queue \<M\>x capacity multipliers | [sase-19f.1](sase-19f.1.md) | 2026-09-25 13:05:04 EDT |
| sase-core | [`sase-core@96e42d9`](https://github.com/sase-org/sase-core/commit/96e42d944689412c45a39035764f3422acf261bb) | feat(queue): resolve capacity multipliers at admission | [sase-19f.2](sase-19f.2.md) | 2026-09-25 13:35:22 EDT |
| sase | [`6beedbc`](https://github.com/sase-org/sase/commit/6beedbc118b8e06d92fdb9145d847e21aab87065) | feat(xprompt): add queue capacity multiplier plumbing | [sase-19f.3](sase-19f.3.md) | 2026-09-25 19:20:15 EDT |
| sase | [`73c47eb`](https://github.com/sase-org/sase/commit/73c47eb84f51e40098a25b53420beeebd4a2398c) | feat(tui): project queue capacity multiplier through agent state, dedup, fleet and loaders | [sase-19f.6.1](sase-19f.6.1.md) | 2026-09-26 06:20:39 EDT |
| sase | [`5f676a2`](https://github.com/sase-org/sase/commit/5f676a28e8b3b3c9a7f3378200e448b60b75f9cd) | feat(ace-tui): render queue capacity multiplier end to end | [sase-19f.6.2](sase-19f.6.2.md) | 2026-09-26 07:07:11 EDT |
| sase | [`2f88d1e`](https://github.com/sase-org/sase/commit/2f88d1eaa7f34ddf03a6dd016d5487452abba064) | feat(ace-tui): accept and preserve multiplier capacity in wait and directive editors | [sase-19f.6.3](sase-19f.6.3.md) | 2026-09-26 07:45:04 EDT |
| sase | [`d365706`](https://github.com/sase-org/sase/commit/d36570629759384df88a0c3ef4c818cdfd7b8d88) | feat(ace-tui): render loaded queue multipliers as authored capacity (sase-19f.6.4.1) | [sase-19f.6.4.1](sase-19f.6.4.1.md) | 2026-09-26 08:49:06 EDT |
| sase--plans | [`sase--plans@a18218f`](https://github.com/sase-org/sase--plans/commit/a18218f77fc3b41242d05f6ba7678925cb9bd6eb) | docs(plans): mark queue multiplier epic plans done | [sase-19f.6.4](sase-19f.6.4.md) | 2026-09-26 10:33:08 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.cld][1] | Audit memory beads: check whether the queue multiplier epic is still in flight before recommending an xprompts.md %queue edit | 1 |
| read-by | [agent:research.d.final][2] | Check epic status for memory bead dependencies in consolidated audit | 4 |
| read-by | [agent:research.q.grk][3] | Queue multiplier landed as capacity substrate for E7 | 1 |
| read-by | [agent:sase-17m.land][4] | Check whether active epic owns clean-HEAD test failures found while landing sase-17m | 1 |
| read-by | [agent:sase-19f.6.3--1][5] | triage symvision owner status | 2 |
| read-by | [agent:sase-19f.6.4.land][6] | Need ancestor scope, descendants, notes, and linked plan for readiness after child closes | 3 |
| read-by | [agent:sase-19i.4--5][7] | Need the epic scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-19f.6.3.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-19f.6.4.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-19i.4.md

<!-- sase:referenced-by:end -->
