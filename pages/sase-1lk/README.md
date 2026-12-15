# Bead: sase-1lk — Resolving another project's linked repos from inside a project checkout merges the cwd project's repos.linked entries

[Bead Pages](../README.md) / sase-1lk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.1q.cld` · **Size:** small
**Created:** 2026-10-16 16:21:14 EDT · **Closed:** 2026-10-16 23:02:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1l2][1] | Same missing piece: merged config loses which layer (home, cwd project, target project) contributed each repos.linked entry |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l2/README.md

<!-- sase:links:end -->

## Description

Found while researching the `sase project stats` design (research swarm `research.1q`, cld report
`research:202610/sase_project_stats_command__cld.md`). Reproduced at sase master 881f444778.

Root cause: `_resolution_config_cached()` in `src/sase/_linked_repo_config_state.py:39-48` starts from
`load_merged_config()`, whose last layer is the **cwd** project's local `sase/sase.yml`
(`get_local_config_path()`; the config cache token is keyed on `Path.cwd()`). It then merges the
**target** project's local config on top with `_merge_resolution_config`, and `repos.linked` lists
concatenate. So when any command resolves another project's linked repos while cwd is inside a
project checkout, the cwd project's `repos.linked` entries are resolved relative to the *target*
project's primary directory and appear in its inventory.

Today the leaked entries are mostly skipped or shown as missing only because those paths happen not to
exist (`~/projects/github/bobs-org/sase-core` etc.). If a same-named sibling existed under the target's
parent directory, it would silently be treated as the target project's linked repo.

Suggested fix: resolve a non-cwd project's config from layers that exclude the cwd project-local layer
(defaults + plugins + user + overlays + *target* local), or track per-entry layer provenance so the
merge can drop cwd-local entries when cwd's project != target. Add a regression test that resolves
project B's linked repos with cwd inside project A's checkout, where A declares `../x` and a sibling
`x` exists next to B.

---

\## Bug

- **Location:** `src/sase/_linked_repo_config_state.py:39-48 (_resolution_config_cached: load_merged_config() + _merge_resolution_config list concatenation)`

From inside the sase checkout (any numbered sase workspace):

    sase repo list -p gh_bobs-org__bob-cli -j | jq -r '.repos[] | select(.kind=="linked") | .name + " " + .path'

lists bob-mac-capture, bob-plugins, chezmoi **plus** sase-core, sase-github, sase-listen, sase-nvim,
sase-research-artifacts and sase-telegram, resolved under `/home/bryan/projects/github/bobs-org/` (all
`exists: false`). Run the same command from `/tmp` and only bob-mac-capture, bob-plugins and chezmoi
appear. The same leak happens via `sase.vcs_log.resolve.resolve_log_repos(cwd=<sase checkout>,
project_scope="bob-cli", include_sidecars=True)`, which emits "Skipping linked repo 'sase-core':
primary path does not exist: .../bobs-org/sase-core" warnings for bob-cli.


Any cross-project repo resolution run from inside a project checkout is contaminated: `sase repo list
-p <other>`, `sase repo list -a`, `sase stitch list -a`/explicit-scope resolution, and any future
all-projects feature such as `sase project stats` (which would attribute another project's repos and
commits to the wrong project or double count them). Today it mostly produces spurious missing rows
and warnings; it becomes silently wrong data as soon as a sibling path exists.

## Notes

[2026-10-17T03:02:22Z · sase-1m3.2] Fixed cross-project repo resolution and added the cwd-project regression test; linked entry origin now reaches RepoRecord.declared_by. The 22 focused resolver, inventory, repo-list, and config-cache tests passed.

## References

- file:explicit:715d9b97debfce4231146aad

## Lineage

```mermaid
flowchart TD
    n0["sase-1lk: Resolving another project's linked repos from inside a project checkout merges the cwd project's repos.linked entries [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.1q.cld][1] | Verify link was recorded after timeout | 2 |
| read-by | [agent:research.1q.final][2] | Verify cld-reported cross-project linked-repo resolution bug for stats consolidation | 1 |
| read-by | [agent:research.1s.cld][3] | Check whether repo-inventory prerequisite sase-1lk is still open for project stats design | 2 |
| read-by | [agent:sase-1m3.2][4] | Verify the prerequisite bug closed after regression verification | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1q.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1q.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1s.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1m3.2/README.md

<!-- sase:referenced-by:end -->
