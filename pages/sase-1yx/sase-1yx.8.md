# Bead: sase-1yx.8 — Epic 4 · real mix, plan and research delegation, Delegate, Agents dash

[Bead Pages](../README.md) / [sase-1yx](README.md) / sase-1yx.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.8` · **Size:** xlarge
**Created:** 2026-12-15 15:40:24 EST · **Closed:** 2026-12-19 00:28:17 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

## Description

real-mix: plan and land loop epic 4; #agent_plan through epic land, #agent_research through the swarm lead's report, the Delegate action with a route preview, the Agents dash, and per-area private opt-in.

## Notes

[2026-12-17T15:59:29Z · bob-cli-10k.2] bob-cli-10k.2 coordination — bob ref create uses -g/--agent NAME and -u/--agent-url URL. Name alone is valid. A URL without a name exits 2. File hooks receive SASE_FILE_HOOK_AGENT and, when locally resolvable, SASE_FILE_HOOK_AGENT_URL from the saved batch. The capture hook credits research.<id>.final for a linker with a sibling final report when sase agent url resolves that lead, retaining the linker pair on lookup failure. Direct final and solo runs keep their attribution. The derived agent and agent_url fields belong to the reference importer and are additive in schema 1. Task and delegation bindings stay unchanged. Agent Notes can reuse agent_url if they later need a hosted page. The local chip is deferred and this workflow retains ownership of report_artifact.

[2026-12-17T20:30:18Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): no qualifying commit and no NO_COMMIT_REASON (agent sase-1yx.8--plan)

[2026-12-18T16:42:13Z · sase-1yx.8.1.land] PROPOSED FOLLOW-UP (forwarded from sase-1yx.8.1.3 note #1 per Epic 4 rule 6 / umbrella rule 12): [memory] sase/memory/sase_beads.md — document opt-in close.delegated_parent_close / close_on_delegated_child rollup on task parents with child plan epics and recording sase bead return on the parent before closing the child epic.

[2026-12-19T04:49:39Z · sase-1yx.8.1.land--code] ROLLOUT MANIFEST · epic 4 · real mix

Tested revisions: sase@cf62396637eb (fast-forwarded from 85f9a31599 during landing); sase-core check at c362cb168f1a, with the final Symvision setup using linked core source 6a8504b4b430 (0.46.10); current SASE core pin c362cb168f1a7680762993fbd480ad4c2c3f8ae1, containing 5ad7af5a; sase-bob base f683b1e11827; bob-cli base 7ad6be7d2d35; bob-plugins base 6564c6bc1efe; chezmoi e292fce4; research-artifacts b9aecfc0f998 (read-only). Same-turn edits for tale sase-1yx.8.1.land: bob-cli Agent Note locator and sparse fields; sase-bob plan/research readiness, plan lifecycle precedence, preview and captured-output sentinel proof; bob-plugins Agents Dash and Delegate surfaces. No source edits in sase, sase-core, research-artifacts or chezmoi. Bob CLI train tag: pending.

Install: Athena — `sase update` (rebuilds `sase_core_rs`), reinstall `sase-bob`, restart `sase`, build Bob train at or above bob-cli@7ad6be7d2d35, run `bob plugins sync`, and create vault `dash_agents.md` with `parent: "[[dash]]"` and a `bob-agents` block. Apollo — same installs, without enabling dispatch or modes. Mac (best effort) — build the Bob train, update SASE and sase-bob for Delegate preview, then `bob plugins sync`.

Enable during rollout-4 only, after rollout-3 is live (`bob_sase.enforcement.enabled`, `feature_flags.approved_launch`, and `agent_card.actions`). Read-only chezmoi@e292fce4 context: Athena currently has enforcement and dispatch enabled, `dispatch_ok: [bob-cli, sase, sase-spotify, tailnet, dev]`, `public_ok: [dev]`, and no plan/research modes or private_sources. Shared Bob config has `agents.writer: athena` and `agent_card.actions: true`; `agent_card.delegate` and `agents_dash.enabled` are absent. Rollout-4 may set Athena `bob_sase.modes.plan: true` and `bob_sase.modes.research: true`, and shared `agent_card.delegate: true` and `agents_dash.enabled: true`. Life-area multi-select is body, cash, job, love with default empty. For each selected area, run a fresh `sase bob area-check <area> -f json` first; add it to both `dispatch_ok` and `private_sources` only when every store is private and `sentinels_clean: true`.

Exposure: no new area by default; optional selected areas stay private. Live smoke: clean `sase bob doctor`; preview a fixture using `--task` and `--note`, confirming display name and visibility glyph; area-check every selected area; check healthy `sase bob dispatch status` counts without vault text.

Rollback: `sase bob dispatch pause` (intake off, harvest continues); disable plan and research modes; remove selected areas from both `dispatch_ok` and `private_sources`; disable Delegate and Agents Dash. Preserve the ledger, approval journal and notes. No install, plugin sync, vault write, service restart or live config change occurred in this landing.

[2026-12-19T05:29:06Z · sase-1yx.8.1.land--code] Landing verification: the child epic sase-1yx.8.1 closed done with the verification and complete follow-up dispositions in its close note; this phase closed done through the normal delegated-close boundary. Rechecked this phase's research, plan, Delegate, Agents Dash and private opt-in scope. Rollout manifest note #4 remains intact with tested revisions, system steps and safe defaults. The body/cash/job/love multi-select remains empty by default, and deployment, plugin sync, vault writes, service restarts and live configuration changes were not performed.

## Dependencies

- **Blocks:** [sase-1yx.10](sase-1yx.10.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.6](sase-1yx.6.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.9](sase-1yx.9.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.md) | [sase-1yx.8](sase-1yx.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1nh][1] | Determine current status and dependency chain for the blocker of sase-1yx.10 | 1 |
| read-by | [agent:1nm][2] | Inspect Epic 4 bead | 1 |
| read-by | [agent:1nn][3] | Inspect Epic 4 phase bead to understand Agents dash and modes baseline before Epic 5 | 1 |
| read-by | [agent:1no][4] | Read Epic 4 (Real mix) phase bead covering Agents dash | 1 |
| read-by | [agent:research.78.cdx][5] | Check that the active mockup reflects the right nested IDs and dependency data | 2 |
| read-by | [agent:research.9p.cdx][6] | Check most recent plan and research dispatch scope, rollout and deferred constraints for explicit claims | 1 |
| read-by | [agent:research.9p.gem][7] | Check exact landed state of Epics 4 and 5 in sase-1yx | 1 |
| read-by | [agent:research.9p.grk][8] | Need epic 4 phase scope for plan and research delegation, the likely home of bob-task-bead-skill | 1 |
| read-by | [agent:sase-1yx.10.1.land][9] | Check Epic 4 ROLLOUT MANIFEST format on umbrella phase | 1 |
| read-by | [agent:sase-1yx.8.1.5][10] | Need inherited Bob-loop phase context and decisions | 1 |
| read-by | [agent:sase-1yx.8.1.land][11] | Verify parent phase exit and rollout contract | 1 |
| read-by | [agent:sase-1yx.8.1.land--code][11] | Record the rollout manifest and close the completed Epic 4 child plus its phase parent. | 9 |
| read-by | [agent:sase-1yx.9--2][12] | Recheck the Epic 4 rollout manifest and validation steps before final sync | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nh/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nm/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nn/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1no/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.78.cdx/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.cdx/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.gem/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.grk/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.land/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.5/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md
[12]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.9.md

<!-- sase:referenced-by:end -->
