# Bead: sase-2b7.1.1 — The repo\_type, parent and summary settings

[Bead Pages](../README.md) / [sase-2b7.1](sase-2b7.1.md) / sase-2b7.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2b7.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2b7.plan.md) · **Assignee:** `sase-2b7.1.1` · **Size:** medium
**Created:** 2027-01-01 17:17:20 EST · **Closed:** 2027-01-01 21:05:41 EST
**Plan:** [202701/area\_project\_tree.md](https://github.com/sase-org/sase--plans/blob/main/202701/area_project_tree.md)

## Description

fields: add the project-only settings that describe a repo, and let `repo_type` mark a repo as managed everywhere `is_sase_managed` does today.

## Notes

[2027-01-02T02:05:27Z · sase-2b7.1.1] PROPOSED FOLLOW-UP: +1 evidence for existing flake sase-27z — test_batch_notifies_at_reserve_once_per_provider_and_reset failed once in the final scoped check (1 failed, 76410 passed) with the same provider-usage store lock timeout (waited_ms=250). It then passed 3 of 3 times here and once on a clean base worktree.

[2027-01-02T02:05:34Z · sase-2b7.1.1] PROPOSED FOLLOW-UP: just check fails at symvision when sase-bob is not open in the workspace — the recipe passes --external-repo-path sase/repos/linked/sase-bob, and 9 pragmas then report missing references. Opening it with sase repo open sase-bob fixes it.

[2027-01-02T02:05:41Z · sase-2b7.1.1] Added repo_type, parent, summary, list_publicly and linked-repo relation, repo, list_publicly: schema, project-only filtering with a warning, and docs. One helper in project_management.py (mapping, raw-text and file forms) now answers whether a repo is managed at every reader. An invalid repo_type is an error and never managed. New setups write both keys. sase-github uses the helper, with a regex fallback for an older SASE; the sase-core step text is updated. Verified: sase-core and sase-github checks pass. The sase check passed every lint gate and 76410 tests, with 1 failure, the known flake sase-27z (same lock timeout in the log; passes on rerun and on the clean base). Config Center and New Project screenshots match, 143 unchanged.

## Dependencies

- **Blocks:** [sase-2b7.1.2](sase-2b7.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [sase-2b7.1.6](sase-2b7.1.6.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2b7.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2b7.1.1/README.md) | [sase-2b7.1.1](sase-2b7.1.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1a6921f`](https://github.com/sase-org/sase-core/commit/1a6921ff4d03cd4775354ec93690614a296587d9) | feat(onboarding): name repo\_type in the management step | [sase-2b7.1.1](sase-2b7.1.1.md) | 2027-01-01 21:06:53 EST |
| sase | [`16af29d`](https://github.com/sase-org/sase/commit/16af29d65cc235f94d5d49ad4cb4c41f6c9f01aa) | feat(config): let repo\_type mark and describe a managed repo | [sase-2b7.1.1](sase-2b7.1.1.md) | 2027-01-01 21:08:55 EST |
| sase-github | [`sase-github@d7a248b`](https://github.com/sase-org/sase-github/commit/d7a248bc48ab35cc94c838886ff2c848d7b458f6) | feat(onboarding): treat repo\_type as a managed marker | [sase-2b7.1.1](sase-2b7.1.1.md) | 2027-01-01 21:09:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2b7.1.1][1] | Check for changes before closing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2b7.1.1/README.md

<!-- sase:referenced-by:end -->
