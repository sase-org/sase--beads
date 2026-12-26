# Bead: sase-258 — sase stats project lists about 20 false Issues for bare attachments stores, under raw project keys

[Bead Pages](../README.md) / sase-258

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-255.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.sase-255.final/README.md) · **Size:** small
**Created:** 2026-12-26 17:23:45 EST

## Description

`sase stats project` prints a wall of about 20 `Issues:` messages on every run, which buries real problems.

Two causes: (1) `attachments` and `attachments-private` sidecars are bare clones, and core `resolve_repo` calls `git rev-parse --show-toplevel`, which always fails in a bare repo. Skip these stores or resolve bare repos properly. (2) `render/legend.py::render_coverage_footer` prints `issue.project`, the raw directory key, instead of the project label, against decisions:project-labels-never-keys.

---

\## Bug

- **Location:** `sase-core project_stats/git.rs (resolve_repo) and sase src/sase/stats/render/legend.py (render_coverage_footer)`

Run `sase stats project` on athena and read the `Issues:` paragraph: most messages are `gh_<owner>__<repo>.attachments[-private]: git rev-parse --show-toplevel did not succeed`. `git -C ~/.sase/projects/<key>/repos/attachments rev-parse --is-bare-repository` prints true.


Real issues are buried on every run

## Lineage

```mermaid
flowchart TD
    n0["sase-258: sase stats project lists about 20 false Issues for bare attachments stores, under raw project keys [open]"]
```
