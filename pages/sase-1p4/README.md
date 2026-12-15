# Bead: sase-1p4 — sase repo log truncates external repository refs in summaries

[Bead Pages](../README.md) / sase-1p4

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-8q.entry.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8q.entry.0/README.md) · **Size:** small
**Created:** 2026-10-28 09:31:12 EDT · **Closed:** 2026-10-29 01:35:31 EDT

## Description

Bug: src/sase/repo_open_cli_log.py::_repos_panel truncates external repository identifiers in the summary table. Reproduce with .venv/bin/pytest -q tests/main/test_repo_log.py::test_repo_log_summary_renders_external_kind; gh:acme/widget renders as gh:acme… and the assertion fails. Users cannot distinguish external repositories when the summary omits part of their identity.

---

\## Bug

- **Location:** `src/sase/repo_open_cli_log.py::_repos_panel`

Run .venv/bin/pytest -q tests/main/test_repo_log.py::test_repo_log_summary_renders_external_kind; summary renders gh:acme… instead of gh:acme/widget.

Users cannot distinguish external repositories when the summary truncates their full refs.

## Lineage

```mermaid
flowchart TD
    n0["sase-1p4: sase repo log truncates external repository refs in summaries [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-8q.entry.0][1] | Review the newly recorded repo-log rendering follow-up before marking it ready | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8q.entry.0/README.md

<!-- sase:referenced-by:end -->
