# Bead: sase-6w — Numbered member rosters for clan and family detail panels

[Bead Pages](../README.md) / sase-6w

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-18 17:47:19 EDT · **Closed:** 2026-07-18 21:34:58 EDT
**Plan:** [202607/member\_roster\_sections.md](https://github.com/sase-org/sase--plans/blob/main/202607/member_roster_sections.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/member_roster_sections.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/member_roster_sections.md

<!-- sase:links:end -->

## Description

Clan and family container rows open with a visually distinct, numbered CLAN MEMBERS / FAMILY MEMBERS roster whose numbers double as one-keystroke jump keys, whose entries fold individually through the panel fold keymaps, and every section of the family detail panel responds to all three fold levels.

## Notes

[2026-07-19T01:38:47Z · bryanbugyi34@gmail.com] COMMIT: 66ed9d1

[2026-07-30T22:05:02Z · bryanbugyi34@gmail.com] [2026-07-19T01:38:14Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 8ebf710f4

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6w.1](sase-6w.1.md) | Shared numbered roster section and clan panel adoption | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6w.2](sase-6w.2.md) | FAMILY MEMBERS section and fold-aware family detail | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6w.3](sase-6w.3.md) | Digit-key member jump navigation | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6w.4](sase-6w.4.md) | PNG snapshot coverage and end-to-end polish | ✓ closed | small | 2026-07-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6w: Numbered member rosters for clan and family detail panels [closed]"]
    n1["sase-6w.1: Shared numbered roster section and clan panel adoption [closed]"]
    n2["sase-6w.2: FAMILY MEMBERS section and fold-aware family detail [closed]"]
    n3["sase-6w.3: Digit-key member jump navigation [closed]"]
    n4["sase-6w.4: PNG snapshot coverage and end-to-end polish [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6w.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6w.1/README.md) | [sase-6w.1](sase-6w.1.md) | 1 |
| [bbugyi200.athena.sase-6w.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6w.2/README.md) | [sase-6w.2](sase-6w.2.md) | 1 |
| [bbugyi200.athena.sase-6w.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6w.3/README.md) | [sase-6w.3](sase-6w.3.md) | 1 |
| [bbugyi200.athena.sase-6w.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6w.4/README.md) | [sase-6w.4](sase-6w.4.md) | 1 |
| [bbugyi200.athena.sase-6w.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-6w.land.md) | [sase-6w](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`657ebce`](https://github.com/sase-org/sase/commit/657ebce13e0242f5586a00ade616bf279278e2fa) | feat(ace): add shared numbered clan roster (sase-6w.1) | [sase-6w.1](sase-6w.1.md) | 2026-07-18 18:12:33 EDT |
| sase | [`e6d49ae`](https://github.com/sase-org/sase/commit/e6d49ae6a291fa0b8ebbe23e1f1e579f9ddde9f6) | feat(tui): add fold-aware family detail panels (sase-6w.2) | [sase-6w.2](sase-6w.2.md) | 2026-07-18 18:49:42 EDT |
| sase | [`3877dce`](https://github.com/sase-org/sase/commit/3877dcedee60955cbef1467f925a4018828d2114) | feat(tui): add numbered member jump navigation (sase-6w.3) | [sase-6w.3](sase-6w.3.md) | 2026-07-18 19:58:14 EDT |
| sase | [`4283f40`](https://github.com/sase-org/sase/commit/4283f4092d9e77939efc867e452359494fb5843d) | test(tui): cover numbered member roster flows (sase-6w.4) | [sase-6w.4](sase-6w.4.md) | 2026-07-18 20:47:36 EDT |
| sase | [`8ebf710`](https://github.com/sase-org/sase/commit/8ebf710f4a1a0c13dd23585212c77506eb7881ce) | test: align statistics fixtures and agent snapshots (sase-6w) | [sase-6w](README.md) | 2026-07-18 21:38:14 EDT |
| sase--plans | [`sase--plans@66ed9d1`](https://github.com/sase-org/sase--plans/commit/66ed9d1dfd4663d37e2273333bd97b2015aae9f5) | docs: mark member roster plan done (sase-6w) | [sase-6w](README.md) | 2026-07-18 21:38:47 EDT |
