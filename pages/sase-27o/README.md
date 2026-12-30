# Bead: sase-27o — release\_cut --commit accepts a repair that is not on master, so a release could ship code master never gets

[Bead Pages](../README.md) / sase-27o

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.kellys\_mbp.sase-27n](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.kellys_mbp.sase-27n.md) · **Size:** small
**Created:** 2026-12-29 13:05:36 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-274][1] | The next frozen release is the first to go through release_cut; land this check before it |
| related | [bead:sase-275][2] | Same tool and test files; the two small fixes could collide |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-274/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-275/README.md

<!-- sase:links:end -->

## Description

Root cause: `build_candidate` (tools/_release_cut_facts.py) compares the candidate with master in one direction only. `left_out` lists commits that are on master but not in the candidate. Nothing lists commits that are in the candidate but not on master.

- `--pick <sha>` is safe: it refuses with "is not on master; land the repair there first".
- `--commit <sha>` is not: `plan`, `freeze` and `tag` accept a candidate that holds a repair committed only on the release branch, with no problem and no warning. `copy-back` then copies just the six version files, so the repair would ship to PyPI and be missing from master and from every later release.

It has not happened: both repairs in v0.20.0 are also on master, with the same patch.

Suggested fix, in `build_candidate`:

1. List `repo.missing_commits(master, sha)`. That is `git cherry`, which compares patches, so a cherry-picked repair does not count.
2. For each commit left, compare its files with `VERSION_FILES`. A release PR commit touches only those.
3. If it touches anything else, add a problem that names the commit and the files and says to land it on master first.

A read-only trial of this rule on 095228b070 passed v0.20.0 (60789c40e2 and 11db3e2829, version files only) and the open release PR head, and refused a made-up branch-only fix.

Done when tests in tests/test_release_cut.py cover a branch-only repair passed with --commit (refused), a repair that is on master (accepted) and a plain release PR head (accepted), and the runbook docs/contribute/release-train.md lists the new refusal.

---

\## Bug

- **Location:** `tools/_release_cut_facts.py:build_candidate`

On master at 095228b070, take the release PR head, add a commit on top that changes one file under src/sase/ and is on no other branch, then call `build_candidate(repo, services, <that sha>)`, which is what `tools/release_cut plan --commit <sha>` does. The returned `problems` and `warnings` do not mention the extra commit. Passing the same commit through `--pick` is refused.


A fix made only on a release branch would be published, then silently missing from master and the next release. The runbook's frozen-commit promise depends on this never happening.

## +1 Evidence

> **+1** by `sase-27n--cdx` · 2026-12-29 13:14:59 EST
> **Observed since:** 2026-12-29 13:13:03 EST
>
> Read-only build_candidate replay at 095228b070, with the external core check stubbed. Kept draft 6605c67c5f fixed and simulated origin/master one commit earlier at 3c5182b094. git cherry then shows 095228b070 (18 src files) only on the candidate side. Both the default PR head and explicit --commit report just the existing uv.lock version mismatch, exactly as in the control with real master. Simulating the lock version sync in memory leaves problems, warnings and left_out empty in both paths. Supplying 095228b070 via --pick correctly refuses it. This is a simulated divergence only. The real master contains 095228b070.

## Lineage

```mermaid
flowchart TD
    n0["sase-27o: release_cut --commit accepts a repair that is not on master, so a release could ship code master never gets [ready]"]
```

## Runs

- [sase-27v](../sase-27v/README.md) ● running
- [sase-27p](../sase-27p/README.md) ✗ canceled · 2026-12-29

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27n--cdx][1] | Check the existing release_cut gap before reproducing it with read-only inputs | 1 |
| read-by | [agent:sase-27n--gem][1] | Verify existing follow-up bead scope so final report describes it accurately | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27n.md

<!-- sase:referenced-by:end -->
