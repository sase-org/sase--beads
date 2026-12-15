# Bead: sase-15w — rust\_core\_backend\_boundary points agents at a nonexistent ../sase-core and omits the linked-repo workflow

[Bead Pages](../README.md) / sase-15w

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.24.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.24.final/README.md) · **Size:** small
**Created:** 2026-09-21 19:36:57 EDT · **Closed:** 2026-09-22 12:29:27 EDT

## Description

Core memory rust_core_backend_boundary gives a sibling-path location for sase-core that does not exist from a sase workspace, and never mentions sase repo open, sase-core's AGENTS.md, or the core pin.

---

\## Memory update

- **Path:** `rust_core_backend_boundary.md`

`rust_core_backend_boundary` (core memory, inlined into every sase agent's instructions) tells agents shared backend logic lives in "the sibling Rust core repo at `../sase-core/crates/sase_core`" and to "update the Rust wire/API, bindings, and tests in `../sase-core`". From a `sase_<N>` workspace no `../sase-core` exists; the only supported path is `sase repo open sase-core` (which yields `sase/repos/linked/sase-core`). sase-14s.1/.2 phase agents first looked for `crates/...` in the wrong place.

Proposed change (keep it short — this is core memory):
- Replace the `../sase-core` paths with "open it with `sase repo open sase-core` and use the printed path".
- Add one line of cross-repo procedure: sase-core's own `AGENTS.md` is not auto-loaded from a sase workspace, so read `<printed path>/AGENTS.md` before editing sase-core; a binding added in sase-core that sase calls requires ratcheting `sase-core-revision.txt` (see `docs/rust_backend.md`, which no memory currently points to).

Related (not the same file): the accepted decision record `decisions:rust-core-required` still quotes the `sase-core-rs` window `>=0.31.0,<0.32.0`; the live window is `>=0.34.70,<0.35.0` (pyproject.toml:48). Because accepted decision records are immutable, decide whether to leave that illustrative number alone or record the window as "owned by publish.yml" rather than a literal.

Found during the sase-core agent-maintainability research (research.24 consolidation).

## Notes

[2026-09-22T16:29:27Z · sase-165.land] Fixed by sase-165.3 (772f3f199): rust_core_backend_boundary core memory now says sase-core is a linked repo opened with 'sase repo open sase-core' (no ../sase-core paths), and names the sase-core-revision.txt pin moved past the core commit (see docs/rust_backend.md). The AGENTS.md read hint is delivered at open time by 'sase repo open' on stderr (verified live), not in core memory, per plan. decisions:rust-core-required left unedited per plan decision 8 (accepted records are immutable; window is illustrative).

## Lineage

```mermaid
flowchart TD
    n0["sase-15w: rust_core_backend_boundary points agents at a nonexistent ../sase-core and omits the linked-repo workflow [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-165.3][1] | Check dependency bead status for instruction-delivery phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-165.3/README.md

<!-- sase:referenced-by:end -->
