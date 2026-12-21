# Bead: sase-21v — Agent pages omit commits made to sidecar and linked repos (research agents show 0 commits)

[Bead Pages](../README.md) / sase-21v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pf](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pf/README.md) · **Size:** large
**Created:** 2026-12-21 07:30:32 EST

## Description

\## Feature proposal

Published agent pages (`agents/<global>/commits.json`, the README "Commits" count, and the session page's per-member Commits column) list only commits made in the project's primary repository. A commit an agent makes in a sidecar or linked repository is never recorded. The most common case is a research report committed to the `research` sidecar. `inventory_sources.run_from_artifact` reads every `commit_results.json` marker but `continue`s when `is_primary_root(root, target)` is false, and `rendering_commits` builds every commit URL from the primary remote (`commit_url_base`).

Evidence: on apollo, session `k5` (project dev) made two commits to the `dev--research` sidecar, `b50a803` (k5--plan) and `1fd9a8a` (k5--review). Both are in each run's `commit_results.json`, yet `dev--agents` publishes `{"commits":[]}` for both members and the session page shows 0 commits per member. Only 9 of 436 published dev agents show any commit, so research-only agents look like they produced nothing.

Proposal: record non-primary commits on run (and session) pages with their repository identity. This needs per-commit repo name and hosted URL in the v2 `commits.json` / `CommitRecord` schema (and its validators), so links point at the right repository. Check whether the Rust publication completion and revision-association logic need the repo dimension too: today linked-scope requests skip revision association entirely.


Found while planning the fix for broken pre-promotion `agents/<name>/README.md` footer links (plan promoted_root_agent_page_redirects). That plan only adds redirect stubs for promoted session roots. Listing non-primary commits is a separate v2 publication schema change with its own design questions (repo identity, URL building, completion semantics), so it should not be bolted onto the redirect fix.

## Lineage

```mermaid
flowchart TD
    n0["sase-21v: Agent pages omit commits made to sidecar and linked repos (research agents show 0 commits) [open]"]
```
