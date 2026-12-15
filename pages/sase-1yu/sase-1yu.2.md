# Bead: sase-1yu.2 — Beta flag plus host-stamped commit\_expectation launch fact and inheritance

[Bead Pages](../README.md) / [sase-1yu](README.md) / sase-1yu.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.2` · **Size:** medium
**Created:** 2026-12-15 13:01:30 EST · **Closed:** 2026-12-15 13:48:44 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

## Description

launch-stamp: create the expected_commit_policy beta flag and stamp an always-truthy commit_expectation object at launch for coders, phase workers, and task workers, inherited by follow-ups and cleared on retry.

## Notes

[2026-12-15T18:48:18Z · sase-1yu.2] HANDOFF (launch-stamp): flag expected_commit_policy (beta, flag bead sase-1yv) gates everything. Module src/sase/axe/commit_expectation_stamp.py owns the stamp. agent_meta.commit_expectation = {mode: required|optional, source: role:code|tag:work_phase_bead|tag:work_task_bead|plan:..., assignment_id: uuid4 hex, inherited_from: predecessor name|null}. Host-only launch request env SASE_COMMIT_EXPECTATION = JSON {mode, source[, assignment_id, inherited_from]}, built by commit_expectation_launch_env(source, mode=...) (returns {} with flag off) and popped by the runner (consume_commit_expectation_request in run_agent_directives_extract) so nested launches never inherit it. Stamp points: epic_work_segment_env phase segments (land never) and task_work_segment_env in bead/work_env.py; launch_coder_once (direct approval: planned, standalone, transient rungs); build_agent_meta (_apply_commit_expectation: preserved re-exec stamp > host-composed attach inherits from predecessor_artifacts_dir/parent > env request > agent_session_role code); create_followup_artifacts (inherit from base_meta, else role code = new role:code). Gate-turn coder (plan_gate_turn _coder_branch role code) and in-process accepted-plan coder are stamped via the role-code rule, so plan_gate_turn/create.py and run_agent_exec_plan_accept.py needed no edits. Restart (_restart_execute) re-stamps from the old stamp source/mode as a new assignment; spawn-on-retry carries the same assignment_id. In-process retry: snapshot_attempt(status=failed) archives NO_COMMIT_REASON to attempts/NN/no_commit_reason.json and removes it from output_variables (stamped + flag on only).

[2026-12-15T18:48:25Z · sase-1yu.2] HANDOFF (for sase-1yu.3 settlement / sase-1yu.8 optout-launch): symvision forced the test-only helpers private: _new_commit_expectation, _coerce_commit_expectation, _inherit_commit_expectation, _decode_commit_expectation_request. Rename to public when a later phase gains a real non-test consumer (settlement will want _coerce_commit_expectation to read stamps). optout-launch should pass mode=MODE_OPTIONAL and source plan:<ref>#<phase> through commit_expectation_launch_env in epic_work_segment_env (and a role:code coder launch for opted-out tales); everything downstream already honors mode.

[2026-12-15T18:48:31Z · sase-1yu.2] PROPOSED FOLLOW-UP: TUI kill-and-edit relaunch and hijack-release relaunch drop the commit_expectation stamp — like phase_bead_id today, these relaunch paths (main/query_handler/_launch.py force-reuse, agent/hijack/_release_effects.py) carry no host launch identity, so a relaunched phase or task worker comes back unstamped unless its role is code; sase agent restart and spawn-on-retry already re-stamp. Decide whether they should pass relaunch_commit_expectation_env(old_meta).

[2026-12-15T18:48:44Z · sase-1yu.2] Verified: created beta flag expected_commit_policy via sase flag new (bead sase-1yv) + registry entry + regenerated schema/config docs; stamp written at launch for role-code coders (gate-turn, in-process accepted plan, direct-approval planned/standalone/transient), work_phase_bead and work_task_bead launches, never for landers/planners/ad-hoc; inherited through create_followup_artifacts and host-composed session attach with inherited_from; fresh on non-host-composed attach; preserved across runner re-exec; restart and spawn-on-retry handled; in-process retry archives+clears NO_COMMIT_REASON. 43 new tests (tests/axe/test_commit_expectation_stamp.py, tests/test_commit_expectation_launch_entry_points.py) cover both flag states and every entry point; 259 neighboring tests pass; sase tool run check a181cd9f succeeded.

## Dependencies

- **Blocks:** [sase-1yu.3](sase-1yu.3.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.8](sase-1yu.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.2/README.md) | [sase-1yu.2](sase-1yu.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`85a468f`](https://github.com/sase-org/sase/commit/85a468f0ac4b37feefa9fb4b23f89d410a9dd594) | feat(axe): stamp commit\_expectation launch fact behind expected\_commit\_policy flag | [sase-1yu.2](sase-1yu.2.md) | 2026-12-15 13:50:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yu.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yu.3][2] | Need prior phase notes for what landed | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.3/README.md

<!-- sase:referenced-by:end -->
