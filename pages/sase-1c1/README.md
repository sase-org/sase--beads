# Bead: sase-1c1 — Green sase master CI and ship sase 0.18.0 to PyPI

[Bead Pages](../README.md) / sase-1c1

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ti](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ti.md) · **Assignee:** `sase-1c1.land`
**Created:** 2026-09-28 07:09:22 EDT · **Closed:** 2026-10-19 08:52:17 EDT
**Plan:** [202609/master\_ci\_green\_and\_0\_18\_release.md](https://github.com/sase-org/sase--plans/blob/main/202609/master_ci_green_and_0_18_release.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/master_ci_green_and_0_18_release.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1gd][2] | Green-master-CI epic; this deterministic parser help test failure is in the CI suite |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/master_ci_green_and_0_18_release.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gd/README.md

<!-- sase:links:end -->

## Description

sase-core-rs 0.36.0 and sase 0.18.0 are live on PyPI and install cleanly from a fresh venv. They get there through the normal release path: Master Gate green on master HEAD, a green Full CI no older than 6 hours, the core-floor smoke on PR #299, and ci_watch merging #299. Full CI is restructured so that measurement and soak lanes can no longer block a release.

## Notes

[2026-10-01T17:28:43Z · 0uw] green_master_ci_repair: stop-the-line repair commit implementing plan 202610/green_master_ci_repair.md (items 1-18, four PNG goldens refreshed); watch Master Gate on landed SHA then trigger Full CI to confirm green.

[2026-10-04T11:26:24Z · sase-1fv.2--1] DISCOVERED ISSUE: just check lint (symvision) reports NEW unused-public reset_oom_baseline in src/sase/axe/runner_kill_provenance.py on clean master 9fe4405683 (tests-only); same file has KNOWN unused KillProvenance/classify_runner_kill/format_kill_classification/oom_kill_evidence. Observed in sase-1fv.2 tool run 0ccd39e44d3b0ec9a2ef99ec7b0ea9b5. Related sase-1ay.

[2026-10-04T13:33:39Z · sase-1fu.land] DISCOVERED ISSUE: sase-1fu.3 note #1 independently reported the same five pre-existing Symvision unused-public symbols in src/sase/axe/runner_kill_provenance.py (KillProvenance, classify_runner_kill, format_kill_classification, oom_kill_evidence, reset_oom_baseline). sase-1fu did not change that file. ToolRun 36fe89baea7b23b1af881edd8a1f96af classified all five KNOWN under witness a0f7a0a8506dc6222c50650d47dd4f95. This corroborates note #2. No separate task.

[2026-10-04T15:35:52Z · sase-1fv.5--1] DISCOVERED ISSUE: sase-1fv.5 independently reproduced the same five unused-public Symvision symbols in src/sase/axe/runner_kill_provenance.py after a private-import mask was lifted. Task bead sase-1g0 now tracks the file-level failure. This phase does not touch that file.

[2026-10-06T12:34:14Z · sase-1eq.12.land] DISCOVERED ISSUE / RELEASE INTEGRATION: sase-1eq.12.2 PROPOSED FOLLOW-UP note #3, independently checked by sase-1eq.12.land at sase 312f17dc3f/core b19690e3. The published-floor probe remains blocked_unpublished (0.35.0 missing 95 capabilities; load_macro_input_type_registry from af5df61 is unreleased). Existing duplicate task sase-10d corroborated. Phase sase-1c1.14 currently describes ratcheting #299 only to >=0.36.0,<0.37.0, which cannot satisfy the current registry binding and post-flip schema 7. Its release-floor smoke/clean-venv acceptance must use a published core containing the current required cohort, including the macro flip. This is advisory for local/dev gates, so do not make rename closeout depend on release, push, or its own final commit.

[2026-10-19T12:52:17Z · sase-1mk.9.7.land] SUPERSEDED AFTER RELEASE PROOF: The old release chain is complete by replacement: Full CI 39229885153, Master Gate 39237716543, compatible core v0.42.1, sase v0.18.0 publication, and fresh PyPI install all verified. Previously discovered unrelated tasks remain tracked separately. Evidence: file:explicit:9081ec33b5a3236258f4df39.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1c1.1](sase-1c1.1.md) | Fix macOS path canonicalization in sase-core | ✓ closed | small | 2026-09-28 | 1 | 1 |
| [sase-1c1.10](sase-1c1.10.md) | Move measurement lanes out of the release-gating Full CI | ✓ closed | medium | 2026-09-28 | 1 | 1 |
| [sase-1c1.11](sase-1c1.11.md) | Fix the real perf-floors regressions | ✓ closed | medium | 2026-09-28 | 1 | 1 |
| [sase-1c1.12](sase-1c1.12.md) | Make the visual-test lane green without bulk acceptance | ✓ closed | medium | 2026-09-28 | 0 | 0 |
| [sase-1c1.13](sase-1c1.13.md) | Integrate and observe green Master Gate and Full CI | ✓ closed | medium | 2026-09-28 | 0 | 0 |
| [sase-1c1.14](sase-1c1.14.md) | Release sase 0.18.0 to PyPI through ci\_watch | ✓ closed | small | 2026-09-28 | 0 | 0 |
| [sase-1c1.2](sase-1c1.2.md) | Cut and verify sase-core-rs 0.36.0 on PyPI | ✓ closed | small | 2026-09-28 | 1 | 1 |
| [sase-1c1.3](sase-1c1.3.md) | Move the sase core source pin and stop ratchet PR pileup | ✓ closed | small | 2026-09-28 | 1 | 1 |
| [sase-1c1.4](sase-1c1.4.md) | Repair whole-repo contract and guard drift | ✓ closed | medium | 2026-09-28 | 1 | 1 |
| [sase-1c1.5](sase-1c1.5.md) | Settle %tab completion fallout | ✓ closed | medium | 2026-09-28 | 1 | 1 |
| [sase-1c1.6](sase-1c1.6.md) | Repair Admin Center tab-model fallout from the Tools pane | ✓ closed | medium | 2026-09-28 | 1 | 1 |
| [sase-1c1.7](sase-1c1.7.md) | Fix header half-page scroll and files Ctrl-J settle races | ✓ closed | medium | 2026-09-28 | 1 | 1 |
| [sase-1c1.8](sase-1c1.8.md) | Fix chrome layout resize failures | ✓ closed | medium | 2026-09-28 | 1 | 1 |
| [sase-1c1.9](sase-1c1.9.md) | Split the two oversized modules and clear the masked lint tail | ✓ closed | medium | 2026-09-28 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1c1: Green sase master CI and ship sase 0.18.0 to PyPI [closed]"]
    n1["sase-1c1.1: Fix macOS path canonicalization in sase-core [closed]"]
    n2["sase-1c1.10: Move measurement lanes out of the release-gating Full CI [closed]"]
    n3["sase-1c1.11: Fix the real perf-floors regressions [closed]"]
    n4["sase-1c1.12: Make the visual-test lane green without bulk acceptance [closed]"]
    n5["sase-1c1.13: Integrate and observe green Master Gate and Full CI [closed]"]
    n6["sase-1c1.14: Release sase 0.18.0 to PyPI through ci_watch [closed]"]
    n7["sase-1c1.2: Cut and verify sase-core-rs 0.36.0 on PyPI [closed]"]
    n8["sase-1c1.3: Move the sase core source pin and stop ratchet PR pileup [closed]"]
    n9["sase-1c1.4: Repair whole-repo contract and guard drift [closed]"]
    n10["sase-1c1.5: Settle %tab completion fallout [closed]"]
    n11["sase-1c1.6: Repair Admin Center tab-model fallout from the Tools pane [closed]"]
    n12["sase-1c1.7: Fix header half-page scroll and files Ctrl-J settle races [closed]"]
    n13["sase-1c1.8: Fix chrome layout resize failures [closed]"]
    n14["sase-1c1.9: Split the two oversized modules and clear the masked lint tail [closed]"]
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
    n0 --> n13
    n0 --> n14
    n1 -.-> n7
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
    n5 -.-> n6
    n7 -.-> n6
    n8 -.-> n5
    n9 -.-> n5
    n10 -.-> n4
    n10 -.-> n5
    n11 -.-> n4
    n11 -.-> n5
    n12 -.-> n4
    n12 -.-> n5
    n13 -.-> n4
    n13 -.-> n5
    n14 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1c1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.1.md) | [sase-1c1.1](sase-1c1.1.md) | 1 |
