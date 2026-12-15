# Bead: sase-1km — Linked-clone eviction rescue bundles pushed annotated tags, firing a false 'Rescued leftover state from linked-sase-core' notification every launch

[Bead Pages](../README.md) / sase-1km

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.107](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.107/README.md) · **Size:** small
**Created:** 2026-10-13 17:33:07 EDT · **Closed:** 2026-10-17 15:38:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1kh.1][1] | Phase that added rescue_repo_clones_before_eviction, which surfaced this false positive |
| related | [bead:sase-1md][2] | Same rescue.py module; the off-branch-tag rescue fix planned under sase-1km touches the same file |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kh/sase-1kh.1.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1md/README.md

<!-- sase:links:end -->

## Description

Launch-time eviction rescue (`rescue_repo_clones_before_eviction`, added in 1a638eac95 / sase-1kh.1) creates a rescue entry and sends a `workspace-rescue` notification ("Rescued leftover state from linked-sase-core before workspace healing: local commits (local-commits.bundle).") on every numbered-workspace launch, even though the sase-core linked clone is clean and in sync with origin.

Root cause: `_bundle_refs()` in `src/sase/workspace_provider/rescue.py` collects all `refs/tags/*`. `_write_bundle()` relies on `git bundle create <refs> --not --remotes` to drop remote-reachable history. But `--not --remotes` excludes only commits: annotated tag objects are not reachable from any `refs/remotes/*` ref, so git bundles all 313 sase-core release tags (release-plz annotated tags). The bundle is non-empty, so a rescue entry is written and the user is notified.

Evidence (2026-10-13): 11 notifications from 15:39 to 17:29 EDT, one per launch (ws11-ws20). Every manifest under `~/.sase/rescue/202610/*-linked-sase-core-*` shows branch master, head == upstream, empty status_porcelain, 0 stashes. Each bundle is ~68 KB and lists 313 refs, all `refs/tags/*`, with no branches. The clone holds 313 annotated tags, and `git ls-remote --tags origin` lists 313.

Suggested fix: skip bundling when `git rev-list <refs> --not --remotes` is empty, or drop tags whose objects are already on the remote. Add a regression test showing that a clone whose only extra refs are pushed annotated tags gives `rescue_git_repo(...) is None`. Existing tag-only rescue entries can be deleted; the reaper also removes them after 30 days.

---

\## Bug

- **Location:** `src/sase/workspace_provider/rescue.py:_bundle_refs/_write_bundle (called from src/sase/axe/runner_workspace_protection.py:rescue_repo_clones_before_eviction)`

In a temp dir: create a bare origin, clone it, make one commit, then add an annotated tag (`git tag -a v1 -m v1`) and a lightweight tag (`git tag light`). Push the branch and tags, then `git fetch`.
- `git bundle create b1 refs/heads/master refs/tags/light --not --remotes` gives `fatal: Refusing to create empty bundle.` (correct)
- `git bundle create b2 refs/heads/master refs/tags/v1 --not --remotes` creates a bundle containing `refs/tags/v1` (false positive)
In practice: launch any agent in a numbered sase workspace that has the sase-core linked clone. A new `workspace-rescue` notification appears, with a tag-only `local-commits.bundle`.


One spurious unread workspace-rescue notification plus ~68 KB tag-only rescue entry per numbered-workspace agent launch; real rescues get buried in noise. No data loss.

## Notes

[2026-10-17T19:21:09Z · 115] RESIDUAL (2026-10-17): 8581d2313f fixed pushed tags whose commit is on a remote branch, but false rescues continue for external clones. Upstream tags whose commit is on no remote-tracking branch (for example release tags on deleted branches) still pass _published_tags and get bundled. Evidence: all 8 external-gh-* rescue bundles on athena and all 25 recent ones on apollo (mostly gastownhall/gascity and gastown, several per day) list only refs/tags/* with no branches. Every manifest shows head == upstream, a clean worktree, and 0 stashes. A plan to make tags never trigger a rescue on their own is being drafted.

[2026-10-17T19:38:10Z · 115] Tags no longer trigger a rescue on their own. rescue.py now splits work anchors (refs/heads, refs/sase/recovery, unpublished detached HEAD, stashes) from tags; a local-commits.bundle is written only when git rev-list -1 <anchors> --not --remotes is non-empty. Tags ride along only when they label that rescued work. A detached checkout of an upstream tag is ignored; a new commit on top of it is still rescued. New tests: test_rescue_ignores_upstream_tags_off_every_remote_branch, test_rescue_bundle_omits_upstream_off_branch_tags_when_rescuing_branch_work, test_worktree_only_rescue_writes_no_tag_bundle, test_rescue_ignores_detached_checkout_of_upstream_tag, test_rescue_bundles_new_commit_on_detached_upstream_tag, test_external_clone_with_only_upstream_off_branch_tag_needs_no_rescue. sase-1md is unchanged.

## References

- file:explicit:044454ac4d69e8782a4183f3

## Lineage

```mermaid
flowchart TD
    n0["sase-1km: Linked-clone eviction rescue bundles pushed annotated tags, firing a false 'Rescued leftover state from linked-sase-core' notification every launch [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:115--2][1] | Need current status before closing after rescue-tag landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.115.md

<!-- sase:referenced-by:end -->
