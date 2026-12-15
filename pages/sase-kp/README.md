# Bead: sase-kp — sase monitor — long-running commands as first-class agent family members

[Bead Pages](../README.md) / sase-kp

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.yy](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.yy/README.md) · **Assignee:** `sase-kp.land`
**Created:** 2026-08-12 17:27:55 EDT
**Plan:** [202608/sase\_monitor.md](https://github.com/sase-org/sase--plans/blob/main/202608/sase_monitor.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/sase_monitor.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1kz][2] | Validated polling is an adjacent opt-in capability for monitors, not evidence of a regression in the monitor lifecycle epic |
| related | [bead:sase-kr][3] | the epic that introduced the untested path (phase sase-kp.9 rerouted approved-epic launches through sase monitor start; phase sase-kp.12 proposed this follow-up). Read sase-kp.9's and sase-kp.12's notes before starting. |
| related | [bead:sase-nu][4] | closed phase sase-kp.7 ('Monitor rows in agent lists and family rosters') authored tests/ace/tui/widgets/test_agent_list_monitor_rows.py, so that epic owns the intent behind the assertion even though it did not cause the break. Worth rea... |
| related | file:explicit:737013e6c4be3d4ed438207e | attached via sase artifact create --bead |
| related | file:explicit:bcf5c7cb642b51a47a8902c6 | attached via sase artifact create --bead |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/sase_monitor.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kz/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kr/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nu/README.md

<!-- sase:links:end -->

## Description

Agents can hand a slow command (`just check-full`, a CI wait, `sase bead work`) to `sase monitor start` and be killed cleanly, while the command keeps running as a live, first-class monitor member of their agent family — with streaming output, live runtime, custom start/stop statuses, a timeout, and an optional follow-up agent that resumes the same workspace and conversation when the command finishes.

## Notes

[2026-08-13T13:37:58Z · zd] DISCOVERED ISSUE: tests/monitor/test_monitor_start.py::test_start_monitor_promotes_a_bare_lane_and_runs_to_completion is still live on master 829030f97. Observed 2026-08-13 while making an unrelated ACE TUI-only change (dropping the monitor command string from the agents-tab left-pane row; diff touches only src/sase/ace/tui/widgets/_agent_list_render_agent.py, _agent_list_render_cache.py, modals/help_modal/agents_bindings.py, and one test). It failed once in the full parallel 'just check' scoped lane (29,476 passed, 2 failed) and then passed on every isolated rerun: the exact node alone (1 passed in 2.22s), the whole tests/monitor/ directory with -p no:randomly (60 passed), and tests/monitor/ in default random order (60 passed).

Routed here rather than filed as a task: the DISCOVERED ISSUE note on epic sase-j7 from sase-kp.land (2026-08-13T11:54:54Z) states that this exact node 'is a separate, understood claim-release race owned by epic sase-kp and is being fixed there', and sase-kp.land's 2026-08-13T12:30:25Z note lists a claim-release flake among the sase-kp.12 monitor_land_fixes tale's defect fixes. This is fresh corroboration that the race still reproduces under parallel load at 829030f97 — 'git log -- src/sase/monitor/' at that commit ends at 44796037a, so the monitor_land_fixes tale had not landed in this tree. Please confirm the landed fix clears this node rather than assuming it is already covered.

[2026-08-13T15:02:33Z · toobig-2k.split_file.src.sase.artifact_providers.registry.0] DISCOVERED ISSUE: On 2026-08-13 at HEAD 7e4ac6d7c, unrelated artifact-provider registry splitting triggered a full 14-worker just check lane (29,550 items). tests/monitor/test_monitor_start.py::test_start_monitor_promotes_a_bare_lane_and_runs_to_completion failed in that lane, then passed immediately in isolation (1 passed in 2.24s; 0.62s call). This is the exact full-parallel/pass-isolation node already recorded here, now recurring on the newer tree; no artifact-provider registry code intersects monitor start or claim release.

[2026-08-13T15:14:30Z · sase-kv.land] DISCOVERED ISSUE: tests/monitor/test_monitor_start.py::test_start_monitor_promotes_a_bare_lane_and_runs_to_completion still fails at master 7e4ac6d7c. Routed here rather than filed as a task because sase-kp.land's own 2026-08-13T11:54:54Z note on epic sase-j7 states this node is 'a separate, understood claim-release race owned by epic sase-kp and is being fixed there', and sase-kp.12's monitor_land_fixes tale lists 'claim-release flake' in its scope. Reported by the land agent for epic sase-kv, where phases sase-kv.3 (13:50:15Z) and sase-kv.5 (14:34:24Z) each recorded it as a PROPOSED FOLLOW-UP.

STATUS: not yet fixed on master. Reproduced 2026-08-13 from workspace sase_10 on a CLEAN tree at 7e4ac6d7c, which already contains every landed sase-kp and sase-ku commit through 40d9a4d98.

REPRODUCIBILITY -- this is deterministic under load, not intermittent:
  just test          -> 2 failed, 29539 passed, 10 skipped in 298.62s (this node + the unrelated sase-kw import cycle)
  just test-contention tests/monitor/test_monitor_start.py
                     -> 1 node failed across 3 repeats in 84.4s; red repeats 1,2,3 (3/3)
  isolated run       -> 1 passed in 2.18s
It also fails 3/3 when the single node is the only test in the contention pool, so it is load-sensitive timing inside the monitor itself, not cross-test pollution.

EXACT FAILURE (tests/monitor/test_monitor_start.py:95):
  assert get_claimed_workspaces(project_file) == []
  E  AssertionError: Left contains one more item:
     WorkspaceClaim(workspace_num=3, workflow='ace-monitor', cl_name='acme', pid=2148989, artifacts_timestamp='20260813111233', pinned=False)

ROOT CAUSE (read from src/sase/monitor/supervise.py at this HEAD): the supervisor writes the done marker BEFORE it releases the transferred claim.
  supervise.py:350  write_done_marker_and_update_index(artifacts_dir, done_marker)
  supervise.py:386  _release_claim_and_notify(...)          <- runs after, on the no-follow-up path
  supervise.py:377  _release_claim_and_notify(...)          <- same ordering on the failed-follow-up path
The test's _wait_for_done() returns the instant the marker appears, then asserts the claim is gone. Between :350 and :386 the claim is still held, so the window is unconditional -- under load the supervisor simply has not reached :386 yet. The test's own comment ('the transferred claim is released once the command finishes') encodes an ordering the supervisor does not currently guarantee.

TWO CANDIDATE FIXES, and they are not equivalent -- worth an explicit decision:
  (a) Release the claim before writing the done marker, making the marker mean 'fully torn down'. This makes the done marker a real completion barrier for any other reader too, not just this test.
  (b) Leave the ordering and have the test poll for claim release. Cheaper, but it concedes that a done marker does not imply the claim is released, which any follow-up consumer of the marker would also have to know.
MONITOR_WORKSPACE_CLAIM_WORKFLOW = 'ace-monitor' is defined at src/sase/monitor/start.py:39 with the comment that nothing else matches or can release the transferred claim, which argues for (a).

NOT CAUSED BY EPIC sase-kv: that epic touches only the ACE Artifacts sub-tab strip, artifact ref provider specs, and the sase-core ref.icon wire; it has no monitor, supervisor, or workspace-claim code in its diff.

[2026-08-14T00:09:56Z · sase-ky.land] DISCOVERED ISSUE: 'sase monitor start' without an explicit --lane fails from an epic phase-bead lane with sase.agent._family_attach_types.FamilyAttachError: Cannot create agent family 'sase-ky': resolved parent is named 'sase-ky.5'. Raised from promote_agent_to_family in src/sase/agent/_family_promotion.py:131 via sase/monitor/start.py:147. Reproduced twice during epic sase-ky: phase sase-ky.4 (caller lane sase-ky.4, resolved parent sase-ky.5) and phase sase-ky.5. The resolved parent was the epic's currently-assigned child, not the caller's own lane. Both agents worked around it by running the long command inline instead of through a monitor. Tracked as task sase-ll (filed by sase-ku.land for the same defect on lane sase-ku.10, corroborated by sase-ky.land with the above); routed here as well because sase-kp owns the monitor lane/family-attach path this fails in.

[2026-08-14T16:54:33Z · sase-lz.land] DISCOVERED ISSUE: Proposing bead sase-lz.4 independently reproduced the monitor family-parent bug on 2026-08-14 after the latest monitor/workspace hardening: from phase lane sase-lz.4, 'sase monitor start --command "just check" ...' without --lane failed with FamilyAttachError: Cannot create agent family 'sase-lz': resolved parent is named 'sase-lz.4' (src/sase/agent/_family_promotion.py:131 via monitor/start.py _resolve_lane_start). The phase worked around it by running just install/just check inline. Exact duplicate task sase-ll received a verified-after-close +1 from sase-lz.land; this note routes the recurrence to the active epic that owns monitor lane/family attachment.

[2026-08-16T11:35:20Z · sase-m6.7.1.3--3] DISCOVERED ISSUE (2026-08-16, reproduced on master a0b6cd16b): 'sase monitor list' and 'sase monitor show <id>' are both hard-broken host-wide by a single non-monitor artifact record.

  $ sase monitor list
  sase monitor list: cannot read monitors: artifact record at '/home/bryan/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202608/15/20260815145837' is not a monitor member

Traceback path: main/monitor_handler.py:_resolve_ref -> monitor/store.py:305 list_monitors -> monitor/models.py:130 MonitorRecord.from_record -> ValueError.

Root cause: two membership predicates disagree, and list_monitors is the one call site that does not tolerate the disagreement.
  - src/sase/monitor/store.py:388-394 _monitor_records() admits any record whose agent_meta.agent_family_role == 'monitor'.
  - src/sase/monitor/models.py:125-131 MonitorRecord.from_record() rejects any record without a truthy meta.monitor_id.
The offending record's agent_meta.json has agent_family_role='monitor', agent_family='02i', name='02i--7', role_suffix='--7', and NO monitor_id key at all. It is a follow-up agent that is a MEMBER of a monitor-role family, not the monitor itself — exactly the is_monitor misclassification shape phase sase-kp.12 already fixed once, recurring on a different field.
  - store.py:145-148 and store.py:173-176 both wrap from_record in 'try: ... except ValueError: continue'. list_monitors at store.py:303-306 uses a bare list comprehension, so one such record aborts the whole listing and every command that resolves a ref through it.

Impact: every agent that follows the mandatory /sase_monitor workflow can start a monitor and receive its completion notification, but cannot run 'sase monitor show <id>' or 'sase monitor show <id> --all-lines' to read the output afterwards. I hit this trying to read a 'just check-full' log and had to read live_reply.md out of the artifact directory by hand. Phase bead sase-m6.7.1.3's own close note records the same class from the other side: 'just check-full was not completed because sase monitor could not attach to this agent.'

Suggested fix: make the two predicates agree — either have _monitor_records() also require a truthy monitor_id, or give list_monitors the same try/except ValueError: continue skip the two lane helpers already use. Prefer the former plus a regression test that puts one agent_family_role='monitor' record with no monitor_id into the scan and asserts list_monitors() still returns the real monitors.

Routed to this epic rather than a new task because sase-kp owns monitor membership/classification and already shipped a fix for the sibling misclassification in sase-kp.12.

[2026-08-16T18:41:08Z · sase-m6.8] DISCOVERED ISSUE: Independent reproduction of monitor-start artifact resolution failure on 2026-08-16 from agent sase-m6.8. While implem

… and 16528 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-kp.1](sase-kp.1.md) | Monitor marker fields on the agent scan wire | ✓ closed | small | 2026-08-12 | 1 | 2 |
| [sase-kp.10](sase-kp.10.md) | /sase\_monitor skill | ✓ closed | small | 2026-08-12 | 1 | 1 |
| [sase-kp.11](sase-kp.11.md) | Memory and documentation updates | ✓ closed | small | 2026-08-12 | 1 | 1 |
| [sase-kp.12](sase-kp.12.md) | End-to-end monitor exercises | ✓ closed | xsmall | 2026-08-12 | 0 | 0 |
| [sase-kp.2](sase-kp.2.md) | First-class custom agent status labels | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-kp.3](sase-kp.3.md) | Monitor member lifecycle and supervisor process | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-kp.4](sase-kp.4.md) | Follow-up agent handoff after a monitor completes | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-kp.5](sase-kp.5.md) | In-agent handoff marker and runner adoption | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-kp.6](sase-kp.6.md) | sase monitor command group | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-kp.7](sase-kp.7.md) | Monitor rows in agent lists and family rosters | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-kp.8](sase-kp.8.md) | Monitor detail panel, live output, and keybindings | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-kp.9](sase-kp.9.md) | Approved-epic launch runs as a monitor | ✓ closed | medium | 2026-08-12 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-kp: sase monitor — long-running commands as first-class agent family members [in_progress]"]
    n1["sase-kp.1: Monitor marker fields on the agent scan wire [closed]"]
    n2["sase-kp.10: /sase_monitor skill [closed]"]
    n3["sase-kp.11: Memory and documentation updates [closed]"]
    n4["sase-kp.12: End-to-end monitor exercises [closed]"]
    n5["sase-kp.2: First-class custom agent status labels [closed]"]
    n6["sase-kp.3: Monitor member lifecycle and supervisor process [closed]"]
    n7["sase-kp.4: Follow-up agent handoff after a monitor completes [closed]"]
    n8["sase-kp.5: In-agent handoff marker and runner adoption [closed]"]
    n9["sase-kp.6: sase monitor command group [closed]"]
    n10["sase-kp.7: Monitor rows in agent lists and family rosters [closed]"]
    n11["sase-kp.8: Monitor detail panel, live output, and keybindings [closed]"]
    n12["sase-kp.9: Approved-epic launch runs as a monitor [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n1 -.-> n6
    n2 -.-> n3
    n3 -.-> n4
    n5 -.-> n6
    n5 -.-> n10
    n6 -.-> n7
    n6 -.-> n8
    n6 -.-> n10
    n7 -.-> n9
    n8 -.-> n9
    n9 -.-> n2
    n9 -.-> n11
    n9 -.-> n12
    n10 -.-> n11
    n11 -.-> n4
    n12 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-kp.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.1/README.md) | [sase-kp.1](sase-kp.1.md) | 2 |
