# Bead: sase-dh — Durable artifact persistence and canonical prompt archive in sidecar repos

[Bead Pages](../README.md) / sase-dh

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.rh](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.rh/README.md) · **Assignee:** `sase-dh.land`
**Created:** 2026-08-01 11:05:42 EDT · **Closed:** 2026-08-02 11:30:14 EDT
**Plan:** [202608/artifact\_persistence\_sidecars.md](https://github.com/sase-org/sase--plans/blob/main/202608/artifact_persistence_sidecars.md)

## Previously Closed

> ↺ Closed 2026-08-02T13:15:05Z · canceled
>
> I think this epic is done. I'll run an agent to verify.
>
> Reopened 2026-08-02T15:29:59Z by `sase bead open`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/artifact_persistence_sidecars.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/artifact_persistence_sidecars.md

<!-- sase:links:end -->

## Description

Every artifact a prompt references is captured locally at launch, content-addressed so different bytes never overwrite each other, and published beside the prompt when the agent commits. The `<project>--agents` sidecar becomes the single canonical home for prompt Markdown files, each one linking inline to its own archived artifacts and cross-linking to its plan when it has one, with `sase validate` proving the whole graph.

## Notes

[2026-08-01T20:34:04Z · toobig-1d.split_file.tests.ace.tui.visual.test_ace_png_snapshots_agents_auto_approve.0] DISCOVERED ISSUE: While splitting tests/ace/tui/visual/test_ace_png_snapshots_agents_auto_approve.py on 2026-08-01, the required just check passed formatting, Ruff, mypy, pyscripts, changelog, Symvision, and toobig, then sase validate failed plan links validate with 5,768 errors and 519 warnings. The plans-sidecar checkout still contains historical YYYYMM/prompts/*.md files and plans whose prompt targets are now absent, matching the canonical prompt-archive migration owned by this active epic; the focused nine-test PNG suite passes.

[2026-08-01T20:47:42Z · toobig-1d.split_file.tests.ace.tui.widgets.test_agent_clan_aggregation.0] DISCOVERED ISSUE: While splitting tests/ace/tui/widgets/test_agent_clan_aggregation.py on 2026-08-01, the focused 12-test suite passed and just check passed formatting, Ruff, mypy, pyscripts, changelog, Symvision, and toobig, then plan links validate failed with 5,766 errors and 519 warnings. Errors are dominated by historical YYYYMM/prompts/*.md files remaining in the plans store plus missing prompt targets, independently confirming workspace-sidecar drift from the canonical prompt archive migration owned by this epic.

[2026-08-02T10:19:20Z · sase-dn] DISCOVERED ISSUE: On 2026-08-02, after repairing 202607/uppercase_active_subtabs.md for sase-dn, filtered plan-link validation for uppercase_active_subtabs is clean, but full sase validate still fails at plan links validate with 5,764 errors and 519 warnings. Remaining errors are the broader historical prompt archive/plans-sidecar migration drift already owned by this epic and publish-migration phase sase-dh.8.3.

[2026-08-02T10:42:36Z · toobig-1e.split_file.src.sase.ace.tui.modals.help_modal.changespecs_bindings.0] DISCOVERED ISSUE: While splitting the ChangeSpecs help bindings on 2026-08-02, the required just check passed formatting, Ruff, mypy, pyscripts, changelog, Symvision, and toobig, then plan links validate failed with 5,764 errors and 519 warnings. Errors are dominated by historical prompt Markdown remaining in the plans store and missing prompt targets, independently confirming the canonical prompt-archive migration drift already owned by this epic and phase sase-dh.8.3; the focused 82-test keymap/help suite passes.

[2026-08-02T15:30:14Z · sase-e7.5] VERIFIED closeout: all original sase-dh phases are closed. sase-dh.8 and its four phases sase-dh.8.1 through sase-dh.8.4 were previously force-closed as canceled; remediation epic sase-e7 completed their missing release/integration, canonical-interface, durable-migration, documentation/asset, and evidence-closeout requirements. Gaps 1-7 are resolved in final source and remote state: prompt export --sdd is retired and cannot write plans prompts; prompt search reads the canonical agents archive with sdd as a deprecated alias; the leading-block parser fix is published as sase-core-rs v0.17.11 and accepts later Artifacts/Beads/Commits body bullets; migration selects the caller workspace and synchronously publishes both sidecars with exact recovery commands; plans contains zero historical prompt files and migration dry-run reports zero work; the plans map visibly says no prompt files and matches the published sidecar asset; prompt documentation names the agents archive. With published wheel 0.17.11, sase validate passed all five checks; plan links validated 3,409 files with 0 errors and 523 pre-existing unpaired-file warnings; the agents archive validated 2,927 prompts with 0 errors and 14 prompt-unpublished warnings from current local manifests. The final full suite passed 25,393 tests with 7 skipped and 64 warnings; one load-sensitive suite-capacity test failed on the first saturated run, passed alone, and passed in the full rerun. Follow-ups were dispositioned: uppercase link/parser, migration drift, private-import Symvision, home-memory drift, docs/map drift, and stale ACE baseline reports are resolved or no longer reproducible; source-free archive-project disambiguation and saturated suite-capacity hardening remain recorded as PROPOSED FOLLOW-UP notes on sase-e7.5. Main, sase-core, plans, and agents were clean and exactly synchronized with upstream before closure.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-dh.1](sase-dh.1.md) | Rust prompt-artifact contract and cross-repo header links | ✓ closed | medium | 2026-08-01 | 1 | 2 |
| [sase-dh.2](sase-dh.2.md) | Local .sase/artifacts staging at prompt launch | ✓ closed | medium | 2026-08-01 | 1 | 1 |
| [sase-dh.3](sase-dh.3.md) | Agents sidecar prompt and artifact archive written by sase commit | ✓ closed | medium | 2026-08-01 | 1 | 1 |
| [sase-dh.4](sase-dh.4.md) | Plan and prompt cross-repo linkage | ✓ closed | medium | 2026-08-01 | 1 | 1 |
| [sase-dh.5](sase-dh.5.md) | Validation for the canonical prompt archive | ✓ closed | medium | 2026-08-01 | 1 | 1 |
| [sase-dh.6](sase-dh.6.md) | Migrate historical prompts out of the plans sidecar | ✓ closed | medium | 2026-08-01 | 1 | 1 |
| [sase-dh.7](sase-dh.7.md) | Documentation, sidecar READMEs, and discoverability | ✓ closed | small | 2026-08-01 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-dh: Durable artifact persistence and canonical prompt archive in sidecar repos [closed]"]
    n1["sase-dh.1: Rust prompt-artifact contract and cross-repo header links [closed]"]
    n2["sase-dh.2: Local .sase/artifacts staging at prompt launch [closed]"]
    n3["sase-dh.3: Agents sidecar prompt and artifact archive written by sase commit [closed]"]
    n4["sase-dh.4: Plan and prompt cross-repo linkage [closed]"]
    n5["sase-dh.5: Validation for the canonical prompt archive [closed]"]
    n6["sase-dh.6: Migrate historical prompts out of the plans sidecar [closed]"]
    n7["sase-dh.7: Documentation, sidecar READMEs, and discoverability [closed]"]
    n8["sase-dh.8: Finish and land canonical prompt artifact persistence [closed]"]
    n9["sase-dh.8.1: Finish the Rust contract integration and publish it [closed]"]
    n10["sase-dh.8.2: Make every prompt interface use the canonical agents archive [closed]"]
    n11["sase-dh.8.3: Publish and validate the historical migration [closed]"]
    n12["sase-dh.8.4: Close sase-dh and complete post-close cleanup [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n8 --> n9
    n8 --> n10
    n8 --> n11
    n8 --> n12
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n9 -.-> n10
    n10 -.-> n11
    n11 -.-> n12
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-dh.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dh.1/README.md) | [sase-dh.1](sase-dh.1.md) | 2 |
| [bbugyi200.athena.sase-dh.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dh.2/README.md) | [sase-dh.2](sase-dh.2.md) | 1 |
| [bbugyi200.athena.sase-dh.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dh.3/README.md) | [sase-dh.3](sase-dh.3.md) | 1 |
| [bbugyi200.athena.sase-dh.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dh.4/README.md) | [sase-dh.4](sase-dh.4.md) | 1 |
| [bbugyi200.athena.sase-dh.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dh.5/README.md) | [sase-dh.5](sase-dh.5.md) | 1 |
| [bbugyi200.athena.sase-dh.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dh.6/README.md) | [sase-dh.6](sase-dh.6.md) | 1 |
| [bbugyi200.athena.sase-dh.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dh.7/README.md) | [sase-dh.7](sase-dh.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f97c7f1`](https://github.com/sase-org/sase-core/commit/f97c7f141750f0080a72653db5d5470f2fd904d6) | feat: add prompt artifact contract | [sase-dh.1](sase-dh.1.md) | 2026-08-01 11:45:40 EDT |
| sase | [`20f6735`](https://github.com/sase-org/sase/commit/20f673572dcf86d36c3ba4e460cf7e6f32137c84) | feat: support artifacts in plan headers | [sase-dh.1](sase-dh.1.md) | 2026-08-01 11:46:24 EDT |
| sase | [`24432d9`](https://github.com/sase-org/sase/commit/24432d9d50246e39109dcb0468816f98dbd7635c) | feat(artifacts): stage prompt references for durable capture | [sase-dh.2](sase-dh.2.md) | 2026-08-01 12:24:55 EDT |
| sase | [`149b57e`](https://github.com/sase-org/sase/commit/149b57e4f42fa70fa2bda7dde41a760cc3cc6c53) | feat: archive committed prompts and artifacts | [sase-dh.3](sase-dh.3.md) | 2026-08-01 13:11:23 EDT |
| sase | [`6107515`](https://github.com/sase-org/sase/commit/61075153cbf05a43c58725ffd2cae538de85f8aa) | feat(sdd): cross-link plans and archived prompts | [sase-dh.4](sase-dh.4.md) | 2026-08-01 14:10:58 EDT |
| sase | [`64c26f1`](https://github.com/sase-org/sase/commit/64c26f106fac8b03237761f420079fae71c116b3) | feat(agent): add canonical prompt archive validation | [sase-dh.5](sase-dh.5.md) | 2026-08-01 14:44:18 EDT |
| sase | [`fa7e7c8`](https://github.com/sase-org/sase/commit/fa7e7c8a7d58ca15e3a9e906ae90f7e4959972a3) | feat(agent)!: migrate prompts to the agents archive | [sase-dh.6](sase-dh.6.md) | 2026-08-01 15:23:14 EDT |
| sase | [`527e645`](https://github.com/sase-org/sase/commit/527e6458225baeb0e45feb6e63e2b24900eeb3a2) | docs: document agents-sidecar prompt archives | [sase-dh.7](sase-dh.7.md) | 2026-08-01 15:56:27 EDT |
