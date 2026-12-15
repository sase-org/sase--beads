# Bead: sase-gu — Split repos.sidecar into builtin and custom buckets

[Bead Pages](../README.md) / sase-gu

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.um](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.um/README.md) · **Assignee:** `sase-gu.land`
**Created:** 2026-08-07 09:33:57 EDT · **Closed:** 2026-08-07 11:42:37 EDT
**Plan:** [202608/split\_sidecar\_config.md](https://github.com/sase-org/sase--plans/blob/main/202608/split_sidecar_config.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/split_sidecar_config.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/split_sidecar_config.md

<!-- sase:links:end -->

## Description

repos.sidecar is a two-bucket mapping (builtin for the reserved plans/beads/agents roles, custom for document sidecars such as research), keyed by role name, mirroring llm_provider.model_aliases; every enabled SASE project's config uses the new shape and the legacy list form is gone.

## Notes

[2026-08-07T15:47:47Z · sase-gu.land] LAND VERIFICATION (sase-gu.land).

Verified. Read all three phase beads and every note. Phase commits: 50bed7f99 (dual_read), f77bc9891 (migrate_configs), a56da1e6c (drop_legacy) — sase-gu.3's note said 'Not committed — left for the epic land agent', but the phase agent did in fact land it as feat(repos)! with the BREAKING CHANGE footer, so nothing was outstanding. Confirmed against source, not just reports: sase.schema.json's repos.sidecar is a closed object with builtin (propertyNames enum plans/beads/agents) and custom (propertyNames not-enum), sidecarRepoEntry is folded back into sidecarRepo and gone; _linked_repo_config._sidecar_config_entries reads only the mapping and emits builtin in canonical plans/beads/agents order then custom in configured order with custom winning a duplicate role; _merged_sidecar_entries_cached reduces to normalization with the {role,slug} token merge deleted; init_memory._sidecar_repos_raw yields (label, role, entry) triples and hard-errors on a list; tools/ci_bootstrap_sidecars._sidecar_entries raises BootstrapError on a list; doctor check config.repos exists and is registered in checks_config.py; default_config.yml ships sidecar: {builtin: {}, custom: {}}; docs/configuration.md and docs/init.md describe both buckets with the per-bucket field table and no compatibility-window wording. Re-grepped src/ and tools/ for repos.sidecar raw readers — none remain outside the parser, init_memory, ci_bootstrap_sidecars, the doctor check, and _repo_init_config's writer.

Migration confirmed at the source, not from phase reports: sase/sase.yml here plus actstat origin/master (f63e496) and bob-cli origin/master (8bbef6e) all carry the builtin/custom mapping with descriptions preserved. Only their ephemeral numbered workspaces are still behind, and those are refreshed at launch.

Integrated. Reviewed all 22 non-epic commits between 50bed7f99 and HEAD. Three touched sase.schema.json/default_config.yml (72148dcab notification tab icons, 317b83e72 statistics apostrophe selection, 0bea6801e markdown.print_width) but in unrelated sections; nothing else read or wrote repos.sidecar, and no landed change duplicates or conflicts with the bucket split. One integration gap found and fixed in commit 12c3e0a: _repo_init_config.explicit_sidecar_config_update still called the list form 'deprecated' in its operator-facing migration error — wording added during the compatibility window that drop_legacy did not update, now 'removed' to match the doctor check and the docs, with its test updated.

Verified at HEAD: just install, then just check — every lint gate green (fmt py/md, keep-sorted, ruff, mypy, pyscripts, changelog, symvision, toobig) — and just test-scoped 26993 passed / 7 skipped. sase doctor -C config.repos reports OK. The one red gate is SASE validation / init skills --check reporting 5 stale sase_gate provider SKILL.md files under chezmoi; reproduced on a clean tree and unrelated to this epic (see follow-ups).

Follow-ups. Three PROPOSED FOLLOW-UP entries were collected across sase-gu.1 and sase-gu.3, and none became a new task.
1. sase validate / just check-full red from init skills --check chezmoi drift (sase-gu.1, sase-gu.3): duplicate of in-progress task sase-gw, which scopes exactly this check surface. Corroborated with a +1 carrying independent reproduction at a56da1e6c (same 5 sase_gate files, +12/-2, no local skill-source edits); sase-gw now has 2 independent reports. No new task.
2. The init memory --check half of the same proposals (sase-gu.1 saw chezmoi home/sase/memory/README.md; today it surfaced as project-local sase/memory/sase_beads.md +2 -3 and sase/memory/README.md +4 -4): declined as a task. A plain sase init memory cleared it with zero tracked-file changes in this repo or the chezmoi source, and init memory --check has been clean since, so there is no reproducible defect to file. Recorded on sase-gw's +1 so the distinction between the two check surfaces is not lost.
3. Flaky tests/test_install_coverage_contexts_tool.py::test_installing_prunes_the_cache_to_the_keep_limit (sase-gu.1): already fixed. Task sase-gl diagnosed it as cached_baselines sorting on a float st_mtime with no tie-break and closed at 14:33Z with commit aec67f31c, ~40 minutes after sase-gu.1 filed the proposal. Declined rather than +1'd because sase-gl is closed-done and a +1 would have reopened a resolved task as ready.

[2026-08-07T15:49:36Z · sase-gu.land] Correction to the land verification note above: the integration commit is 0f64fbe1b (fix(repos): call the list form of repos.sidecar removed, not deprecated), not 12c3e0a. Pushed to origin/master.

Also updated after that note was written: sase validate is now fully green, including init skills --check — the 5 stale sase_gate provider SKILL.md copies were redeployed to chezmoi out of band while this land ran, so the one red gate reported above no longer reproduces here. That does not retire sase-gw, whose scope is the check surface failing whenever deployed copies go stale rather than this particular instance, and the +1 evidence recorded there stands as an observed reproduction at a56da1e6c.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-gu.1](sase-gu.1.md) | Accept both shapes in the schema, parser, and doctor | ✓ closed | medium | 2026-08-07 | 1 | 1 |
| [sase-gu.2](sase-gu.2.md) | Write and migrate every enabled project to the new shape | ✓ closed | medium | 2026-08-07 | 1 | 1 |
| [sase-gu.3](sase-gu.3.md) | Remove the legacy list form | ✓ closed | medium | 2026-08-07 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-gu: Split repos.sidecar into builtin and custom buckets [closed]"]
    n1["sase-gu.1: Accept both shapes in the schema, parser, and doctor [closed]"]
    n2["sase-gu.2: Write and migrate every enabled project to the new shape [closed]"]
    n3["sase-gu.3: Remove the legacy list form [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-gu.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gu.1/README.md) | [sase-gu.1](sase-gu.1.md) | 1 |
| [bbugyi200.athena.sase-gu.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gu.2/README.md) | [sase-gu.2](sase-gu.2.md) | 1 |
| [bbugyi200.athena.sase-gu.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gu.3/README.md) | [sase-gu.3](sase-gu.3.md) | 1 |
| [bbugyi200.athena.sase-gu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gu.land/README.md) | [sase-gu](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`50bed7f`](https://github.com/sase-org/sase/commit/50bed7f99c48d78515bbc48f74c83924380982f5) | feat(config): accept role-keyed sidecar repo config alongside the legacy list | [sase-gu.1](sase-gu.1.md) | 2026-08-07 09:56:38 EDT |
| sase | [`f77bc98`](https://github.com/sase-org/sase/commit/f77bc9891e801c5003896aff76bbe471668f4c67) | feat(repos): write and document repos.sidecar as the builtin/custom mapping | [sase-gu.2](sase-gu.2.md) | 2026-08-07 10:33:42 EDT |
| sase | [`a56da1e`](https://github.com/sase-org/sase/commit/a56da1e6c340d283ae33ce6aea20639daefd8ca9) | feat(repos)!: remove the legacy list form of repos.sidecar | [sase-gu.3](sase-gu.3.md) | 2026-08-07 11:26:06 EDT |
| sase | [`0f64fbe`](https://github.com/sase-org/sase/commit/0f64fbe1b19ecc47a3cb9f97654993ed1ee0ced7) | fix(repos): call the list form of repos.sidecar removed, not deprecated | [sase-gu](README.md) | 2026-08-07 11:43:17 EDT |
