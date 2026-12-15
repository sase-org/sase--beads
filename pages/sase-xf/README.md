# Bead: sase-xf — Temporary provider priority in Provider Routing

[Bead Pages](../README.md) / sase-xf

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0gs](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0gs.md) · **Assignee:** `sase-xf.land`
**Created:** 2026-09-06 14:31:03 EDT · **Closed:** 2026-09-07 01:44:34 EDT
**Plan:** [202609/provider\_priority.md](https://github.com/sase-org/sase--plans/blob/main/202609/provider_priority.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/provider_priority.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/provider_priority.md

<!-- sase:links:end -->

## Description

Let users temporarily favor one provider in model alias pools through Provider Routing, with reversible state, reliable fallback behavior, and clear visual feedback throughout ACE.

## Notes

[2026-09-07T05:44:34Z · sase-xf.land] Auto-closed by `sase stitch create` after create_commit landed 5db318521 ("fix(tui): show unavailable provider priorities"). No verification is implied by this note. Reopen with `sase bead open sase-xf`, or pass `-B|--do-not-close-bead` on mid-flight commits.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-xf.1](sase-xf.1.md) | Add provider priority state and policy to Rust core | ✓ closed | medium | 2026-09-06 | 1 | 1 |
| [sase-xf.2](sase-xf.2.md) | Integrate provider priority into routing and cached previews | ✓ closed | medium | 2026-09-06 | 1 | 1 |
| [sase-xf.3](sase-xf.3.md) | Ship the prioritize interaction and visual treatment | ✓ closed | medium | 2026-09-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-xf: Temporary provider priority in Provider Routing [closed]"]
    n1["sase-xf.1: Add provider priority state and policy to Rust core [closed]"]
    n2["sase-xf.2: Integrate provider priority into routing and cached previews [closed]"]
    n3["sase-xf.3: Ship the prioritize interaction and visual treatment [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-xf.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xf.1/README.md) | [sase-xf.1](sase-xf.1.md) | 1 |
| [bbugyi200.athena.sase-xf.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xf.2/README.md) | [sase-xf.2](sase-xf.2.md) | 1 |
| [bbugyi200.athena.sase-xf.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xf.3/README.md) | [sase-xf.3](sase-xf.3.md) | 1 |
| [bbugyi200.athena.sase-xf.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-xf.land.md) | [sase-xf](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@08c4c84`](https://github.com/sase-org/sase-core/commit/08c4c84044f533204d92779c8a6f9f023dee5a8a) | feat(provider): add provider priority core policy | [sase-xf.1](sase-xf.1.md) | 2026-09-06 15:03:30 EDT |
| sase | [`24ac549`](https://github.com/sase-org/sase/commit/24ac549dd1a6079081fd8fbd216e65689abb9405) | feat: integrate provider priority routing context | [sase-xf.2](sase-xf.2.md) | 2026-09-06 22:44:15 EDT |
| sase | [`b4e9e8a`](https://github.com/sase-org/sase/commit/b4e9e8a0b5fa4041ec6b5bde1344c831b7141240) | feat(ace): ship provider priority controls | [sase-xf.3](sase-xf.3.md) | 2026-09-07 00:58:14 EDT |
| sase | [`5db3185`](https://github.com/sase-org/sase/commit/5db318521be61fd497dbbc94929d820f9e6f074e) | fix(tui): show unavailable provider priorities | [sase-xf](README.md) | 2026-09-07 01:42:10 EDT |
