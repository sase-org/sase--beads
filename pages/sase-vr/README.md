# Bead: sase-vr — Nothing installs ruff/mypy from uv.lock, so lint verdicts depend on install date: a lock-faithful venv reports F811/mypy findings CI does not

[Bead Pages](../README.md) / sase-vr

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-um.9.5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-um.9.5.land/README.md) · **Size:** medium
**Created:** 2026-08-29 14:25:01 EDT · **Closed:** 2026-10-29 19:07:05 EDT

## Previously Closed

> ↺ Closed 2026-09-18T18:52:08Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-23T11:10:37Z by a +1 from @0pn--code

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1cs][1] | Adjacent determinism defect: sase-vr covers ruff/mypy from uv.lock, this bead covers the Textual dev/CI split and install-upgrade semantics |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1cs/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-um.9.5.4 (note #10) during epic sase-um.9.5 ("Complete the
interrupted sase-um.9 release-gate landing"), routed to a task by sase-um.9.5.land on
2026-08-29.

`uv.lock` pins `ruff==0.15.4` and `mypy==1.19.1`, but nothing in the normal install path
installs from the lock. Both `just install` (Justfile:173,
`uv pip install --python ... --no-sources ... -e ".[dev]"`) and CI's setup resolve
`ruff` and `mypy` from `pyproject.toml`'s unconstrained `[dev]` entries
(pyproject.toml:62-63), so each install picks up whatever the index publishes that day.

The consequence is that lint verdicts depend on install date rather than on the tree.
An agent or contributor who builds a lock-faithful environment (`uv sync`, which is the
documented path in sibling repos and the path phase sase-um.9.5.5 used for bugyi-chops)
gets the older locked tools and sees F811 and mypy diagnostics that `just lint` and the
CI lint job do not report -- and the reverse is equally possible once the index moves
past whatever CI last resolved. Neither result is wrong; there is simply no single
declared answer to "which ruff and mypy define this repo's lint gate".

\## Scope

Decide which source of truth wins and make the other agree, rather than patching one
symptom:

- If the lock is authoritative, install the dev toolchain from it (or pin ruff and mypy
  in `[dev]` to the locked versions) so a lock-faithful venv and CI run the same gate.
- If the floating index is authoritative, the lock's ruff/mypy entries should not be
  treated as reproducible and the discrepancy should be documented so nobody debugs a
  phantom lint failure again.

Either way the acceptance test is the same: create a fresh environment by the documented
path, run `just lint`, and get the same verdict CI gets on the same SHA.

---

\## Bug

- **Location:** `uv.lock (ruff 0.15.4 at line 1921, mypy 1.19.1 at line 1149) vs pyproject.toml:62-63 unconstrained [dev] entries and Justfile:173 uv pip install -e ".[dev]"`

Observed while landing epic sase-um.9.5 on 2026-08-29: a lock-faithful local venv failed ruff F811 and mypy checks that the CI lint job passed on the same SHA. Confirm by creating one environment with uv sync (locked ruff 0.15.4 / mypy 1.19.1) and one with just install (index-resolved), then running just lint in each on the same commit.

Agents cannot trust a green local just lint to mean CI lint is green, or a red one to mean a real defect. Time is spent either fixing phantom findings or discovering real ones only after a CI round-trip.

## Notes

[2026-10-29T23:07:05Z · sase-1pn.land] The lock-faithful Ruff/mypy formatter-tool pins and setup guards are present in landed commit 995c451c38. Primary wrapped check passed as ToolRun 95cc2429d044090509d7d137619d9c36; 
┌───────────────────────────────────────────────────────┐
│                RUNNING: just fix                      │
└───────────────────────────────────────────────────────┘

---------- Formatting Python with ruff... ----------
12943 files left unchanged

---------- Fixing Python with ruff... ----------
All checks passed!

---------- Rendering generated docs... ----------

---------- Rendering sase-backed docs... ----------
[render_keymap_macro_reference] ok

---------- Formatting Markdown with prettier... ----------
AGENTS.md 124ms (unchanged)
CLAUDE.md 81ms (unchanged)
CONTRIBUTING.md 12ms (unchanged)
demos/README.md 49ms (unchanged)
docs/_templates/concept.md 8ms (unchanged)
docs/_templates/how-to.md 6ms (unchanged)
docs/_templates/hub.md 6ms (unchanged)
docs/_templates/reference.md 4ms (unchanged)
docs/_templates/tutorial.md 6ms (unchanged)
docs/ace.md 69ms (unchanged)
docs/agent_sessions.md 10ms (unchanged)
docs/agents_sidecar.md 6ms (unchanged)
docs/axe.md 15ms (unchanged)
docs/beads.md 22ms (unchanged)
docs/blog/index.md 6ms (unchanged)
docs/blog/posts/axe-background-daemon.md 26ms (unchanged)
docs/blog/posts/beads-and-sdd.md 29ms (unchanged)
docs/blog/posts/changespecs-in-practice.md 29ms (unchanged)
docs/blog/posts/commit-workflows-plugins.md 57ms (unchanged)
docs/blog/posts/macros-in-depth.md 30ms (unchanged)
docs/blog/posts/prompt-widget-and-nvim.md 36ms (unchanged)
docs/blog/posts/structured-agentic-software-engineering.md 59ms (unchanged)
docs/blog/posts/telegram-mobile-agents.md 43ms (unchanged)
docs/blog/posts/whats-next-memory-mobile-web.md 20ms (unchanged)
docs/blog/posts/why-coding-agents-need-orchestration.md 92ms (unchanged)
docs/cli.md 8ms (unchanged)
docs/commit_workflows.md 10ms (unchanged)
docs/concepts/agents.md 10ms (unchanged)
docs/concepts/automation.md 11ms (unchanged)
docs/concepts/index.md 9ms (unchanged)
docs/concepts/landing.md 10ms (unchanged)
docs/concepts/memory.md 9ms (unchanged)
docs/concepts/prompts.md 10ms (unchanged)
docs/concepts/providers.md 9ms (unchanged)
docs/concepts/work-units.md 11ms (unchanged)
docs/configuration.md 92ms (unchanged)
docs/content_layout.md 5ms (unchanged)
docs/contribute/acknowledgements.md 23ms (unchanged)
docs/contribute/agents-sidecar-sync.md 36ms (unchanged)
docs/contribute/architecture.md 67ms (unchanged)
docs/contribute/artifacts-pane-contract.md 56ms (unchanged)
docs/contribute/artifacts-pane-visual-grammar.md 71ms (unchanged)
docs/contribute/commit-workflow-orchestrator.md 183ms (unchanged)
docs/contribute/development.md 196ms (unchanged)
docs/contribute/fakey.md 22ms (unchanged)
docs/contribute/footprint.md 23ms (unchanged)
docs/contribute/index.md 7ms (unchanged)
docs/contribute/instruction-bundle-internals.md 27ms (unchanged)
docs/contribute/integration-apis.md 46ms (unchanged)
docs/contribute/llm-invocation.md 63ms (unchanged)
docs/contribute/mobile-gateway-api.md 36ms (unchanged)
docs/contribute/mobile-mvp-runbook.md 38ms (unchanged)
docs/contribute/monitor-completion.md 5ms (unchanged)
docs/contribute/perf-runbook.md 197ms (unchanged)
docs/contribute/plugin-api.md 55ms (unchanged)
docs/contribute/reader-testing.md 8ms (unchanged)
docs/contribute/release-safety.md 14ms (unchanged)
docs/contribute/release-train.md 35ms (unchanged)
docs/contribute/rust-backend.md 160ms (unchanged)
docs/contribute/sdd-storage.md 45ms (unchanged)
docs/contribute/telemetry.md 39ms (unchanged)
docs/contribute/tool-run-receipts.md 18ms (unchanged)
docs/contribute/tui-rendering.md 15ms (unchanged)
docs/contribute/vcs-provider-api.md 13ms (unchanged)
docs/contribute/workspace-provider.md 43ms (unchanged)
docs/contribute/writing-docs.md 27ms (unchanged)
docs/guides/add-existing-repository.md 6ms (unchanged)
docs/guides/choose-providers-models.md 7ms (unchanged)
docs/guides/configure-essentials.md 8ms (unchanged)
docs/guides/diagnose-with-doctor.md 7ms (unchanged)
docs/guides/find-and-replay-prompt.md 8ms (unchanged)
docs/guides/get-automated-code-review.md 8ms (unchanged)
docs/guides/hand-a-result-to-another-agent.md 6ms (unchanged)
docs/guides/index.md 6ms (unchanged)
docs/guides/plan-multi-agent-change.md 7ms (unchanged)
docs/guides/recover-interrupted-agent.md 7ms (unchanged)
docs/guides/reuse-prompt-with-macros.md 5ms (unchanged)
docs/guides/review-and-land-change.md 6ms (unchanged)
docs/guides/run-agents-in-parallel.md 6ms (unchanged)
docs/guides/schedule-recurring-work.md 8ms (unchanged)
docs/guides/setup-completion-editor.md 10ms (unchanged)
docs/guides/unstick-queued-agent.md 7ms (unchanged)
docs/images/blog/one_prompt_provider_clis.prompt.md 8ms (unchanged)
docs/images/blog/prompt_burrito.prompt.md 7ms (unchanged)
docs/images/blog/window_farm_vs_control_tower.prompt.md 7ms (unchanged)
docs/images/commit-workflow-infographic.critique.md 26ms (unchanged)
docs/images/commit-workflow-infographic.prompt.md 12ms (unchanged)
docs/images/infographic-style-brief.md 15ms (unchanged)
docs/images/macro-resolution-infographic.critique.md 7ms (unchanged)
docs/images/macro-resolution-infographic.prompt.md 11ms (unchanged)
docs/images/rust-backend-boundary-infographic.critique.md 32ms (unchanged)
docs/images/rust-backend-boundary-infographic.prompt.md 6ms (unchanged)
docs/images/sase_overview.critique.md 7ms (unchanged)
docs/images/sase_overview.prompt.md 6ms (unchanged)
docs/images/sase_tui_tabs_infographic.critique.md 33ms (unchanged)
docs/images/sase_tui_tabs_infographic.prompt.md 5ms (unchanged)
docs/images/sase-rust-core-integration.critique.md 27ms (unchanged)
docs/images/sase-rust-core-integration.prompt.md 4ms (unchanged)
docs/images/sase-telegram-integration.critique.md 25ms (unchanged)
docs/images/sase-telegram-integration.prompt.md 9ms (unchanged)
docs/images/workflow-execution-infographic.critique.md 64ms (unchanged)
docs/images/workflow-execution-infographic.prompt.md 9ms (unchanged)
docs/images/zorg-zettel-vision-infographic.critique.md 41ms (unchanged)
docs/index.md 4ms (unchanged)
docs/init.md 4ms (unchanged)
docs/instruction_bundles.md 5ms (unchanged)
docs/llms.md 47ms (unchanged)
docs/macros.md 17ms (unchanged)
docs/mobile_gateway.md 4ms (unchanged)
docs/monitors.md 5ms (unchanged)
docs/notifications.md 10ms (unchanged)
docs/plugins.md 8ms (unchanged)
docs/reference/agent-attachments.md 95ms (unchanged)
docs/reference/agent-auto-restart.md 31ms (unchanged)
docs/reference/agent-revive-log.md 9ms (unchanged)
docs/reference/agents/agent-clans.md 42ms (unchanged)
docs/reference/agents/agent-holds.md 8ms (unchanged)
docs/reference/agents/agent-launches.md 15ms (unchanged)
docs/reference/agents/agent-sessions.md 45ms (unchanged)
docs/reference/agents/agent-tribes.md 32ms (unchanged)
docs/reference/agents/hood-sync.md 65ms (unchanged)
docs/reference/agents/index.md 6ms (unchanged)
docs/reference/agents/initialization.md 50ms (unchanged)
docs/reference/agents/machine-initialization.md 11ms (unchanged)
docs/reference/agents/memory-initialization.md 37ms (unchanged)
docs/reference/agents/output-variables.md 22ms (unchanged)
docs/reference/agents/service-host.md 40ms (unchanged)
docs/reference/agents/workspaces.md 60ms (unchanged)
docs/reference/artifact-links.md 41ms (unchanged)
docs/reference/artifact-references.md 52ms (unchanged)
docs/reference/automation/index.md 7ms (unchanged)
docs/reference/automation/mentors.md 33ms (unchanged)
docs/reference/automation/monitor-operations.md 39ms (unchanged)
docs/reference/automation/monitors.md 88ms (unchanged)
docs/reference/automation/notification-cli.md 36ms (unchanged)
docs/reference/automation/notification-gates.md 78ms (unchanged)
docs/reference/automation/notification-storage.md 7ms (unchanged)
docs/reference/automation/notification-tags.md 18ms (unchanged)
docs/reference/automation/notification-types.md 73ms (unchanged)
docs/reference/automation/notifications.md 86ms (unchanged)
docs/reference/automation/scheduler-configuration.md 14ms (unchanged)
docs/reference/automation/scheduler-default-routines.md 67ms (unchanged)
docs/reference/automation/scheduler-description-grammar.md 15ms (unchanged)
docs/reference/automation/scheduler-housekeeping.md 39ms (unchanged)
docs/reference/automation/scheduler-jobs.md 86ms (unchanged)
docs/reference/automation/scheduler.md 43ms (unchanged)
docs/reference/automation/sudo.md 45ms (unchanged)
docs/reference/automation/tools.md 75ms (unchanged)
docs/reference/cli-notes.md 20ms (unchanged)
docs/reference/config/ace-behavior.md 43ms (unchanged)
docs/reference/config/ace-keymap-configuration.md 10ms (unchanged)
docs/reference/config/ace-prompts.md 43ms (unchanged)
docs/reference/config/agents-and-runners.md 43ms (unchanged)
docs/reference/config/agents.md 25ms (unchanged)
docs/reference/config/artifacts.md 21ms (unchanged)
docs/reference/config/automation-behavior.md 22ms (unchanged)
docs/reference/config/automation.md 35ms (unchanged)
docs/reference/config/core-behavior.md 36ms (unchanged)
docs/reference/config/core.md 8ms (unchanged)
docs/reference/config/display-and-reading.md 8ms (unchanged)
docs/reference/config/feature-flags.md 25ms (unchanged)
docs/reference/config/files-and-merging.md 18ms (unchanged)
docs/reference/config/finalizers.md 23ms (unchanged)
docs/reference/config/index.md 38ms (unchanged)
docs/reference/config/integrations-behavior.md 12ms (unchanged)
docs/reference/config/integrations.md 19ms (unchanged)
docs/reference/config/llm-provider-behavior.md 49ms (unchanged)
docs/reference/config/llm-provider.md 60ms (unchanged)
docs/reference/config/memory.md 8ms (unchanged)
docs/reference/config/monitor-behavior.md 5ms (unchanged)
docs/reference/config/needs-description.md 218ms (unchanged)
docs/reference/config/prompts-and-tools.md 41ms (unchanged)
docs/reference/config/prompts.md 36ms (unchanged)
docs/reference/config/repositories-behavior.md 43

… and 14855 more characters

## +1 Evidence

> **+1** by `0pn--code` · 2026-09-23 07:10:37 EDT
> **Observed since:** 2026-09-23 07:01:17 EDT
>
> Independent post-close reproduction on master 2026-09-23: just install resolves Textual 8.2.8 / Rich 15.0.0 from pyproject while uv.lock pins 8.0.1 / 14.3.3, so CI fast lanes run a newer Textual than local dev. The drift caused a CI-only failure of tests/ace/tui/modals/test_preview_panel_modal_geometry.py::test_preview_modal_resize_recomputes_geometry (8.2.8 forwards screen Resize from a set_timer callback; the test asserted after bare pauses). Impact: Master Gate red on timing-sensitive TUI tests that pass locally. Same install-ignores-lock root cause as the ruff/mypy verdict drift.

## Lineage

```mermaid
flowchart TD
    n0["sase-vr: Nothing installs ruff/mypy from uv.lock, so lint verdicts depend on install date: a lock-faithful venv reports F811/mypy findings CI does not [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0pn--1][1] | verify follow-up: confirm follow-up bead state for final summary | 1 |
| read-by | [agent:research.2i.cld][2] | Evidence for E3/E4 epic scoping (lint toolchain determinism, routing, adoption) | 1 |
| read-by | [agent:research.2i.final][3] | Lead E3/E4 research: check prerequisite/neighbor bead status and scope for landing criteria | 1 |
| read-by | [agent:research.30.cld][4] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1ah.1][5] | Coordinate install-provenance scope for E4 phase 1 | 1 |
| read-by | [agent:sase-1lh.1][6] | Check whether existing task beads cover the clean-base Rich/Python 3.14 rendering failures | 1 |
| read-by | [agent:sase-1pn.4][7] | Need both assigned task descriptions and notes before resolving their phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pn.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.1/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.1/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pn.4/README.md

<!-- sase:referenced-by:end -->
