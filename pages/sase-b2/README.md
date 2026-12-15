# Bead: sase-b2 — Add \`@bead:\` and \`@agent:\` artifact reference kinds

[Bead Pages](../README.md) / sase-b2

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-b2.land`
**Created:** 2026-07-29 21:33:06 EDT · **Closed:** 2026-07-30 00:04:39 EDT
**Plan:** [202607/bead\_and\_agent\_artifact\_refs.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_and_agent_artifact_refs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/bead_and_agent_artifact_refs.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/bead_and_agent_artifact_refs.md

<!-- sase:links:end -->

## Description

`@bead:sase-9z` and `@agent:9w` are first-class artifact references everywhere the existing four builtin kinds already work — prompt expansion, `sase artifact show/path/open`, the ACE `@` menu and prompt highlighting, the LSP, and ACE copy mode — resolving through generated bead and agent pages with loud, actionable diagnostics when a page has not been published yet.

## Notes

[2026-07-30T04:04:39Z · sase-b2.land] Fixed workspace-derived artifact-reference project resolution by preferring the project name, matching GitHub provider slugs across multi-project contexts, and logging best-effort inventory/entity lookup failures. Verified focused regression tests, live bead and agent page resolution, populated entity/repository context, and a green just check.

[2026-07-30T04:11:19Z · sase-b2.land] Finalizer reconfirmed live bead and agent artifact resolution; just check and standalone Symvision passed

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-b2.1](sase-b2.1.md) | Bead and agent reference grammar in sase-core | ✓ closed | small | 2026-07-29 | 1 | 1 |
| [sase-b2.2](sase-b2.2.md) | Local resolution and reverse canonicalization | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-b2.3](sase-b2.3.md) | Editor surfaces for the new kinds | ✓ closed | small | 2026-07-29 | 1 | 1 |
| [sase-b2.4](sase-b2.4.md) | Python models and resolution context | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-b2.5](sase-b2.5.md) | Prompt expansion and \`sase artifact\` support | ✓ closed | small | 2026-07-29 | 1 | 1 |
| [sase-b2.6](sase-b2.6.md) | ACE \`@\` menu payload rows for beads and agents | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-b2.7](sase-b2.7.md) | ACE copy mode yields bead and agent references | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-b2.8](sase-b2.8.md) | Documentation sweep | ✓ closed | small | 2026-07-29 | 1 | 1 |
| [sase-b2.9](sase-b2.9.md) | Raise the published \`sase-core-rs\` floor | ✓ closed | small | 2026-07-29 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-b2: Add `@bead:` and `@agent:` artifact reference kinds [closed]"]
    n1["sase-b2.1: Bead and agent reference grammar in sase-core [closed]"]
    n2["sase-b2.2: Local resolution and reverse canonicalization [closed]"]
    n3["sase-b2.3: Editor surfaces for the new kinds [closed]"]
    n4["sase-b2.4: Python models and resolution context [closed]"]
    n5["sase-b2.5: Prompt expansion and `sase artifact` support [closed]"]
    n6["sase-b2.6: ACE `@` menu payload rows for beads and agents [closed]"]
    n7["sase-b2.7: ACE copy mode yields bead and agent references [closed]"]
    n8["sase-b2.8: Documentation sweep [closed]"]
    n9["sase-b2.9: Raise the published `sase-core-rs` floor [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n8
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n8
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-b2.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.1/README.md) | [sase-b2.1](sase-b2.1.md) | 1 |
| [bbugyi200.athena.sase-b2.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.2/README.md) | [sase-b2.2](sase-b2.2.md) | 1 |
| [bbugyi200.athena.sase-b2.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.3/README.md) | [sase-b2.3](sase-b2.3.md) | 1 |
| [bbugyi200.athena.sase-b2.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.4/README.md) | [sase-b2.4](sase-b2.4.md) | 1 |
| [bbugyi200.athena.sase-b2.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.5/README.md) | [sase-b2.5](sase-b2.5.md) | 1 |
| [bbugyi200.athena.sase-b2.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.6/README.md) | [sase-b2.6](sase-b2.6.md) | 1 |
| [bbugyi200.athena.sase-b2.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.7/README.md) | [sase-b2.7](sase-b2.7.md) | 1 |
| [bbugyi200.athena.sase-b2.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.8/README.md) | [sase-b2.8](sase-b2.8.md) | 1 |
| [bbugyi200.athena.sase-b2.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b2.9/README.md) | [sase-b2.9](sase-b2.9.md) | 1 |
| [bbugyi200.athena.sase-b2.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-b2.land.md) | [sase-b2](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@c1ae5f5`](https://github.com/sase-org/sase-core/commit/c1ae5f55f85b93658588eb90a700d5fa5c5054cb) | feat(artifact-ref): add bead and agent reference grammar | [sase-b2.1](sase-b2.1.md) | 2026-07-29 21:48:13 EDT |
| sase-core | [`sase-core@858d24c`](https://github.com/sase-org/sase-core/commit/858d24c8dddec225961734cfbd74bd37da2a976d) | feat(artifact-ref): resolve bead and agent page references | [sase-b2.2](sase-b2.2.md) | 2026-07-29 22:04:04 EDT |
| sase-core | [`sase-core@aaa4e05`](https://github.com/sase-org/sase-core/commit/aaa4e0506fb4d1e5f84a8f71c715c3bb48b668d9) | feat(artifact-ref): complete bead and agent page references | [sase-b2.3](sase-b2.3.md) | 2026-07-29 22:12:58 EDT |
| sase | [`85b5b64`](https://github.com/sase-org/sase/commit/85b5b642167aa400538f77121546a705f93fbe9f) | feat(artifact-refs): add bead and agent resolution context | [sase-b2.4](sase-b2.4.md) | 2026-07-29 22:23:26 EDT |
| sase | [`278e169`](https://github.com/sase-org/sase/commit/278e16952b95de02025a6f21f438db530362bc7d) | feat: support entity artifact references in prompt paths | [sase-b2.5](sase-b2.5.md) | 2026-07-29 22:38:21 EDT |
| sase | [`3173dae`](https://github.com/sase-org/sase/commit/3173dae12003cace00cb98563e8c134398bd87fc) | feat(ace): add bead and agent completion catalogs | [sase-b2.6](sase-b2.6.md) | 2026-07-29 22:41:25 EDT |
| sase | [`751f469`](https://github.com/sase-org/sase/commit/751f4695712a5cc7d6e68d6c30b930157e6cda84) | feat(ace): copy bead and agent references | [sase-b2.7](sase-b2.7.md) | 2026-07-29 23:02:05 EDT |
| sase | [`34b2f7f`](https://github.com/sase-org/sase/commit/34b2f7f2fdb1038d2c0ff3b82300a9b199b34732) | docs: document bead and agent artifact refs | [sase-b2.8](sase-b2.8.md) | 2026-07-29 23:31:40 EDT |
| sase | [`40f61ab`](https://github.com/sase-org/sase/commit/40f61abb525eec988a3959c1449543502b7a0112) | build(deps): raise the sase-core-rs floor to 0.12.17 | [sase-b2.9](sase-b2.9.md) | 2026-07-29 23:42:42 EDT |
| sase | [`a78894e`](https://github.com/sase-org/sase/commit/a78894e7c409ce576b873af1526570b71d367cce) | fix: resolve artifact entities for workspace projects | [sase-b2](README.md) | 2026-07-30 00:12:07 EDT |
| sase--plans | [`sase--plans@89a96ab`](https://github.com/sase-org/sase--plans/commit/89a96ab7fa7298cca69dc69a62259461019c27be) | docs: mark bead and agent artifact plan done | [sase-b2](README.md) | 2026-07-30 00:13:10 EDT |
