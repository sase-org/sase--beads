# Bead: sase-1m2 — Split the three Contribute pages over the 8,000-word warning cap

[Bead Pages](../README.md) / sase-1m2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1le.20.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1le.20.1.land.md) · **Size:** medium
**Created:** 2026-10-16 21:39:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1m0][1] | Splitting contribute/rust-backend.md must keep the docs/rust_backend.md stub and the core-note pointer resolving |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1m0/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-1le.20.1.21 (finish, epic sase-1le.20.1) in note #3.

`tools/check_docs` (via `just docs-lint`) warns that three contributor pages exceed the
8,000-word Contribute cap: `docs/contribute/development.md` (12,350 words),
`docs/contribute/rust-backend.md` (11,268), and `docs/contribute/perf-runbook.md`
(10,950). The warning text says "This page may not grow. Split it". Split each page into
goal-sized contribute pages under the cap. Use `tools/docs_split` with a committed
mapping under `docs/_meta/splits/` so old anchors keep resolving. Keep
`docs/rust_backend.md`'s stub working (the core memory note
`rust_core_backend_boundary.md` cites it), and update the `tui_perf.md` memory pointers
to `docs/contribute/perf-runbook.md` if the runbook's sections move.

---

\## Feature proposal

Proposed by phase bead sase-1le.20.1.21 (finish, epic sase-1le.20.1) in note #3.

`tools/check_docs` (via `just docs-lint`) warns that three contributor pages exceed the
8,000-word Contribute cap: `docs/contribute/development.md` (12,350 words),
`docs/contribute/rust-backend.md` (11,268), and `docs/contribute/perf-runbook.md`
(10,950). The warning text says "This page may not grow. Split it". Split each page into
goal-sized contribute pages under the cap. Use `tools/docs_split` with a committed
mapping under `docs/_meta/splits/` so old anchors keep resolving. Keep
`docs/rust_backend.md`'s stub working (the core memory note
`rust_core_backend_boundary.md` cites it), and update the `tui_perf.md` memory pointers
to `docs/contribute/perf-runbook.md` if the runbook's sections move.


Epic sase-1le.20.1's plan moved these pages whole on purpose ("Contribute budgets are
warning-only, so the pages move whole"); splitting them is new editorial work outside
that move-only scope.

## Lineage

```mermaid
flowchart TD
    n0["sase-1m2: Split the three Contribute pages over the 8,000-word warning cap [ready]"]
```
