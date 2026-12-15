# Bead: sase-jn — Repo stats and incoming-commit counts still include merge commits, disagreeing with the default merge-hidden commit log

[Bead Pages](../README.md) / sase-jn

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xr](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.xr/README.md) · **Size:** medium
**Created:** 2026-08-11 06:21:58 EDT · **Closed:** 2026-08-12 08:03:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-i8.10.4][1] | closed phase whose land triage first proposed both surfaces; its notes on closed epic sase-i8 hold the original wording. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-i8/sase-i8.10.4.md

<!-- sase:links:end -->

## Description

Epic sase-i8 made merge commits first-class in the VCS commit log -- hidden by default, revealable with MergeVisibility -- but two commit-counting surfaces were never threaded through that policy, so they now disagree with the default timeline once a repo's history stops being squash-only. Verified on master today: (1) src/sase/vcs_provider/plugins/_git_query_ops.py vcs_repo_stats runs 'git rev-list --count HEAD' (line 307) and 'git shortlog -sne HEAD' (line 313) with no --no-merges and no MergeVisibility parameter, even though the same file already has _merge_visibility_args and threads merges through the ahead/behind and log paths; (2) src/sase/updates/incoming_commits.py _fetch_git_incoming_commits counts a revision range with plain 'git rev-list --count' (line 268) and lists it with plain 'git log', exposing no MergeVisibility choice. On this repo the gap is 101 merge commits out of 12100, so repo stats and incoming-update totals overcount by ~1% and contributor attribution includes merge authors. Both were routed onto epic sase-i8 as DISCOVERED ISSUE notes by sase-i8.10.land instead of standalone tasks; that epic was closed 2026-08-11, so they are filed here together because they share one remediation. SCOPE: give both surfaces a MergeVisibility parameter defaulting to the same hide policy as the commit log, with tests against real merge history.

## Notes

[2026-08-11T10:23:17Z · xr] RELATED: sase-i8.10.4 — closed phase whose land triage first proposed both surfaces; its notes on closed epic sase-i8 hold the original wording.

[2026-08-12T12:03:01Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): verified at HEAD 62951abcb. Surface (1) is gone -- commit 3306e093c deleted vcs_repo_stats and the repo-summary stack, and no 'shortlog' or 'rev-list --count HEAD' call remains in src/. Surface (2) is still live: src/sase/updates/incoming_commits.py:268 counts the revision range with a plain 'git rev-list --count' and no MergeVisibility parameter. That leaves a ~1% overcount on incoming-update totals with no reported user impact, so the bead as filed is stale and the remainder is not worth a triage slot. Refile with a +1 if an incoming-commit count is ever visibly wrong.

[2026-08-25T21:59:12Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-i8.10.4

## Lineage

```mermaid
flowchart TD
    n0["sase-jn: Repo stats and incoming-commit counts still include merge commits, disagreeing with the default merge-hidden commit log [closed]"]
```
