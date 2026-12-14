# Bead: sase-1xx.3 — Split by project before swarms, repeats, and typed units

[Bead Pages](../README.md) / [sase-1xx](README.md) / sase-1xx.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6l.plan.md) · **Assignee:** `sase-1xx.3` · **Size:** medium
**Created:** 2026-12-13 19:18:37 EST · **Closed:** 2026-12-13 21:19:11 EST
**Plan:** [202612/multi\_project\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)

## Description

axis: for today's `%{+a | +b}` syntax, split the prompt by project before macro swarms, `%repeat`, and typed units expand, so every agent runs in its own project; fixes sase-1xv.

## Notes

[2026-12-14T02:18:32Z · sase-1xx.3] PROPOSED FOLLOW-UP: A project branch that holds more than its target still sends later swarm agents to home — %{+sase %m:opus | +bob-cli %m:sonnet} #swarm: only the first agent gets a project and the rest get #git:home, silently. It is the rest of sase-1xv. The plan defines a project axis as branches that are exactly one workspace target, so this phase does not split it. Widening the axis or raising a launch error would fix it.

[2026-12-14T02:18:38Z · sase-1xx.3] PROPOSED FOLLOW-UP: A raw +tag inside a swarm body is not inherited by a nested swarm — with a swarm body segment "+bob-cli #pair", only the first agent of #pair runs in bob-cli and the rest get #git:home. Called as "+sase #outer", that segment becomes "#gh:sase +bob-cli one" and fails the one-target rule. Cause: prepend_inherited_vcs_ref and leading_vcs_ref_text in src/sase/agent/_macro_swarm_parsing.py only recognize # refs. A project alternation in a swarm body is fixed; a single tag is not.

[2026-12-14T02:18:44Z · sase-1xx.3] PROPOSED FOLLOW-UP: The default ref is inserted inside a leading alternation — normalize_default_vcs_workflow_segment turns "%m:%{opus | sonnet} do x" into "%m:%{opus #git:home | sonnet} do x". inherit_vcs_workflow_tag uses the same _DIRECTIVE_PREFIX_RE in src/sase/macro/_parsing_vcs_tags.py, so an inherited project would reach only the first model. Phase surfaces already reviews these prefix writers. split_leading_directive_prefix in _macro_swarm_parsing.py now skips whole alternations and can be reused.

[2026-12-14T02:18:50Z · sase-1xx.3] PROPOSED FOLLOW-UP: Move sase-core-revision.txt past this phase's sase-core commit before phase launch lands — typed plans used one project for every %proc, so the core now gives each unit its own (typed_unit_project in agent_launch/typed_units.rs). With the old pin, %{+a | +b} %proc("x") makes two procs that both run in the first project. No new binding, and the sase tests pass with either core.

[2026-12-14T02:18:56Z · sase-1xx.3] For the land agent: this phase fixes sase-1xv as filed (%{+sase | +bob-cli} #research_swarm: foo gives one complete swarm per project, each with its own clan, none in home). The plan says to close sase-1xv when this lands, but this phase was told to close only its own bead, so please close it. For phase counts: reuse split_segment_by_project and split_unit_by_project in src/sase/agent/project_axis.py. build_preview_plan and the provider guard still count %repeat per prompt, not per project. One known flake hit the check: test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads, the same FinalizerInventoryWorkerResult leak tracked by sase-1v2; it passed 3 of 3 reruns alone.

[2026-12-14T02:19:11Z · sase-1xx.3] A leading %{+a | +b} group now splits the prompt by project before macro swarms (at every nesting level), %repeat, and typed units expand. Verified: a 3-agent swarm over two projects gives 6 agents, none in home, with two clans; %r:2 gives two chains that wait only within their project, with no name clashes for auto, wait-derived, or fork-derived names; %proc and %if:: give one unit per project, each running its condition and process in that project; explicit %id:audit becomes audit.<project>; a bare %wait or #fork in a split copy is a launch error before anything starts; one-tag swarms are unchanged. sase-core check passed (3565abdd791e98bfe6ee607d74105d65). sase check (65301e7cb296bd9203cbf6718381647a): 65461 passed and 1 failed, the known sase-1v2 flake, which passed 3 of 3 reruns alone. Docs updated in directive-composition.md, directive-syntax.md, and multi-agent-prompts.md.

## Dependencies

- **Depends on:** [sase-1xx.1](sase-1xx.1.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [sase-1xx.6](sase-1xx.6.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [sase-1xx.7](sase-1xx.7.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xx.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.3/README.md) | [sase-1xx.3](sase-1xx.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@2b9ce5e`](https://github.com/sase-org/sase-core/commit/2b9ce5effaf261d35e2a8d9bd7c939989eeabf1a) | fix(agent-launch): give each typed proc unit its own project | [sase-1xx.3](sase-1xx.3.md) | 2026-12-13 21:20:15 EST |
| sase | [`cb14d73`](https://github.com/sase-org/sase/commit/cb14d73d62852cf8662bfccf6f6089c73e76feee) | feat(launch): run swarms, repeats, and typed units once per project | [sase-1xx.3](sase-1xx.3.md) | 2026-12-13 21:21:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.1][1] | The axis phase consumes the suffix helper this phase exposes | 1 |
| read-by | [agent:sase-1xx.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1xx.6][3] | Prior phase notes inform counts work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md

<!-- sase:referenced-by:end -->
