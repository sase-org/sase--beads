# Bead: sase-r0 — tmux Agent — launch an interactive agent CLI in a new tmux window

[Bead Pages](../README.md) / sase-r0

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.07y](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.07y.md) · **Assignee:** `sase-r0.land`
**Created:** 2026-08-19 11:56:54 EDT · **Closed:** 2026-08-19 18:16:01 EDT
**Plan:** [202608/tmux\_agent\_launcher.md](https://github.com/sase-org/sase--plans/blob/main/202608/tmux_agent_launcher.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/tmux_agent_launcher.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/tmux_agent_launcher.md

<!-- sase:links:end -->

## Description

Pressing `t` in Launch Control, or running `sase tmux-agent`, opens a keyboard-first chooser of every registered agent-CLI provider and drops the chosen one into a fresh, auto-numbered tmux window in the current directory. Both surfaces share one registry-driven catalog, so a newly registered provider plugin appears with no code change here.

## Notes

[2026-08-19T20:42:09Z · sase-qx.land] INTEGRATION from sase-qx.land: tmux Agent catalog already attaches any provider disable as routing_disabled without excluding the row. After soft disables landed, ACE row text and `sase tmux-agent` list/JSON now distinguish modes: hard stays "routing disabled"; soft renders "soft" (explicit tmux launch remains allowed). JSON counts.routing_disabled counts hard only; each entry still carries mode. sase-r0.8 visual snapshot/docs should show the soft status string. Tests: tests/ace/tui/test_tmux_agent_modal.py, tests/tmux_agent/test_catalog.py, tests/tmux_agent/test_cli.py.

[2026-08-19T22:16:01Z · sase-r0.land] Verified complete. All 8 phases closed done. Source matches the plan: tmux_agent config+schema+getters (r0.1); llm_interactive_cli + vendor on 7 providers, fakey supported=False, registry maps (r0.2); sase.tmux_agent catalog/keys/launch_spec/window (r0.3); TmuxRunner/launch/renumber/display-menu, parse_tmux_version promoted for doctor (r0.4); sase tmux-agent with no list subcommand (r0.5); fingerprinted catalog cache (r0.6); Launch Control t + TmuxAgentModal (r0.7); shell-script argv/key/window parity, PNG models_panel_tmux_agent_modal_120x40.png, docs in ace.md/cli.md/configuration.md/plugins.md/agent_providers.md (r0.8). Commits 88a7de4af..aa5249d36. sase bead epic-symbols sase-r0: none.

INTEGRATION: later commits already in this tree. sase-qx.land (4eb0c20b3) distinguished hard vs soft disables in ACE rows, --list, and JSON (counts.routing_disabled is hard-only; entries still carry mode). Docs table includes both states. Unit tests pin the soft string. PNG still mixes ready/not-installed/hard routing-disabled per original polish spec; declined a second soft row because the string is already pinned in tests+docs and the hard-disable visual is the distinctive state. Weekly-limit auto-disable (ae87b1849) and hard-disable launch refusal (44415dddd/351a33084) already flow through get_active_provider_disables; explicit tmux Agent launch still annotates rather than blocks (design decision 7). No remaining epic-caused work.

FOLLOW-UPS:
- completion snapshot drift (r0.1, r0.2) -> +1 sase-pr
- ACE startup flake test_ace_page_fast_startup_is_structurally_quiet (r0.2, r0.5, r0.6) -> +1 sase-oz
- unrelated ACE PNG goldens (r0.8) -> +1 sase-r5
- test-cost ace_page_enter/pilot_pause_delay/textual_app_run_test_enter (r0.8) -> +1 sase-j0
- leak-detector flake test_snapshot_includes_live_config_token_refresh_threads (r0.8) -> DISCOVERED ISSUE on sase-j7 (owns the detector test)
- stale --epic-symbol re-keys (r0.1/r0.2/r0.5/r0.6/r0.7/r0.8 for sase-qt/sase-qy/sase-r1/sase-qx) DECLINED: current Justfile only has sase-n4 entries; those later epics already consumed or re-keyed the leftovers

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-r0.1](sase-r0.1.md) | tmux\_agent configuration section | ✓ closed | small | 2026-08-19 | 1 | 1 |
| [sase-r0.2](sase-r0.2.md) | Interactive-CLI provider descriptor | ✓ closed | small | 2026-08-19 | 1 | 1 |
| [sase-r0.3](sase-r0.3.md) | Catalog, launch-spec, and window-name resolution | ✓ closed | medium | 2026-08-19 | 1 | 1 |
| [sase-r0.4](sase-r0.4.md) | tmux window launch, renumber, and menu rendering | ✓ closed | medium | 2026-08-19 | 1 | 1 |
| [sase-r0.5](sase-r0.5.md) | sase tmux-agent command | ✓ closed | medium | 2026-08-19 | 1 | 1 |
| [sase-r0.6](sase-r0.6.md) | Catalog cache for menu latency | ✓ closed | small | 2026-08-19 | 1 | 1 |
| [sase-r0.7](sase-r0.7.md) | Launch Control \`t\` and the tmux Agent panel | ✓ closed | medium | 2026-08-19 | 1 | 1 |
| [sase-r0.8](sase-r0.8.md) | Parity guarantee, visual snapshot, and documentation | ✓ closed | small | 2026-08-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-r0: tmux Agent — launch an interactive agent CLI in a new tmux window [closed]"]
    n1["sase-r0.1: tmux_agent configuration section [closed]"]
    n2["sase-r0.2: Interactive-CLI provider descriptor [closed]"]
    n3["sase-r0.3: Catalog, launch-spec, and window-name resolution [closed]"]
    n4["sase-r0.4: tmux window launch, renumber, and menu rendering [closed]"]
    n5["sase-r0.5: sase tmux-agent command [closed]"]
    n6["sase-r0.6: Catalog cache for menu latency [closed]"]
    n7["sase-r0.7: Launch Control `t` and the tmux Agent panel [closed]"]
    n8["sase-r0.8: Parity guarantee, visual snapshot, and documentation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n4 -.-> n7
    n5 -.-> n6
    n5 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-r0.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-r0.1/README.md) | [sase-r0.1](sase-r0.1.md) | 1 |
| [bbugyi200.athena.sase-r0.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-r0.2/README.md) | [sase-r0.2](sase-r0.2.md) | 1 |
| [bbugyi200.athena.sase-r0.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-r0.3.md) | [sase-r0.3](sase-r0.3.md) | 1 |
| [bbugyi200.athena.sase-r0.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-r0.4/README.md) | [sase-r0.4](sase-r0.4.md) | 1 |
| [bbugyi200.athena.sase-r0.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-r0.5/README.md) | [sase-r0.5](sase-r0.5.md) | 1 |
| [bbugyi200.athena.sase-r0.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-r0.6/README.md) | [sase-r0.6](sase-r0.6.md) | 1 |
| [bbugyi200.athena.sase-r0.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-r0.7/README.md) | [sase-r0.7](sase-r0.7.md) | 1 |
| [bbugyi200.athena.sase-r0.8](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-r0.8.md) | [sase-r0.8](sase-r0.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`88a7de4`](https://github.com/sase-org/sase/commit/88a7de4af1be4f596cca283c9f61d78350ffb212) | feat(llm): add interactive CLI descriptors and vendor metadata | [sase-r0.2](sase-r0.2.md) | 2026-08-19 12:57:18 EDT |
| sase | [`14204d6`](https://github.com/sase-org/sase/commit/14204d6a48a7188c4c12f66a4c2f55cfea21b093) | feat(config): add tmux\_agent configuration section | [sase-r0.1](sase-r0.1.md) | 2026-08-19 13:29:27 EDT |
| sase | [`be6077c`](https://github.com/sase-org/sase/commit/be6077c7fff3ece4bc40c419565b1ca1338f9eed) | feat(tmux-agent): add catalog, launch-spec, and window-name resolution | [sase-r0.3](sase-r0.3.md) | 2026-08-19 14:00:47 EDT |
| sase | [`45bd0f7`](https://github.com/sase-org/sase/commit/45bd0f7c707b9b837c1579e66edd26d8b864af26) | feat(tmux-agent): add window launch, renumber, and display-menu | [sase-r0.4](sase-r0.4.md) | 2026-08-19 14:34:22 EDT |
| sase | [`b9ece10`](https://github.com/sase-org/sase/commit/b9ece108998721586586628436778d0ddf3d3574) | feat(ace): add Launch Control tmux Agent panel bound to \`t\` | [sase-r0.7](sase-r0.7.md) | 2026-08-19 15:15:37 EDT |
| sase | [`6339525`](https://github.com/sase-org/sase/commit/63395254ea88fa80ebb5adaa08692420d434ee08) | feat(cli): add sase tmux-agent command | [sase-r0.5](sase-r0.5.md) | 2026-08-19 15:21:15 EDT |
| sase | [`4f25812`](https://github.com/sase-org/sase/commit/4f258124327591e3b8cb6598c569192af414e238) | perf(tmux-agent): cache catalog metadata for menu latency | [sase-r0.6](sase-r0.6.md) | 2026-08-19 16:26:11 EDT |
| sase | [`aa5249d`](https://github.com/sase-org/sase/commit/aa5249d36482cedd4c2be1a400b9db4236d60baf) | test(tmux-agent): pin script parity and Launch Control snapshots | [sase-r0.8](sase-r0.8.md) | 2026-08-19 17:56:57 EDT |
