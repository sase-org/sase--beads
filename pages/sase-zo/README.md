# Bead: sase-zo — sase repo open rejects configured sidecars when inventory uses the project display name

[Bead Pages](../README.md) / sase-zo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +10
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.1u.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1u.final/README.md) · **Size:** small
**Created:** 2026-09-11 12:52:46 EDT · **Closed:** 2026-11-12 19:15:43 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [plan:202609/fix_macos_sase_core_build.md][1] | Known repo-open display-name resolution bug that forces the gh:sase-org/sase-core fallback this plan prescribes. |

_Plus 11 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/fix_macos_sase_core_build.md

<!-- sase:links:end -->

## Description

Independently reproduced during research synthesis at primary commit 875447e2142f71dc04daeb49eab72c655c343be7. Root cause: match_repo_record filters RepoRecord.project against ProjectContext.project_name, but inventory records carry project=sase and project_key=gh_sase-org__sase while host context uses the canonical key. All configured candidates are removed before repository resolution. The unknown-repo diagnostic repeats the same comparison. A process-local normalization of record.project to record.project_key allowed the unchanged audited repo-open handler to resolve the correct existing research checkout. No tracked source or global config was changed. Fix identity comparisons and add regression coverage using distinct display names and canonical keys. Size small because the exact mismatched fields and reproducer are established. Checked all-status task searches, the past-week task sweep, and active epics; canonical-wire epic sase-x7.5.1.4 concerns Patch/catalog contracts rather than this inventory identity mismatch.

---

\## Bug

- **Location:** `src/sase/main/repo_handler_common.py:match_repo_record; src/sase/main/repo_open_external.py:_unknown_repo_error`

From an existing numbered sase workspace, run sase repo list --json and observe research with project=sase and project_key=gh_sase-org__sase. Run sase repo open research -r "Read research reports": exits 2 with Unknown repo and only gh_sase-org__sase listed as valid. The configured slug sase--research fails identically.

Agents cannot use the mandated audited repo-open path for configured sidecars and linked repos when project display names differ from canonical keys.

## Notes

[2026-11-13T00:15:43Z · sase-1sd.land] Fixed by epic sase-1sd phase .1, commit e072729599 (salvaged sase_21 diff): -p canonicalizes through the project registry (key, display name, or alias, case-insensitive), registered projects win over stray dirs, and an ambiguous token lists candidates and exits 2. The sase-1sd lander re-verified on master 03b3a01dc9: sase repo list -p sase / -p SASE / -p gh_sase-org__sase all exit 0, and sase repo path sase -p sase exits 0. tests/main/test_project_ref_canonicalization.py plus the workspace_handler suites pass 28/28.

## +1 Evidence

> **+1** by `sase-zl.land` · 2026-09-11 23:38:04 EDT
> **Observed since:** 2026-09-11 23:26:09 EDT
>
> Independently reproduced during sase-zl landing at primary 9202146ca: sase repo list advertises linked sase-core, but sase repo open sase-core reports Unknown repo for project gh_sase-org__sase and only the canonical project key as valid. Explicit -p sase also fails with no WORKSPACE_DIR. Sanctioned gh:sase-org/sase-core open works. Same configured display-name/canonical-key resolution root; blocked required landing source inspection until external fallback. Audit file:explicit:b356c51cb45677f60961e909.

> **+1** by `sase-zn.land` · 2026-09-12 17:20:50 EDT
> **Observed since:** 2026-09-12 17:06:13 EDT
>
> Corroboration of sase-zn.2 note 1 by sase-zn.land at primary e498ce822 on 2026-09-12: configured open of both sase-core and plans exits 2 (Unknown repo for gh_sase-org__sase; only canonical key valid), while repo list advertises the display-name inventory. Explicit gh:sase-org/sase-core succeeds. Same identity mismatch, no new task.
>
> **References:** file:explicit:02de8d015400f55bd6267c43

> **+1** by `sase-zl.13.land` · 2026-09-13 05:53:11 EDT
> **Observed since:** 2026-09-13 05:43:40 EDT
>
> Independent landing reproduction for sase-zl.13 at 817c5c5679: sase repo open plans rejected Unknown repo for gh_sase-org__sase while sase repo list advertised plans and project=sase. gh:sase-org/sase--plans and gh:sase-org/sase-core audited external opens succeeded. Same canonical-key/display-name mismatch; no new task.

> **+1** by `claude-code-interactive` · 2026-09-13 06:57:09 EDT
> **Observed since:** 2026-09-13 06:57:09 EDT
>
> Independently reproduced from an interactive session in the primary checkout (workspace 0) at 9429544b5, which already contains 73e337ff2 (stop stray sase project from shadowing bead resolution), so that commit did not fix repo open. sase repo list shows linked sase-core under project sase, but sase repo open sase-core -r <reason> exits with Unknown repo sase-core for project gh_sase-org__sase (valid repos: gh_sase-org__sase); adding -w 0 fails identically. The external gh:sase-org/sase-core open works. This blocked the audited linked-core open while diagnosing the all-agents-QUEUED capacity regression fixed in f3a39fa83.

