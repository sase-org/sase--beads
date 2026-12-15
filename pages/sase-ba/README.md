# Bead: sase-ba — Give the artifact store a lifecycle - report, dry-run pruning, and opt-in retention

[Bead Pages](../README.md) / sase-ba

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-ba.land`
**Created:** 2026-07-30 10:39:40 EDT · **Closed:** 2026-07-30 16:40:07 EDT
**Plan:** [202607/artifact\_store\_lifecycle.md](https://github.com/sase-org/sase--plans/blob/main/202607/artifact_store_lifecycle.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/artifact_store_lifecycle.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/artifact_store_lifecycle.md

<!-- sase:links:end -->

## Description

The artifact-file store can be measured, drained, and bounded: `sase artifact stats` reports its economics, `sase artifact prune` and `sase artifact reclaim` are dry-run by default and route every removal through a restorable trash, an opt-in `artifacts.retention` policy keeps the store bounded going forward, and nothing an agent declared or a bead, plan, or ChangeSpec references is ever removed.

## Notes

[2026-07-30T20:40:07Z · sase-ba.land] Verified all six phases against source, not just reports. sase-ba.1: economics.rs/retention.rs/trash.rs exist in sase-core beside vcs.rs, ARTIFACT_FILE_LIFECYCLE_WIRE_SCHEMA_VERSION = 1, all six PyO3 bindings plus the schema accessor registered and importable, 'sase core health' passes. sase-ba.2-.4: exercised read-only against the real store - stats reports 4076 automatic candidates / 226 explicit + 4 referenced protected / 0 unavailable sources; 'prune -g 3' and 'reclaim -l 200' are dry-run and correctly bucket explicit (226) and referenced (1) as untouched; trash empty; doctor healthy. sase-ba.5: artifacts.retention block, schema entries, four accessors and the fail-safe finalization pass are present with the planned test cases plus a consumed-row case; the plan's temporary DEFAULT_* constants were correctly dropped for the accessors. sase-ba.6: docs land in cli.md, configuration.md and a new agent_images.md Store Lifecycle section.

Integration (step 2) found and fixed two real gaps from work that landed alongside the epic: (1) sase-bb added durable artifact references to beads after this epic's protection scan was written; bead refs live in the sidecar's issues.jsonl and events/streams/*.jsonl, and .jsonl was not a scanned suffix, so a 'sase bead ref add' reference was unprotected until the next page publication - added .jsonl to the scan (+0.26s on a 5.4s real scan) with a regression test and a docs precision fix. (2) 'sase artifact create -b/--bead' shipped in 87ece3ee3 but its documentation only reached the deployed chezmoi skill copies and existed in no sase commit, so regenerating from this epic's skill source would have silently deleted it; restored it to the source ('sase skill init --diff' artifact-file diff went from +29 -14 to +29 -1). just check is green through every fmt and lint stage including symvision and toobig; committed-plan validation passes and the artifact/skill/docs test suites pass.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ba.1](sase-ba.1.md) | Rust core: store economics, retention planner, and trash primitives | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-ba.2](sase-ba.2.md) | Store economics report and the protected-reference scan | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-ba.3](sase-ba.3.md) | Dry-run-first pruning and the trash lifecycle | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-ba.4](sase-ba.4.md) | Retroactive version-control reclaim of the pooled bytes | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-ba.5](sase-ba.5.md) | Opt-in retention configuration and enforcement | ✓ closed | small | 2026-07-30 | 1 | 2 |
| [sase-ba.6](sase-ba.6.md) | Documentation, skill, and configuration reference | ✓ closed | small | 2026-07-30 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ba: Give the artifact store a lifecycle - report, dry-run pruning, and opt-in retention [closed]"]
    n1["sase-ba.1: Rust core: store economics, retention planner, and trash primitives [closed]"]
    n2["sase-ba.2: Store economics report and the protected-reference scan [closed]"]
    n3["sase-ba.3: Dry-run-first pruning and the trash lifecycle [closed]"]
    n4["sase-ba.4: Retroactive version-control reclaim of the pooled bytes [closed]"]
    n5["sase-ba.5: Opt-in retention configuration and enforcement [closed]"]
    n6["sase-ba.6: Documentation, skill, and configuration reference [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ba.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ba.1/README.md) | [sase-ba.1](sase-ba.1.md) | 1 |
| [bbugyi200.athena.sase-ba.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ba.2/README.md) | [sase-ba.2](sase-ba.2.md) | 1 |
| [bbugyi200.athena.sase-ba.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ba.3/README.md) | [sase-ba.3](sase-ba.3.md) | 1 |
| [bbugyi200.athena.sase-ba.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ba.4/README.md) | [sase-ba.4](sase-ba.4.md) | 1 |
| [bbugyi200.athena.sase-ba.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ba.5/README.md) | [sase-ba.5](sase-ba.5.md) | 2 |
| [bbugyi200.athena.sase-ba.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ba.6/README.md) | [sase-ba.6](sase-ba.6.md) | 1 |
| [bbugyi200.athena.sase-ba.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ba.land/README.md) | [sase-ba](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@95f8440`](https://github.com/sase-org/sase-core/commit/95f8440f4212c272be32a967c98b34784d05e56b) | feat: add artifact store lifecycle primitives | [sase-ba.1](sase-ba.1.md) | 2026-07-30 11:09:03 EDT |
| sase | [`18c01a1`](https://github.com/sase-org/sase/commit/18c01a15257c3cb5b3d8540b65a91eab69e5e065) | feat(artifact): add store lifecycle statistics | [sase-ba.2](sase-ba.2.md) | 2026-07-30 12:10:04 EDT |
| sase | [`be4c199`](https://github.com/sase-org/sase/commit/be4c19969fc6ce227ee4e474d9952722ea172b02) | feat(artifact): add pruning and trash lifecycle | [sase-ba.3](sase-ba.3.md) | 2026-07-30 12:43:50 EDT |
| sase | [`6999e31`](https://github.com/sase-org/sase/commit/6999e31a3dd9b90e117ae36efe30a4a113fccdb9) | feat(artifacts): add opt-in retention policy | [sase-ba.5](sase-ba.5.md) | 2026-07-30 13:12:09 EDT |
| sase | [`1a4e838`](https://github.com/sase-org/sase/commit/1a4e838df607139e5402596398ea666b77280389) | test(artifacts): align retention fixtures with protection ids | [sase-ba.5](sase-ba.5.md) | 2026-07-30 13:30:16 EDT |
| sase | [`ac2d5b2`](https://github.com/sase-org/sase/commit/ac2d5b22cf2d4cc0c0c25f5accb039d9118cee79) | feat(artifact): reclaim stored bytes from durable VCS | [sase-ba.4](sase-ba.4.md) | 2026-07-30 13:46:01 EDT |
| sase | [`38e3b72`](https://github.com/sase-org/sase/commit/38e3b725a75b9bc16d888cfeedc0b96c6fd21b59) | docs(artifact): document the artifact store lifecycle | [sase-ba.6](sase-ba.6.md) | 2026-07-30 16:10:11 EDT |
