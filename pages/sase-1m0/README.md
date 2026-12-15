# Bead: sase-1m0 — rust\_core\_backend\_boundary.md still points at the moved docs/rust\_backend.md stub

[Bead Pages](../README.md) / sase-1m0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1le.20.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1le.20.1.land.md) · **Size:** xsmall
**Created:** 2026-10-16 21:39:37 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1m2][1] | Splitting contribute/rust-backend.md must keep the docs/rust_backend.md stub and the core-note pointer resolving |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1m2/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-1le.20.1.12 (contribute-move, epic sase-1le.20.1) in its
note #1, and required by that epic's plan, which forbids the epic from editing this
core note.

The core memory note `rust_core_backend_boundary.md` still tells agents to see
`docs/rust_backend.md`. Epic sase-1le.20.1 moved that page to
`docs/contribute/rust-backend.md` and left a generated anchor stub at the old path
(`docs/_meta/moves.yml`, `kind: stub`), so the pointer still resolves, but only
through a "This page has moved" stub. Every rendered agent instruction file (AGENTS.md,
CLAUDE.md, GEMINI.md, QWEN.md, OPENCODE.md line 107) inherits the stale path.

---

\## Memory update

- **Path:** `rust_core_backend_boundary.md`

In `rust_core_backend_boundary.md`, replace the pointer `docs/rust_backend.md` with
`docs/contribute/rust-backend.md` (the page's current home), then run
`sase memory init` so the rendered instruction files pick it up. Core memory: closing
needs explicit user permission.

## Lineage

```mermaid
flowchart TD
    n0["sase-1m0: rust_core_backend_boundary.md still points at the moved docs/rust_backend.md stub [ready]"]
```