> **+1** by `sase-zt.land` · 2026-09-13 07:05:57 EDT
> **Observed since:** 2026-09-13 06:51:48 EDT
>
> Independent sase-zt land audit at f3a39fa835: sase repo open sase-core rejected Unknown repo for canonical project gh_sase-org__sase and listed only that key, while sanctioned gh:sase-org/sase-core open succeeded. Same display-name/project-key bug already documented here; no new task or configuration mutation. Audit file:explicit:49e1cedbfb0962c856bb2e22.

> **+1** by `s` · 2026-09-13 15:37:22 EDT
> **Observed since:** 2026-09-13 15:28:47 EDT
>
> Independent reproduction 2026-09-13 while diagnosing the macOS sase update failure, primary commit ecfde919c5: 'sase repo list' shows linked sase-core cloned in this workspace, but 'sase repo open sase-core' exits 2 with Unknown repo for project gh_sase-org__sase (only the canonical key listed as valid); '-p sase' fails with no WORKSPACE_DIR and '-p gh_sase-org__sase' fails identically. The sanctioned 'sase repo open gh:sase-org/sase-core' external fallback succeeded and was required to reach sase-core for a build-failure diagnosis.

> **+1** by `7f` · 2026-09-13 17:07:10 EDT
> **Observed since:** 2026-09-13 17:00:39 EDT
>
> Independently reproduced 2026-09-13 from sase workspace 20 while investigating the artifact_run_prune axe failure: sase repo list shows linked sase-core (cloned), but 'sase repo open sase-core' exits 2 with Unknown repo for project 'gh_sase-org__sase' listing only the canonical key as valid; '-p sase' fails with 'no WORKSPACE_DIR in /home/bryan/.sase/projects/sase/sase.sase' and '-p gh_sase-org__sase' repeats the unknown-repo error. The gh:sase-org/sase-core external open succeeded as a workaround. Same display-name vs canonical-key inventory mismatch.

> **+1** by `sase-zw.land` · 2026-09-13 18:31:03 EDT
> **Observed since:** 2026-09-13 18:20:06 EDT
>
> sase-zw landing independently reproduced configured repo open failure at 8f7dad695b: sase repo open sase-github rejected Unknown repo for gh_sase-org__sase, while the sanctioned gh:sase-org/sase-github open succeeded. Same display-name/canonical-key inventory mismatch. This is distinct from phase sase-zw.6 monitor-project proposal, whose regression is now fixed by 638647694b and passes.

> **+1** by `fa` · 2026-09-13 19:08:26 EDT
> **Observed since:** 2026-09-13 18:52:07 EDT
>
> Independent repro 2026-09-13 from sase workspace 16 (master 961a8cea20) with a linked repo, not just sidecars: 'sase repo open sase-core -r ...' (also with -p sase / -p gh_sase-org__sase / -w 16) exits with "Unknown repo 'sase-core' for project 'gh_sase-org__sase'. Valid repos: gh_sase-org__sase" while 'sase repo list' shows sase-core as a cloned linked repo. Impact: blocked the mandated audited repo-open path while diagnosing the gate-approval capacity hang; had to fall back to the checkout path printed by 'sase repo list'.

> **+1** by `research.1q.cld` · 2026-10-16 16:23:59 EDT
> **Observed since:** 2026-10-16 15:52:46 EDT
>
> Independent repro 2026-10-16 at sase master 881f444778 from workspace 12 while researching sase project stats: 'sase repo open sase-core' now SUCCEEDS (the match_repo_record half looks fixed), but 'sase repo list -p sase' still exits with "Project 'sase' has no WORKSPACE_DIR in /home/bryan/.sase/projects/sase/sase.sase". Remaining root: repo list/log/open/path resolve -p through main/workspace_handler_context.py:47 resolve_project_context -> workflows/utils.py:11 get_project_file_path (directory key only), while sase project show (project_aliases.resolve_project_alias_ref) and sase artifact stats -p (project_display_names snapshot project_key_for_ref) accept key, display name, or alias. A stale ~/.sase/projects/sase/ directory makes the display name resolve to the wrong ProjectSpec instead of failing cleanly.

## References

- file:explicit:f69d3b047388334438d31350
- file:explicit:02de8d015400f55bd6267c43

## Lineage

```mermaid
flowchart TD
    n0["sase-zo: sase repo open rejects configured sidecars when inventory uses the project display name [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.1q.cld][1] | Check remaining +1 evidence for -p display-name resolver coverage | 3 |
| read-by | [agent:research.1s.cld][2] | Check whether repo-inventory prerequisites from prior project-stats research are still open | 1 |
| read-by | [agent:research.30.grk][3] | Need leftover high-priority seeds named by epic 5 and the unapproved epic 6 draft | 1 |
| read-by | [agent:research.3a.cld][4] | Final validation of a top-10 ranked task bead before writing the research report | 1 |
| read-by | [agent:research.3a.gem][5] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.grk][6] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |
| read-by | [agent:research.3n.cld][7] | Existing tracking bead referenced by sase-1rs.1 note about auto-injected agents sidecar declarations | 1 |
| read-by | [agent:research.4a.cld][8] | Check whether the fixed source task links to its fixing epic phase sase-1ra.1 | 1 |
| read-by | [agent:research.4a.final][9] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:sase-1qt.land--4][10] | Refresh epic 6 ranking against current open tasks | 1 |
| read-by | [agent:sase-1sd.land][11] | Need task bead status for epic landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1q.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1s.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3n.cld/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
