# Bead: sase-ko — Add an agent\_runners chop guard and idle-gate bugyi\_chop\_ci\_watch

[Bead Pages](../README.md) / sase-ko

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.yx](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.yx/README.md) · **Assignee:** `sase-ko.land`
**Created:** 2026-08-12 15:59:53 EDT · **Closed:** 2026-08-12 17:07:01 EDT
**Plan:** [202608/chop\_agent\_runners\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202608/chop_agent_runners_guard.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/chop_agent_runners_guard.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/chop_agent_runners_guard.md

<!-- sase:links:end -->

## Description

A declarative `inhibit_if: {agent_runners: {max: N}}` chop guard exists end to end, and `bugyi_chop_ci_watch` uses it so the chop only runs while no SASE agent holds a runner slot.

## Notes

[2026-08-12T21:07:01Z · sase-ko.land] VERIFIED all four phases end to end.

CORE (sase-ko.1, sase-core a0a6ca4, shipped in sase-core-rs 0.26.6): ChopGuardConfigWire::AgentRunners{max} and ChopAgentSnapshotWire.holds_runner_slot (serde default) in wire.rs, skip decision in decision.rs, agent_runners accepted with a validated non-negative max in config.rs, plus decision/config tests and a python-binding round trip. Confirmed the commit and CHANGELOG entry in the linked checkout; pyproject's sase-core-rs floor stays 0.26.5 by design (release-owned per docs/rust_backend.md, enforced by release-core-floor-smoke), so no pin edit was needed.

HOST (sase-ko.2, 7e8f528b2): evaluate_chop_preflight now builds agent snapshots for agent_runners, and _agent_snapshots(guards) emits holds_runner_slot only when an agent_runners guard is configured, keeping the deny_unknown_fields wire byte-identical for older cores. Both inhibit_if blocks in sase.schema.json (chop and lumberjack-chop) gained agent_runners in the tagged provider enum and keyed propertyNames plus a max: integer>=0 constraint; docs/axe.md and docs/configuration.md name all four providers, the runner-slot population, the max default, the STARTING/question-parked exclusions, and the manual-run -f/--force escape hatch. patch_stitch_audit's legacy-enum allowance was widened for the new enum line. Tests cover skip/fire/force, the omitted-field guarantee, and count parity against running_root_agent_count.

CADENCE (sase-ko.3, e5b0b5f5c): ChopRunOutcome.advances_cadence, derived in record_preflight_outcome from _TRIGGER_PROVIDERS={always, git.commits_since}, gates Lumberjack._outcome_to_result's update_timestamp. Audited every ChopPreflight construction site: only chop_policy's engine-backed path returns outcome='skip', and it always carries a decision with a provider, so no skip can silently land on a None provider; the directly constructed preflights are all check_error and keep prior cadence behavior.

CI-WATCH (sase-ko.4, chezmoi 54de26c3): ci_watch carries inhibit_if: {agent_runners: {max: 0}} with a refreshed description body.

LIVE VERIFICATION from this workspace on the real config and real agent state: sase axe chop doctor is clean; the chop inventory shows inhibit_if=[{provider: agent_runners, max: 0}] with chezmoi overlay provenance down to inhibit_if.agent_runners.max. With 8 live agents of which 2 held runner slots, evaluate_chop_preflight returned skip for both scheduled and manual runs with the engine reason 'inhibited by 2 agents holding runner slots (e.g. ...); max is 0' and provider=agent_runners, while force returned fire. The five WAITING agents correctly did not count. Targeted suites (test_axe_chop_preflight_policy, test_config_schema_automation, test_axe_lumberjack_config_parsing, test_patch_stitch_terminology_audit) pass: 71 passed.

INTEGRATION: reviewed everything committed since the epic started. In sase: 4381a90bb (docs refresh) and 6439dc99c (ACE state-init split) landed mid-epic and 37a3545cd (bead query render split) landed on origin/master; none touch chop guards, and the epic's own docs commit landed after the docs refresh so no provider enumeration is stale. In sase-core: only release commit 475cd27. In chezmoi: nothing after the epic's own commit. Swept the repo for other guard-provider enumerations (chop_render, chop_doctor, chop_inventory, _config_targets._normalize_guards, the ACE axe entry editor) - all are provider-generic and need no change. The plan's non-goals (ci_watch's in-script ci_fix hood suppression, the %w(runners=0) gate prompt) were correctly left alone.

FOLLOW-UPS: sase-ko.2's only PROPOSED FOLLOW-UP (refresh the reproducible-flake baseline) reproduces - just selection-health --fail-on-new-flake exits 1 on 7 nodes - but is not epic-caused: all 7 pass in isolation (74 passed in 22.69s) and none touch AXE. No new task was created because every node is already tracked; recorded +1 corroboration on sase-jq (the five test_core_vcs_log nodes, and the test_contract_manifest node its description already attributes to sase-iu) and on sase-kd (test_creation_budget_defers_then_converges_next_pass).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ko.1](sase-ko.1.md) | Rust agent\_runners guard provider | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-ko.2](sase-ko.2.md) | Host snapshot, schema, and docs for agent\_runners | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-ko.3](sase-ko.3.md) | Guard skips stop consuming run\_every cadence | ✓ closed | small | 2026-08-12 | 1 | 1 |
| [sase-ko.4](sase-ko.4.md) | Enable the idle guard on bugyi\_chop\_ci\_watch | ✓ closed | xsmall | 2026-08-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ko: Add an agent_runners chop guard and idle-gate bugyi_chop_ci_watch [closed]"]
    n1["sase-ko.1: Rust agent_runners guard provider [closed]"]
    n2["sase-ko.2: Host snapshot, schema, and docs for agent_runners [closed]"]
    n3["sase-ko.3: Guard skips stop consuming run_every cadence [closed]"]
    n4["sase-ko.4: Enable the idle guard on bugyi_chop_ci_watch [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ko.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ko.1/README.md) | [sase-ko.1](sase-ko.1.md) | 1 |
| [bbugyi200.athena.sase-ko.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ko.2/README.md) | [sase-ko.2](sase-ko.2.md) | 1 |
| [bbugyi200.athena.sase-ko.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ko.3/README.md) | [sase-ko.3](sase-ko.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@a0a6ca4`](https://github.com/sase-org/sase-core/commit/a0a6ca4aaa7bc883433c66693773abf21f14e5d3) | feat(axe-chop): add the agent\_runners inhibit\_if guard provider | [sase-ko.1](sase-ko.1.md) | 2026-08-12 16:10:05 EDT |
| sase | [`e5b0b5f`](https://github.com/sase-org/sase/commit/e5b0b5f5ca301def9941ac49f67b5f8a017ee899) | fix(axe): stop guard skips from consuming run\_every cadence | [sase-ko.3](sase-ko.3.md) | 2026-08-12 16:13:27 EDT |
| sase | [`7e8f528`](https://github.com/sase-org/sase/commit/7e8f528b2f3f235ca7a4e3916af404065b728150) | feat(axe): add agent\_runners chop guard preflight | [sase-ko.2](sase-ko.2.md) | 2026-08-12 16:39:18 EDT |