| [bbugyi200.athena.sase-kp.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.10/README.md) | [sase-kp.10](sase-kp.10.md) | 1 |
| [bbugyi200.athena.sase-kp.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.11/README.md) | [sase-kp.11](sase-kp.11.md) | 1 |
| [bbugyi200.athena.sase-kp.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.2/README.md) | [sase-kp.2](sase-kp.2.md) | 1 |
| [bbugyi200.athena.sase-kp.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.3/README.md) | [sase-kp.3](sase-kp.3.md) | 1 |
| [bbugyi200.athena.sase-kp.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.4/README.md) | [sase-kp.4](sase-kp.4.md) | 1 |
| [bbugyi200.athena.sase-kp.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.5/README.md) | [sase-kp.5](sase-kp.5.md) | 1 |
| [bbugyi200.athena.sase-kp.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.6/README.md) | [sase-kp.6](sase-kp.6.md) | 1 |
| [bbugyi200.athena.sase-kp.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.7/README.md) | [sase-kp.7](sase-kp.7.md) | 1 |
| [bbugyi200.athena.sase-kp.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.8/README.md) | [sase-kp.8](sase-kp.8.md) | 1 |
| [bbugyi200.athena.sase-kp.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kp.9/README.md) | [sase-kp.9](sase-kp.9.md) | 1 |
| [bbugyi200.athena.sase-kp.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-kp.land.md) | [sase-kp](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@cb91149`](https://github.com/sase-org/sase-core/commit/cb91149efa64a9ba0c342ac8b7e3ba0d5e650b10) | feat(agent-scan): add monitor marker fields to the agent scan wire | [sase-kp.1](sase-kp.1.md) | 2026-08-12 17:45:57 EDT |
| sase | [`3c37f8e`](https://github.com/sase-org/sase/commit/3c37f8e3651bae1f0b53b759efdafffa86a5e2fd) | feat(agent-scan): mirror monitor marker fields on the Python wire | [sase-kp.1](sase-kp.1.md) | 2026-08-12 18:03:25 EDT |
| sase | [`9bfdaed`](https://github.com/sase-org/sase/commit/9bfdaedd4561b38e8522f716ac4e11c19cdf5d13) | feat(agent): honor custom status bucket overrides | [sase-kp.2](sase-kp.2.md) | 2026-08-12 18:15:00 EDT |
| sase | [`b32167c`](https://github.com/sase-org/sase/commit/b32167c31bca2e28d6dfbd6e8cd5dd86a07a883f) | feat(monitor): add monitor member lifecycle and supervisor process | [sase-kp.3](sase-kp.3.md) | 2026-08-12 19:21:48 EDT |
| sase | [`2aff0a0`](https://github.com/sase-org/sase/commit/2aff0a03e6b7d4c6e0a5579993867da30cc327aa) | feat: adopt monitor handoffs in agent runner | [sase-kp.5](sase-kp.5.md) | 2026-08-12 19:44:17 EDT |
| sase | [`10d3527`](https://github.com/sase-org/sase/commit/10d3527dd5c0fb103a2a49594f51a19bf0a5d771) | feat(monitor): launch follow-up agent after monitor completion | [sase-kp.4](sase-kp.4.md) | 2026-08-12 19:57:30 EDT |
| sase | [`1d3b20f`](https://github.com/sase-org/sase/commit/1d3b20fad227be8a6631ac58826c51caa3989969) | feat(tui): show monitor rows in agent rosters | [sase-kp.7](sase-kp.7.md) | 2026-08-12 20:01:17 EDT |
| sase | [`8340b45`](https://github.com/sase-org/sase/commit/8340b457af2d9b6f3f8348bdf8057ab41077c9ef) | feat(monitor): add sase monitor start\|stop\|list\|show CLI | [sase-kp.6](sase-kp.6.md) | 2026-08-13 06:36:37 EDT |
| sase | [`22319c5`](https://github.com/sase-org/sase/commit/22319c52d901f91b9c2d917c63f707e3562aa121) | docs: add sase monitor skill source | [sase-kp.10](sase-kp.10.md) | 2026-08-13 06:48:58 EDT |
| sase | [`4479603`](https://github.com/sase-org/sase/commit/44796037a560316e1945b8a5e6d0482d61f15191) | feat(epic-launch): launch approved epics through monitors | [sase-kp.9](sase-kp.9.md) | 2026-08-13 07:05:01 EDT |
| sase | [`73ec160`](https://github.com/sase-org/sase/commit/73ec160bbd1815f072b6cb14a1b34458b534fcb6) | docs(monitors): document sase monitor and cross-link the memory/docs surface | [sase-kp.11](sase-kp.11.md) | 2026-08-13 07:05:38 EDT |
| sase | [`fc77b64`](https://github.com/sase-org/sase/commit/fc77b64be0908d56adb8f0922cdea7777fb23e83) | feat(tui): add monitor detail panel, live output, and stop keybinding | [sase-kp.8](sase-kp.8.md) | 2026-08-13 07:21:59 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:114--code][1] | Check whether the active monitor epic owns SIGTERM-time workspace-claim release behavior | 1 |
| read-by | [agent:159--1][2] | Determine whether the active monitor epic owns the repeated supervisor startup failures | 3 |
| read-by | [agent:research.3a.grk][3] | Need live epic scopes and high-impact candidate task details to rank work without colliding with in-flight epics | 1 |
| read-by | [agent:sase-1sd.3][4] | Need live example beads and sase-1ra.8 scope so monitor-ownership does not merge staged-monitor repair | 1 |
| read-by | [agent:sase-1sd.land][5] | Confirm whether sase-kp still needs a stranded recovery pass (sase-1sd.3 follow-up) | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.114.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.159.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
