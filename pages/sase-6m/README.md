# Bead: sase-6m — Multi-parent fork conversations

[Bead Pages](../README.md) / sase-6m

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-17 15:09:34 EDT · **Closed:** 2026-07-17 17:07:10 EDT
**Plan:** [202607/multi\_parent\_fork.md](https://github.com/sase-org/sase--plans/blob/main/202607/multi_parent_fork.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/multi_parent_fork.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/multi_parent_fork.md

<!-- sase:links:end -->

## Description

The fork xprompt accepts an ordered set of agent parents, preserves every parent conversation with clear provenance, waits for all parents, uses neutral auto-naming for merged children, and offers consistent completion and diagnostics in ACE and the xprompt LSP.

## Notes

[2026-07-17T21:10:02Z · bryanbugyi34@gmail.com] COMMIT: 463fed9

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6m.1](sase-6m.1.md) | Repeatable agent-input contract | ✓ closed | small | 2026-07-17 | 1 | 2 |
| [sase-6m.2](sase-6m.2.md) | Multi-parent fork semantics | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6m.3](sase-6m.3.md) | Editor completion parity and end-to-end verification | ✓ closed | small | 2026-07-17 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6m: Multi-parent fork conversations [closed]"]
    n1["sase-6m.1: Repeatable agent-input contract [closed]"]
    n2["sase-6m.2: Multi-parent fork semantics [closed]"]
    n3["sase-6m.3: Editor completion parity and end-to-end verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6m](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-6m.md) | [sase-6m](README.md) | 1 |
| [bbugyi200.athena.sase-6m.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6m.1/README.md) | [sase-6m.1](sase-6m.1.md) | 2 |
| [bbugyi200.athena.sase-6m.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6m.2/README.md) | [sase-6m.2](sase-6m.2.md) | 1 |
| [bbugyi200.athena.sase-6m.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6m.3/README.md) | [sase-6m.3](sase-6m.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e402dca`](https://github.com/sase-org/sase-core/commit/e402dca0ee8ba167d240832e2bd93fd06f1bfec6) | feat(xprompt): add repeatable input metadata (sase-6m.1) | [sase-6m.1](sase-6m.1.md) | 2026-07-17 15:53:49 EDT |
| sase | [`762736f`](https://github.com/sase-org/sase/commit/762736fd680d566c4961dcd838c621d0e3c272cc) | feat(xprompt)!: support repeatable input binding (sase-6m.1) | [sase-6m.1](sase-6m.1.md) | 2026-07-17 15:55:33 EDT |
| sase | [`900c75f`](https://github.com/sase-org/sase/commit/900c75f5b1ef2e28d42b4bd593708b5228d3cf41) | feat: support multi-parent fork conversations (sase-6m.2) | [sase-6m.2](sase-6m.2.md) | 2026-07-17 16:18:21 EDT |
| sase-core | [`sase-core@c084b6e`](https://github.com/sase-org/sase-core/commit/c084b6e82b07f9b469b965996862d9da43d15bba) | feat(lsp): complete repeatable agent arguments (sase-6m.3) | [sase-6m.3](sase-6m.3.md) | 2026-07-17 16:52:43 EDT |
| sase | [`0de3c14`](https://github.com/sase-org/sase/commit/0de3c14e23925147089050adcfd9940e95054a2a) | feat(editor): complete repeatable agent arguments (sase-6m.3) | [sase-6m.3](sase-6m.3.md) | 2026-07-17 16:53:33 EDT |
| sase--plans | [`sase--plans@463fed9`](https://github.com/sase-org/sase--plans/commit/463fed98b0195aa0744bfa496b8ee0a492e0e235) | docs: mark multi-parent fork plan done (sase-6m) | [sase-6m](README.md) | 2026-07-17 17:10:02 EDT |
