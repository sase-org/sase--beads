# Bead: sase-1sq — GitHub project targets fail #gh word argument validation

[Bead Pages](../README.md) / sase-1sq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1c8--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1c8.md) · **Size:** medium
**Created:** 2026-11-13 10:57:08 EST · **Closed:** 2026-11-17 11:04:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1sr][1] | same sase-1sb.4 incomplete-audit gap: #gh word vs gate schema ^\S+ |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sr/README.md

<!-- sase:links:end -->

## Description

The refresh_docs target builder emits a GitHub workspace as gh:<owner>/<repo>, such as gh:bbugyi200/cash. The #gh xprompt declares gh_ref as a word, and macro word validation rejects the slash, so launch fails with an argument error. Fix location is left to the task owner.

---

\## Bug

- **Location:** `src/sase/axe/_config_targets.py`

Run refresh_docs for a GitHub project; its generated gh:<owner>/<repo> workspace reaches #gh as the gh_ref argument and is rejected because word arguments exclude slash.

Documentation refresh agents for remaining GitHub projects fail to launch, including SASE and configured code projects.

## Notes

[2026-11-17T16:04:50Z · 1dg] Backlog triage: fixed by sase-github 5f85ceb (2026-11-13) "fix: bind owner/repo #gh refs as line inputs" (gh_ref word -> line, plus tests/test_gh_ref_binding.py). Not yet in a sase-github release tag; it ships with the next release.

## References

- [plan:202611/exclude\_area\_repos\_from\_routines.md](https://github.com/sase-org/sase--plans/blob/main/202611/exclude_area_repos_from_routines.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1sq: GitHub project targets fail #gh word argument validation [closed]"]
```
