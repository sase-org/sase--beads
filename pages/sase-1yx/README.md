# Bead: sase-1yx — Bob → SASE agent loop · epics 2–5

[Bead Pages](../README.md) / sase-1yx

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.land`
**Created:** 2026-12-15 15:40:19 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_loop_umbrella.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 15 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md

<!-- sase:links:end -->

## Description

#agent on an open Bob task yields one named SASE worker and a truthful 20-second review; each loop epic is built unattended and goes live only through its own rollout gate

## Notes

[2026-12-17T12:26:11Z · sase-1yx.6.1.12.1.land] DISCOVERED ISSUE: While landing sase-1yx.6.1.12.1, I traced lost Bob failure notices to sase-1yx.4.1.11 commit cbbaa35. SaseNotifier.notify sets dedup_key but calls upsert_notification without plus_one_note. On source SASE a83f10217f/core 4d19cad6 with an isolated test home the call raises ValueError (dedup_key requires plus_one_note) wrapped by SaseApiError. The real finalizer failure fixture records one launch_failed ledger key and zero matching stored notifications. A direct test with a safe plus_one_note creates then coalesces to one row. No duplicate task found. The proof repair in sase-1yx.6.1.12.1 will address this mismatch and assert delivery, so no parallel worker is needed.

[2026-12-17T14:16:53Z · research.9n.cdx] Phase 8 integration check for #agent_research. In sase-research-artifacts 20eb887, xprompts/research_swarm.md gates lead registration on run_linker or plan. tests/test_macro_loading.py::test_research_swarm_defaults_to_three_expanded_agents explicitly expects no registration command. Exercise the default dispatch with registration required even when both switches are off. Also test the linker path. The bound lead remains .final, but .linker adds and registers the canonical plain Markdown, so the immutable file:explicit identity must come from that publication, separate from the lead page. Keep one research-highlights ADD and check missing registration cannot satisfy delivery.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1yx.1](sase-1yx.1.md) | Prep · supersede the dev hop-3 planner and give this epic one Bob chip | ✓ closed | small | 2026-12-15 | 1 | 0 |
| [sase-1yx.10](sase-1yx.10.md) | Epic 5 · delight, answer from the card, status counts, goals | ◐ in_progress | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.11](sase-1yx.11.md) | Go live · epic 5 delight | ◐ in_progress | small | 2026-12-15 | 1 | 0 |
| [sase-1yx.2](sase-1yx.2.md) | Rails · survive reboots and failed gates for a multi-week run | ✓ closed | large | 2026-12-15 | 1 | 0 |
| [sase-1yx.3](sase-1yx.3.md) | Pilot · identity live on every host, stuck agent notes settled | ✓ closed | medium | 2026-12-15 | 1 | 0 |
| [sase-1yx.4](sase-1yx.4.md) | Epic 2 · #agent dispatch: one tag becomes one named, gated worker | ✓ closed | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.5](sase-1yx.5.md) | Go live · epic 2 dispatch on athena | ✓ closed | medium | 2026-12-15 | 1 | 0 |
| [sase-1yx.6](sase-1yx.6.md) | Epic 3 · enforcement, approved launch, honest review, Agent Card actions | ✓ closed | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.7](sase-1yx.7.md) | Go live · epic 3 approved launch and the Agent Card | ✓ closed | medium | 2026-12-15 | 1 | 2 |
| [sase-1yx.8](sase-1yx.8.md) | Epic 4 · real mix, plan and research delegation, Delegate, Agents dash | ✓ closed | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.9](sase-1yx.9.md) | Go live · epic 4 plan and research modes | ◐ in_progress | small | 2026-12-15 | 1 | 0 |

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.1/README.md) | [sase-1yx.1](sase-1yx.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10/README.md) | [sase-1yx.10](sase-1yx.10.md) | 0 |
| [bbugyi200.athena.sase-1yx.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.11/README.md) | [sase-1yx.11](sase-1yx.11.md) | 0 |
| [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) | [sase-1yx.2](sase-1yx.2.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.1/README.md) | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.2/README.md) | [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md) | [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.4/README.md) | [sase-1yx.2.1.1.1.4](sase-1yx.2.1.1.1.4.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md) | [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.2/README.md) | [sase-1yx.2.1.2](sase-1yx.2.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.3/README.md) | [sase-1yx.2.1.3](sase-1yx.2.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md) | [sase-1yx.2.1.4.1.1](sase-1yx.2.1.4.1.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md) | [sase-1yx.2.1.4.1.2](sase-1yx.2.1.4.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.3/README.md) | [sase-1yx.2.1.4.1.3](sase-1yx.2.1.4.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.1.land.md) | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2 |
| [bbugyi200.athena.sase-1yx.2.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md) | [sase-1yx.2.1.5](sase-1yx.2.1.5.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.6/README.md) | [sase-1yx.2.1.6](sase-1yx.2.1.6.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.7/README.md) | [sase-1yx.2.1.7](sase-1yx.2.1.7.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) | [sase-1yx.2.1](sase-1yx.2.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.3.md) | [sase-1yx.3](sase-1yx.3.md) | 0 |
| [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) | [sase-1yx.4](sase-1yx.4.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md) | [sase-1yx.4.1.10](sase-1yx.4.1.10.md) | 1 |
| [bbugyi200.athena.sase-1yx.4.1.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.11/README.md) | [sase-1yx.4.1.11](sase-1yx.4.1.11.md) | 1 |
| [bbugyi200.athena.sase-1yx.4.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.1.12.md) | [sase-1yx.4.1.12](sase-1yx.4.1.12.md) | 1 |
| [bbugyi200.athena.sase-1yx.4.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.3/README.md) | [sase-1yx.4.1.3](sase-1yx.4.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.4.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.7/README.md) | [sase-1yx.4.1.7](sase-1yx.4.1.7.md) | 1 |
| [bbugyi200.athena.sase-1yx.4.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md) | [sase-1yx.4.1.8](sase-1yx.4.1.8.md) | 1 |
| [bbugyi200.athena.sase-1yx.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md) | [sase-1yx.4.1](sase-1yx.4.1.md) | 2 |
| [bbugyi200.athena.sase-1yx.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.5.md) | [sase-1yx.5](sase-1yx.5.md) | 0 |
| [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.md) | [sase-1yx.6](sase-1yx.6.md) | 0 |
| [bbugyi200.athena.sase-1yx.6.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.1/README.md) | [sase-1yx.6.1.1](sase-1yx.6.1.1.md) | 2 |
| [bbugyi200.athena.sase-1yx.6.1.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.10.md) | [sase-1yx.6.1.10](sase-1yx.6.1.10.md) | 0 |
| [bbugyi200.athena.sase-1yx.6.1.10.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.10.1.1.md) | [sase-1yx.6.1.10.1.1](sase-1yx.6.1.10.1.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.10.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.10.1.2/README.md) | [sase-1yx.6.1.10.1.2](sase-1yx.6.1.10.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.10.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.10.1.3/README.md) | [sase-1yx.6.1.10.1.3](sase-1yx.6.1.10.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.10.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.10.1.4/README.md) | [sase-1yx.6.1.10.1.4](sase-1yx.6.1.10.1.4.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.10.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.10.1.land.md) | [sase-1yx.6.1.10.1](sase-1yx.6.1.10.1.md) | 2 |
| [bbugyi200.athena.sase-1yx.6.1.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.11/README.md) | [sase-1yx.6.1.11](sase-1yx.6.1.11.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.md) | [sase-1yx.6.1.12](sase-1yx.6.1.12.md) | 0 |
| [bbugyi200.athena.sase-1yx.6.1.12.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.1/README.md) | [sase-1yx.6.1.12.1.1](sase-1yx.6.1.12.1.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.12.1.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.2.md) | [sase-1yx.6.1.12.1.2](sase-1yx.6.1.12.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.12.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.3/README.md) | [sase-1yx.6.1.12.1.3](sase-1yx.6.1.12.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.12.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.4.md) | [sase-1yx.6.1.12.1.4](sase-1yx.6.1.12.1.4.md) | 4 |
| [bbugyi200.athena.sase-1yx.6.1.12.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.5.md) | [sase-1yx.6.1.12.1.5](sase-1yx.6.1.12.1.5.md) | 3 |
| [bbugyi200.athena.sase-1yx.6.1.12.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.6/README.md) | [sase-1yx.6.1.12.1.6](sase-1yx.6.1.12.1.6.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.12.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.land.md) | [sase-1yx.6.1.12.1](sase-1yx.6.1.12.1.md) | 3 |
| [bbugyi200.athena.sase-1yx.6.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.2/README.md) | [sase-1yx.6.1.2](sase-1yx.6.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.3/README.md) | [sase-1yx.6.1.3](sase-1yx.6.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.6.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.4/README.md) | [sase-1yx.6.1.4](sase-1yx.6.1.4.md) | 2 |
| [bbugyi200.athena.sase-1yx.6.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.5/README.md) | [sase-1yx.6.1.5](sase-1yx.6.1.5.md) | 0 |

… and 31 more agents

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@ff8aa0a`](https://github.com/bobs-org/sase-bob/commit/ff8aa0a9b7662afae23d42da11c2deb75b9607d6) | feat(dispatch): add the inert dispatch ledger, bob task type, and strict routing | [sase-1yx.4.1.3](sase-1yx.4.1.3.md) | 2026-12-15 19:08:12 EST |
| sase | [`5d35c39`](https://github.com/sase-org/sase/commit/5d35c390322f2984fa7b00c50c17362d01457c0a) | fix(gate-turn): take a declared failed branch when an accepted gate command fails | [sase-1yx.2.1.3](sase-1yx.2.1.3.md) | 2026-12-15 19:24:46 EST |
| sase | [`04155e7`](https://github.com/sase-org/sase/commit/04155e757dd2ede61f68caa4616bb5adfca3d4fb) | fix(install): keep git, URL, and path plugin sources in install-dev planning | [sase-1yx.2.1.6](sase-1yx.2.1.6.md) | 2026-12-15 19:31:29 EST |
| sase | [`d579004`](https://github.com/sase-org/sase/commit/d579004b2c7f5ac5d2c91a8078773d9311c215cd) | docs(wait): describe cross-project routing for bead= waits | [sase-1yx.2.1.7](sase-1yx.2.1.7.md) | 2026-12-15 19:38:44 EST |
| sase-core | [`sase-core@b2b07fc`](https://github.com/sase-org/sase-core/commit/b2b07fc402b765cb66fa85690080f8b89ca467a0) | feat(bead): add the epic re-arm reducer and epic\_rearm\_evaluate binding | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2026-12-15 20:34:26 EST |
| sase | [`93b59ce`](https://github.com/sase-org/sase/commit/93b59ce8771d14149e33395492e680f30d15f931) | feat(core): add the epic re-arm facade over the sase-core reducer | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2026-12-15 20:36:18 EST |
| sase | [`62abb2c`](https://github.com/sase-org/sase/commit/62abb2c00a1a9175584232a2310f59cda8e9ee0d) | feat(bead): re-arm reboot-killed epic waiters through a durable guarded proc | [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) | 2026-12-15 21:56:11 EST |
| sase | [`157dfd2`](https://github.com/sase-org/sase/commit/157dfd2a5283975360f0323f1675ac621e794c96) | fix(tui-kill): never target a gate with a running decision from any kill selection | [sase-1yx.2.1.4.1.2](sase-1yx.2.1.4.1.2.md) | 2026-12-15 21:59:10 EST |
| sase | [`d98be1f`](https://github.com/sase-org/sase/commit/d98be1fec150afda421672431226ae2df99a1d3d) | fix(install-venv): build sase\_core\_rs from a core at or past sase-core-revision.txt | [sase-1yx.2.1.5](sase-1yx.2.1.5.md) | 2026-12-15 23:02:27 EST |
| sase | [`0263557`](https://github.com/sase-org/sase/commit/0263557d84395178f03df0084b007047236b9919) | feat(agent): guard gate-owned processes from non-gate kills | [sase-1yx.2.1.4.1.1](sase-1yx.2.1.4.1.1.md) | 2026-12-15 23:32:10 EST |
| sase | [`fa5ebf8`](https://github.com/sase-org/sase/commit/fa5ebf84b5cb5ada8dd894ddaa77003bf2496378) | feat(axe): re-arm epic waiters a reboot killed with the epic\_rearm job | [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) | 2026-12-15 23:33:06 EST |
| sase-bob | [`sase-bob@2a34d1f`](https://github.com/bobs-org/sase-bob/commit/2a34d1fa8081d5c74c461ff2853946d5be0789bc) | feat(dispatch): add the default-off dispatch tick and #agent intake | [sase-1yx.4.1.7](sase-1yx.4.1.7.md) | 2026-12-15 23:46:12 EST |
| sase-bob | [`sase-bob@04717bb`](https://github.com/bobs-org/sase-bob/commit/04717bb6c0ffd0677f45e5a1ba710fcfe73681c1) | feat(dispatch): draft one bob bead per reserved request and claim its task | [sase-1yx.4.1.8](sase-1yx.4.1.8.md) | 2026-12-16 00:13:42 EST |
| sase | [`3d92f8a`](https://github.com/sase-org/sase/commit/3d92f8a70f15ac6ec603a5c570af81eea26158fa) | feat(axe): post same-boot crash notices and jump re-arm notices to the land agent | [sase-1yx.2.1.1.1.4](sase-1yx.2.1.1.1.4.md) | 2026-12-16 00:44:43 EST |
| sase-bob | [`sase-bob@d00414a`](https://github.com/bobs-org/sase-bob/commit/d00414a0a11206872d81ea817626dd8c1fbbda61) | feat(dispatch): gate every launch behind one Launch \<bead\>? gate with drift re-check, Drop, and revoke | [sase-1yx.4.1.10](sase-1yx.4.1.10.md) | 2026-12-16 00:47:19 EST |
| sase--plans | [`sase--plans@b951a5c`](https://github.com/sase-org/sase--plans/commit/b951a5c6371e86a2e99d6cf72ab897f71fe5a613) | chore(plans): mark rearm\_dead\_epic\_waiters epic plan done | [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) | 2026-12-16 07:46:18 EST |
| sase | [`a7bc52c`](https://github.com/sase-org/sase/commit/a7bc52cf64b2c12c3c78817da236750d54fda5c3) | test(gate): prove creator kills leave live gate trees intact | [sase-1yx.2.1.4.1.3](sase-1yx.2.1.4.1.3.md) | 2026-12-16 07:49:24 EST |
| sase-bob | [`sase-bob@cbbaa35`](https://github.com/bobs-org/sase-bob/commit/cbbaa356635615f4a6c7cd2873e5c54e401b44ed) | feat(dispatch): harvest named agents onto notes every tick | [sase-1yx.4.1.11](sase-1yx.4.1.11.md) | 2026-12-16 08:21:06 EST |
| sase | [`9e7f0e4`](https://github.com/sase-org/sase/commit/9e7f0e43051d5b8e04fc088f0f87750e65650c68) | feat(monitor): notify reboot-lost monitors and re-arm pure sleep waits | [sase-1yx.2.1.2](sase-1yx.2.1.2.md) | 2026-12-16 08:27:04 EST |
| sase-bob | [`sase-bob@17aa3b6`](https://github.com/bobs-org/sase-bob/commit/17aa3b65b73bfed5b208f927cabc0f59806bd963) | test(dispatch): prove crash recovery against a real debug bob | [sase-1yx.4.1.12](sase-1yx.4.1.12.md) | 2026-12-16 09:03:15 EST |
| sase | [`b55fc94`](https://github.com/sase-org/sase/commit/b55fc94ea8463207a263183d7eb91c99e04a1ea3) | fix(agent-kill): guard live gate decisions during row kills | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2026-12-16 09:56:28 EST |
| sase--plans | [`sase--plans@6eef040`](https://github.com/sase-org/sase--plans/commit/6eef040d9cfb2f236de11e215080f46f01ef898e) | docs(plan): mark gate kill guard plan complete | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2026-12-16 09:58:35 EST |
| sase-bob | [`sase-bob@23fc15d`](https://github.com/bobs-org/sase-bob/commit/23fc15d58256698be84aee3f1b4c6ceaf54b8052) | fix(harvest): never credit another run of the same name to a manual-bind note | [sase-1yx.4.1](sase-1yx.4.1.md) | 2026-12-16 10:13:49 EST |
| sase--plans | [`sase--plans@8ad9312`](https://github.com/sase-org/sase--plans/commit/8ad9312e6ed128729a55c2a0d3646b13387a180e) | chore(plans): mark the Bob loop epic 2 dispatch plan done | [sase-1yx.4.1](sase-1yx.4.1.md) | 2026-12-16 10:15:06 EST |
| sase--plans | [`sase--plans@ba02d6e`](https://github.com/sase-org/sase--plans/commit/ba02d6eeaa98155f84cf8043824b71dc7e676c66) | docs(plan): mark rails reboot and gate fixes plan complete | [sase-1yx.2.1](sase-1yx.2.1.md) | 2026-12-16 10:27:27 EST |
| sase-core | [`sase-core@920041f`](https://github.com/sase-org/sase-core/commit/920041f87c40d2b70093615f19ce1212c825f3a5) | feat(bead): add approved-launch journal and evaluator | [sase-1yx.6.1.2](sase-1yx.6.1.2.md) | 2026-12-16 12:07:02 EST |
| sase-core | [`sase-core@6b72724`](https://github.com/sase-org/sase-core/commit/6b7272465d9d1eeae2c3fdec117ce8334ba10281) | feat(beads): add bead return record and close.require\_evidence | [sase-1yx.6.1.3](sase-1yx.6.1.3.md) | 2026-12-16 12:08:13 EST |
| sase-core | [`sase-core@75538db`](https://github.com/sase-org/sase-core/commit/75538db216ff686db0538f48d03eba134c07ac79) | feat(beads): enforce return contract on status updates and evidence kinds | [sase-1yx.6.1.7.1.1](sase-1yx.6.1.7.1.1.md) | 2026-12-16 13:12:28 EST |
| sase-core | [`sase-core@3fb4d4f`](https://github.com/sase-org/sase-core/commit/3fb4d4f70585db4e48c58cd3379982e5261e9ffd) | feat(bead): expose active\_blocker\_ids through PyO3 | [sase-1yx.6.1.1](sase-1yx.6.1.1.md) | 2026-12-16 13:41:52 EST |
| sase | [`36b700c`](https://github.com/sase-org/sase/commit/36b700c4bb5febee8ef841c81af951ed0cc26687) | feat(bead): refuse task launch when a bead has active blockers | [sase-1yx.6.1.1](sase-1yx.6.1.1.md) | 2026-12-16 13:47:50 EST |
| sase-core | [`sase-core@45f8d41`](https://github.com/sase-org/sase-core/commit/45f8d41f349968c5659db114627906a1f5cfd12e) | feat(agent-scan): add host completion verdict API | [sase-1yx.6.1.4](sase-1yx.6.1.4.md) | 2026-12-16 14:08:37 EST |
| sase | [`b3d4a03`](https://github.com/sase-org/sase/commit/b3d4a0349c47c5fb587c0ab481277a207dcd21b6) | feat(agent): add host completion lookup and settlement | [sase-1yx.6.1.4](sase-1yx.6.1.4.md) | 2026-12-16 14:10:59 EST |
| sase | [`3b07b83`](https://github.com/sase-org/sase/commit/3b07b83a02fbaf535f3986465293a04ebf4cb12d) | feat(bead): add approved-launch admission phase with flag, tick, and CLI | [sase-1yx.6.1.6](sase-1yx.6.1.6.md) | 2026-12-16 16:47:46 EST |
| sase | [`fa10cef`](https://github.com/sase-org/sase/commit/fa10cef62cfb4db3b29f5d44a38391ddea77d38d) | feat(bead): record and display returns through the CLI | [sase-1yx.6.1.7.1.2](sase-1yx.6.1.7.1.2.md) | 2026-12-16 17:56:51 EST |
| sase | [`b1cbeb0`](https://github.com/sase-org/sase/commit/b1cbeb07d690eacf11f7157d83bf4813489591dd) | feat(bead): stamp return policy on typed create and refuse done-closes with exit 2 | [sase-1yx.6.1.7.1.3](sase-1yx.6.1.7.1.3.md) | 2026-12-16 18:41:13 EST |
| sase | [`721287c`](https://github.com/sase-org/sase/commit/721287cb1cdf88f7ea1ab4db6b2ad349b9f6e903) | feat(finalizer): validate bead returns before close | [sase-1yx.6.1.7.1.4](sase-1yx.6.1.7.1.4.md) | 2026-12-16 19:58:48 EST |
| sase | [`4df43b5`](https://github.com/sase-org/sase/commit/4df43b5d33666637c15d237b130e86adb21289d1) | test(finalizer): prove checkpoint-resume close refuses missing returns | [sase-1yx.6.1.7.1.5](sase-1yx.6.1.7.1.5.md) | 2026-12-16 20:19:20 EST |
| sase--plans | [`sase--plans@c60f4f7`](https://github.com/sase-org/sase--plans/commit/c60f4f7ee0498df1bee445324a44fb1e43f03454) | chore(plans): mark bead\_return\_enforcement epic done | [sase-1yx.6.1.7.1](sase-1yx.6.1.7.1.md) | 2026-12-16 20:36:30 EST |
| sase | [`a7c1daa`](https://github.com/sase-org/sase/commit/a7c1daa680810d94a3b89361c39b4d4680bffd2b) | chore(symvision): re-key HostCompletion lookup whitelist onto sase-1yx.6.1 | [sase-1yx.6.1.9](sase-1yx.6.1.9.md) | 2026-12-16 21:35:56 EST |
| sase-bob | [`sase-bob@03ae631`](https://github.com/bobs-org/sase-bob/commit/03ae631661e08c4a260715bb946f5ae027b23489) | feat(dispatch): map enforced harvest from host completion and bead returns | [sase-1yx.6.1.9](sase-1yx.6.1.9.md) | 2026-12-16 21:37:34 EST |
| sase-bob | [`sase-bob@deb912b`](https://github.com/bobs-org/sase-bob/commit/deb912b78dfdb524eca0a3f187c27e1b53142c70) | feat(dispatch): store launch authority and report source each tick | [sase-1yx.6.1.10.1.1](sase-1yx.6.1.10.1.1.md) | 2026-12-16 22:30:45 EST |
| sase-bob | [`sase-bob@32ebd0f`](https://github.com/bobs-org/sase-bob/commit/32ebd0f3494bf4ab36b27b3d0e1c80db142380b9) | feat(dispatch): grant claimed requests and harvest launch proof | [sase-1yx.6.1.10.1.2](sase-1yx.6.1.10.1.2.md) | 2026-12-16 23:03:04 EST |
| sase | [`e515f0c`](https://github.com/sase-org/sase/commit/e515f0cfcc898efc706695fa099262d916282cdb) | fix(symvision): track Bob approved launch consumers | [sase-1yx.6.1.10.1.4](sase-1yx.6.1.10.1.4.md) | 2026-12-16 23:31:23 EST |
| sase-bob | [`sase-bob@3186296`](https://github.com/bobs-org/sase-bob/commit/3186296befca216e597a6d22d02fd6fd4f8b72b2) | feat(dispatch): add writer-locked authority handoff | [sase-1yx.6.1.10.1.3](sase-1yx.6.1.10.1.3.md) | 2026-12-16 23:53:11 EST |
| sase-bob | [`sase-bob@c6887e6`](https://github.com/bobs-org/sase-bob/commit/c6887e6d4620941004a1533b11e9f81033040d74) | fix(dispatch): recover owned grants and make handoff replayable | [sase-1yx.6.1.10.1](sase-1yx.6.1.10.1.md) | 2026-12-17 00:29:09 EST |
| sase--plans | [`sase--plans@17c6026`](https://github.com/sase-org/sase--plans/commit/17c6026a73fa377c78bc9657170a38880a6ce0b0) | docs(plans): mark bob dispatch authority plan done | [sase-1yx.6.1.10.1](sase-1yx.6.1.10.1.md) | 2026-12-17 00:30:53 EST |
| sase-bob | [`sase-bob@b77e738`](https://github.com/bobs-org/sase-bob/commit/b77e738a814e0cb41bcf201510df4d8065d2625c) | feat(dispatch): react to accept, drop and redo, mint derives-from generations | [sase-1yx.6.1.11](sase-1yx.6.1.11.md) | 2026-12-17 00:52:34 EST |
| sase-bob | [`sase-bob@a269c44`](https://github.com/bobs-org/sase-bob/commit/a269c44dbac15dee5674d83e4e3882bf9a706fdf) | test(e2e): add source SASE dispatch fixture | [sase-1yx.6.1.12.1.1](sase-1yx.6.1.12.1.1.md) | 2026-12-17 02:11:32 EST |
| sase-bob | [`sase-bob@52534e2`](https://github.com/bobs-org/sase-bob/commit/52534e26350db925027ea3c39f27690e998c1a34) | test(e2e): prove authority handoff on source SASE | [sase-1yx.6.1.12.1.3](sase-1yx.6.1.12.1.3.md) | 2026-12-17 02:46:45 EST |
| sase-bob | [`sase-bob@56e59ab`](https://github.com/bobs-org/sase-bob/commit/56e59abcb61cd8763df0ca31017ca762402d6396) | test(e2e): add enforced close and return proofs | [sase-1yx.6.1.12.1.2](sase-1yx.6.1.12.1.2.md) | 2026-12-17 03:10:38 EST |

… and 40 more commits

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1nm][1] | Read sase-1yx epic bead for context on Obsidian #agent task launching | 1 |
| read-by | [agent:1nn][2] | Read sase-1yx epic bead to understand context for epic 5 | 1 |
| read-by | [agent:1no][3] | Read sase-1yx umbrella epic status and children | 1 |
| read-by | [agent:1o0--code][4] | Check whether the recent related flake observation belongs to an active causal epic | 1 |
| read-by | [agent:research.78.cdx][5] | Examine the reference epic, what became sub-epics, and what legend should improve | 1 |
| read-by | [agent:research.78.final][6] | Inspect canonical multi-epic bead sase-1yx and its phase hierarchy | 1 |
| read-by | [agent:research.78.gem][7] | Study sase-1yx as the canonical example of an epic that should have been a legend | 1 |
| read-by | [agent:research.78.grk][8] | See why this epic is the motivating example for a legend tier above a single epic | 1 |
| read-by | [agent:research.9p.cdx][9] | Read the epic explicitly referenced in ^bob-task-bead-skill for requirements and design choices | 1 |
| read-by | [agent:research.9p.final][10] | Read Bob->SASE umbrella epic context | 1 |
| read-by | [agent:research.9p.gem][11] | Context referenced in ^bob-task-bead-skill task | 1 |
| read-by | [agent:research.9p.grk][12] | Need the epic context named by the bob-task-bead-skill task | 1 |
| read-by | [agent:sase-1yx.6.1.land][13] | Check umbrella epic notes and context for rollout manifest shape | 3 |
| read-by | [agent:sase-1yx.7][14] | Check parent epic notes for any rollout-3 updates or constraints | 2 |
| read-by | [agent:sase-1yx.8.1.land][15] | Check coexisting Bob claim and umbrella decisions for interface conflicts and outstanding proposals | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nm/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nn/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1no/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o0.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.78.cdx/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.78.final/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.78.gem/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.78.grk/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.cdx/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.final/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.gem/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.grk/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md
[14]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.7/README.md
[15]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
