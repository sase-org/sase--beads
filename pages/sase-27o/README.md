# Bead: sase-27o — release\_cut --commit accepts a repair that is not on master, so a release could ship code master never gets

[Bead Pages](../README.md) / sase-27o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.kellys\_mbp.sase-27n](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.kellys_mbp.sase-27n/README.md) · **Size:** small
**Created:** 2026-12-29 13:05:36 EST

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

## Lineage

```mermaid
flowchart TD
    n0["sase-27o: release_cut --commit accepts a repair that is not on master, so a release could ship code master never gets [open]"]
```