| [bbugyi200.athena.sase-1c1.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.10.md) | [sase-1c1.10](sase-1c1.10.md) | 1 |
| [bbugyi200.athena.sase-1c1.11](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.11.md) | [sase-1c1.11](sase-1c1.11.md) | 1 |
| [bbugyi200.athena.sase-1c1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1c1.2/README.md) | [sase-1c1.2](sase-1c1.2.md) | 1 |
| [bbugyi200.athena.sase-1c1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.3.md) | [sase-1c1.3](sase-1c1.3.md) | 1 |
| [bbugyi200.athena.sase-1c1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.4.md) | [sase-1c1.4](sase-1c1.4.md) | 1 |
| [bbugyi200.athena.sase-1c1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1c1.5/README.md) | [sase-1c1.5](sase-1c1.5.md) | 1 |
| [bbugyi200.athena.sase-1c1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1c1.6/README.md) | [sase-1c1.6](sase-1c1.6.md) | 1 |
| [bbugyi200.athena.sase-1c1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.7.md) | [sase-1c1.7](sase-1c1.7.md) | 1 |
| [bbugyi200.athena.sase-1c1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.8.md) | [sase-1c1.8](sase-1c1.8.md) | 1 |
| [bbugyi200.athena.sase-1c1.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.9.md) | [sase-1c1.9](sase-1c1.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a0fd993`](https://github.com/sase-org/sase/commit/a0fd993c6e7057a55363809e9b08d3946420444a) | fix(ace-tui): gate tab completion behind agent\_tabs flag (sase-1c1.5) | [sase-1c1.5](sase-1c1.5.md) | 2026-09-28 07:23:39 EDT |
| sase | [`ead97d5`](https://github.com/sase-org/sase/commit/ead97d5cc48af2c083075e2f12b79c0c5d6f9ed2) | fix(ace): reconcile Admin Center tab tests with the Tools tab (sase-1c1.6) | [sase-1c1.6](sase-1c1.6.md) | 2026-09-28 08:21:52 EDT |
| sase-core | [`sase-core@1fee641`](https://github.com/sase-org/sase-core/commit/1fee6419181b69826724652d65d79258c66b8982) | fix(sase-core): canonicalize deepest existing ancestor in launch\_scratch\_liveness normalize\_path | [sase-1c1.1](sase-1c1.1.md) | 2026-09-28 08:58:31 EDT |
| sase | [`b536e0c`](https://github.com/sase-org/sase/commit/b536e0c26771143023a9f784bba8e5cc78ae0790) | fix(ace): settle header and files deck scrolling | [sase-1c1.7](sase-1c1.7.md) | 2026-09-28 09:49:03 EDT |
| sase | [`ef77145`](https://github.com/sase-org/sase/commit/ef7714508aed1642dba65fb84c3ba37d6456068f) | fix(ci): repair whole-repo contract and guard drift (sase-1c1.4) | [sase-1c1.4](sase-1c1.4.md) | 2026-09-28 09:51:18 EDT |
| sase | [`e9eb8c6`](https://github.com/sase-org/sase/commit/e9eb8c6d4b7c1e981d1336042ce2429233c166bc) | refactor(tool): split oversized executor and tool\_run modules, fix triage patch targets | [sase-1c1.9](sase-1c1.9.md) | 2026-09-28 09:57:08 EDT |
| sase | [`05c0e58`](https://github.com/sase-org/sase/commit/05c0e5886ea839c1f5905aa1fd77103e7a1388d2) | feat(ci): split telemetry lanes into a scheduled workflow (sase-1c1.10) | [sase-1c1.10](sase-1c1.10.md) | 2026-09-28 10:01:45 EDT |
| sase | [`d56e5df`](https://github.com/sase-org/sase/commit/d56e5dfa5fc39f358f9c2ab66f29753d66499448) | chore(core-pin): bump sase-core pin to d2d9ec7 and keep at most one ratchet PR open | [sase-1c1.3](sase-1c1.3.md) | 2026-09-28 10:03:01 EDT |
| sase-core | [`sase-core@d437782`](https://github.com/sase-org/sase-core/commit/d43778255b9dca28b4cdb1de38d413bda5e6cbe2) | test(launch-scratch-liveness): compare canonical paths in symlink regression | [sase-1c1.2](sase-1c1.2.md) | 2026-09-28 10:04:23 EDT |
| sase | [`f760d30`](https://github.com/sase-org/sase/commit/f760d30a9115a0c5d1c7fd0b341a6142888f58bc) | fix(ace-tui): wait for chrome layout resize settle (sase-1c1.8) | [sase-1c1.8](sase-1c1.8.md) | 2026-09-28 11:54:36 EDT |
| sase | [`5b68fd9`](https://github.com/sase-org/sase/commit/5b68fd9729fb751f379d8209bff70d72dbc5e109) | fix(perf): clear prompt hint regression and perf floors | [sase-1c1.11](sase-1c1.11.md) | 2026-09-28 12:36:10 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0zw--code][1] | Check whether this active epic causally owns the two reported CI flakes | 1 |
| read-by | [agent:research.34.final][2] | Confirm status of master CI repair beads for consolidated research report | 1 |
| read-by | [agent:research.34.grk][3] | Need Master Gate failure beads and green-CI epic context to diagnose why master is red | 1 |
| read-by | [agent:research.3z.final][4] | Verify bead title/status before citing it in consolidated reading-list report | 1 |
| read-by | [agent:sase-1eq.5.1.5--2][5] | Need whether this tracks clean-tree just-check leftovers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0zw.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3z.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.5.1.5.md

<!-- sase:referenced-by:end -->
