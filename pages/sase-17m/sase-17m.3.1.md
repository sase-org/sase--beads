# Bead: sase-17m.3.1 — Python persistence and wire cutover to agent session (wire-cutover)

[Bead Pages](../README.md) / [sase-17m.3](sase-17m.3.md) / sase-17m.3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17m.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17m.3.md) · **Assignee:** `sase-17m.3.1.land`
**Created:** 2026-09-24 02:56:43 EDT · **Closed:** 2026-09-24 13:15:45 EDT
**Plan:** [202609/agent\_session\_wire\_cutover.md](https://github.com/sase-org/sase--plans/blob/main/202609/agent_session_wire_cutover.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/agent_session_wire_cutover.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/agent_session_wire_cutover.md

<!-- sase:links:end -->

## Description

sase is pinned to the landed core-expand sase-core commit, calls only the new agent-session binding names, and names the former agent-family concept "agent session" in its canonical metadata keys, Python wire mirrors, Agent model fields, durable Python-owned JSON, and the agent name registry. New data is written only with agent-session keys and values, every reader still loads pre-rename data through named legacy helpers, and `sase tool run check` passes.

## Notes

[2026-09-24T15:43:10Z · sase-17m.3.1.land] LANDING IN PROGRESS (sase-17m.3.1.land, master 77e0cfb6c, 2026-09-24): interrupted to plan remaining work.
VERIFIED: all 7 phases closed with commits bb81b993a/29ca9ee46/b85538009/5a048ceb3/12b253c35/5393b41b0 (3.1.7 was a notes-only verify). Pin eef7ca4 includes core-expand ae9dbf6; exit greps for the legacy binding names are clean; durable-json and name-registry legacy-input/no-legacy-emitted tests pass; no epic-symbol entries. Integration: the 12 non-epic commits since bb81b993a add no family-concept code and need no follow-up (8d97ef766 moved the pin to eef7ca4).
REMAINING (plan proposed as child tale): (1) regressions from the full sase tool run test 09a0fb945e88 (19 failed/46315): the cleanup wire sends agent_session_parallel, which the pinned core cleanup struct ignores, so the Rust planner loses parallel membership (2 parity tests); the legacy_clan scan fixture was mechanically renamed; 3 stale test expectations (name_wipe[family], promote_to_workflow container_kind, convergence_repro family_root_suffix). (2) canonical-keys left deprecated plan_chain agent_family_* wrappers/AGENT_FAMILY_* constants with ~200 callers, although the plan required updating all callers. (3) wire-mirrors left family-concept names in src/sase/core: wait-dep index FamilyCandidate/family_name/families/family_candidate*, launch wire family_attach_*, DismissedProjectionSyncReport.dismissal_family_rows_*.
PRE-EXISTING (not epic; they also fail at bb81b993a^): 8 prompt-panel CardPart tests + timezone LLM-calls test -> DISCOVERED ISSUE noted on sase-17d; no_ref_prefix -> +1 sase-174; tribe coalesce -> +1 sase-175; import budget 3346>3290 -> +1 sase-13p; symvision 73 private-import violations (the check baseline 055d3a304ad3 stops there) -> +1 sase-17l/17j/17c.
PROPOSED FOLLOW-UP outcomes: 3.1.1#1 mypy file_panel/_content.py: declined, fixed in 3.1.2 and lint (mypy) is green. 3.1.2#1 bridge removal: declined, with_agent_session_keys is the permanent named legacy reader for pre-rename marker files. 3.1.3#1 + 3.1.4#1 core agent_session_parallel alias/scanner: routed as DISCOVERED ISSUE on sase-17m.8 (core-contract). 3.1.3#2 wait-dep vocabulary: epic work, in the remaining-work plan. 3.1.3#3: AgentListEntry done in 3.1.4; the capacity legacy key is a core boundary (sase-17m.8); cli_list -j goes to runtime-cutover. 3.1.3#4: routed as DISCOVERED ISSUE on sase-17m.4. 3.1.3#5/3.1.5#2/3.1.6#1 symvision: corroborated sase-17l/17j/17c. 3.1.7#1 tool_run_claim pin: duplicate of sase-17p.1 follow-up #1; corroborating DISCOVERED ISSUE on sase-17p (core commit 9956773 now exists).

[2026-09-24T16:03:21Z · sase-17m.3.1.land] LANDING RETRY (sase-17m.3.1.land, master db4266e1c, 2026-09-24): note #1's plan proposal was archived at 11:43 but its approval gate was never created. The runner logged the SIGTERM handoff as an error (exit 143), so the plan list only shows it as an inferred rejection. Re-verified here: (a) new pin 9956773 (moved by c0591adf2) still declares agent_session_parallel as rename=agent_family_parallel with no alias in runner_capacity, agent_cleanup, agent_scan AgentMetaWire, and fleet_owner_facts; (b) after just install, the 6 epic regressions still fail (focused run: 6 failed, 63 passed); (c) 227 deprecated plan_chain alias uses remain in 49 files; (d) the src/sase/core wait-dep, launch-attach, and dismissal family names remain; (e) the 4 commits after 77e0cfb6c add no family-concept code, so there is nothing new to integrate; (f) no --epic-symbol entries. Routing from note #1 is confirmed on sase-17m.8, sase-17m.4, sase-17p, sase-17d (DISCOVERED ISSUE notes) and sase-174/sase-175 (+1s). 3.1.7#1 (tool_run_claim bindings missing from the pin) is now resolved by the 9956773 pin. Re-proposed the updated remaining-work tale plan agent_session_wire_cutover_finish (medium).

[2026-09-24T17:15:45Z · sase-17m.3.1.land] LANDED (sase-17m.3.1.land, master df8ed5134, 2026-09-24). Why this run finished the work directly: note #2's tale plan agent_session_wire_cutover_finish_1 was approved at 12:05 as a direct coder run. That coder (sase-17m.3.1.land--code) died on the Codex usage limit before editing anything, and the ,x relaunch failed (0r0 is diagnosing that), so this relaunched land agent implemented the approved plan itself. VERIFIED: all 7 phases closed, with commits bb81b993a/29ca9ee46/b85538009/5a048ceb3/12b253c35/5393b41b0 (3.1.7 was notes-only). Every child note is addressed. The 3 commits after db4266e1c (7f450e011, f6e17fb2c, df8ed5134) add no family-concept code, so there is nothing new to integrate. FINISHED (working tree, committed with this turn): (1) Regressions: added cleanup_targets_for_core, a named core-boundary projection that sends agent_family_parallel to the pinned core cleanup struct (it has no alias), and routed the ACE capacity record through capacity_session_keys_for_core. Restored the legacy_clan scan fixture to legacy keys, marked the fakey runner-slot harness parallel marker as a legacy-shape fixture, and updated the 3 stale expectations, adding a legacy-family-keys name_wipe case and a binding-payload test. (2) canonical-keys: migrated all 227 deprecated plan_chain alias uses (49 files) and deleted the AGENT_FAMILY_* constants, _EXPLICIT_FAMILY_ROLES, and the deprecated wrapper block; the exit grep finds nothing. (3) wire-mirrors: renamed the wait-dep vocabulary (AgentSessionCandidate, agent_session_name, agent_sessions, agent_session_candidate[_for_root], _agent_session_entity/_chain/_handoff_state/..., _fork_agent_session_name_status). AgentUnitWire attach fields are now agent_session_attach_parent/suffix with a named legacy reader, agent_session_attach_value, also used by launch_hold_preview, plus hydration, no-legacy-emitted, and real-core round-trip tests. Renamed DismissedProjectionSyncReport.dismissal_agent_session_rows_* and reworded core docstrings; every remaining src/sase/core family hit is an allowed category. (4) Privatized the epic's unused public stats normalize_runtime_group_by. Symvision probe that skips the early exit: this diff removes 10 findings (5 dead plan_chain private wrappers, 4 unused agent_session_* names, normalize_runtime_group_by) and adds none. CHECKS: ruff, mypy (4922 files), fmt, keep-sorted, pyscripts, changelog, terminology, validate, committed plans, and toobig tests all pass; 494 focused tests pass. just test-scoped escalated to the full lane: 17 failed / 46440 passed, and all 17 also fail on master without this diff. Pre-existing red, unrelated: _lint-flags (sase-17k agent_decks, tool_handoff->sase-17v), _lint-test-waits (tests/tool/test_handoff.py:205), symvision private imports (sase-17l/17j/17c, 0qz fixing), toobig decks/panel.py (sase-17d note #2), 8 prompt-panel tests + timezone (sase-17d), no_ref_prefix (sase-174), tribe coalesce (sase-175), import budget (sase-13p). ROUTED NOW: completion snapshot, parser-tool verbs, monitor start policy tool_run_id, test_handoff wait pragma, and the tool_handoff flag bead id went to sase-17p as a DISCOVERED ISSUE; the fakey help color regression from 17x.1 went to sase-17x as a DISCOVERED ISSUE. The agent_session_parallel scanner/no-alias gap stays with core-contract (sase-17m.8). PROPOSED FOLLOW-UP outcomes are unchanged from note #1 and all remain routed. No --epic-symbol entries.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-17m.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.3.1.land/README.md) | [sase-17m.3.1](sase-17m.3.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7e1b059`](https://github.com/sase-org/sase/commit/7e1b05964838f750cbd10f3a7dd786611cf77105) | refactor(agent-session): finish the wire cutover and land sase-17m.3.1 | [sase-17m.3.1](sase-17m.3.1.md) | 2026-09-24 13:23:25 EDT |
| sase--plans | [`sase--plans@1a97500`](https://github.com/sase-org/sase--plans/commit/1a975004d3f9c96deca011afa9837a3cfd6a0782) | docs(plans): mark agent\_session\_wire\_cutover epic done (sase-17m.3.1) | [sase-17m.3.1](sase-17m.3.1.md) | 2026-09-24 13:28:33 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2i.cdx][1] | Assess the enforced-adoption follow-on that changes E3 and E4 assumptions | 1 |
| read-by | [agent:sase-17m.3.1.land][2] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.3.1.land/README.md

<!-- sase:referenced-by:end -->
