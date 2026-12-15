# Bead: sase-6s — Commits filter bar with live preview and completion

[Bead Pages](../README.md) / sase-6s

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-18 08:18:53 EDT · **Closed:** 2026-07-18 10:21:22 EDT
**Plan:** [202607/commits\_filter\_bar.md](https://github.com/sase-org/sase--plans/blob/main/202607/commits_filter_bar.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/commits_filter_bar.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/commits_filter_bar.md

<!-- sase:links:end -->

## Description

The Artifacts Commits sub-tab is filtered through a slash-triggered, completion-assisted inline filter bar that updates the timeline live without ever blocking the TUI, replacing the broken modal-based `f` flow.

## Notes

[2026-07-18T14:30:59Z · bryanbugyi34@gmail.com] COMMIT: 53d88a5

[2026-07-30T22:03:49Z · bryanbugyi34@gmail.com] [2026-07-18T14:30:37Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 6bd3617f7

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6s.1](sase-6s.1.md) | Commit filter query language | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6s.2](sase-6s.2.md) | CommitFilterBar widget and completion | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6s.3](sase-6s.3.md) | Pane wiring, live preview, and keymaps | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6s.4](sase-6s.4.md) | Visual polish and verification | ✓ closed | small | 2026-07-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6s: Commits filter bar with live preview and completion [closed]"]
    n1["sase-6s.1: Commit filter query language [closed]"]
    n2["sase-6s.2: CommitFilterBar widget and completion [closed]"]
    n3["sase-6s.3: Pane wiring, live preview, and keymaps [closed]"]
    n4["sase-6s.4: Visual polish and verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6s.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6s.1/README.md) | [sase-6s.1](sase-6s.1.md) | 1 |
| [bbugyi200.athena.sase-6s.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6s.2/README.md) | [sase-6s.2](sase-6s.2.md) | 1 |
| [bbugyi200.athena.sase-6s.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6s.3/README.md) | [sase-6s.3](sase-6s.3.md) | 1 |
| [bbugyi200.athena.sase-6s.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6s.4/README.md) | [sase-6s.4](sase-6s.4.md) | 1 |
| [bbugyi200.athena.sase-6s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6s.land/README.md) | [sase-6s](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d857fc7`](https://github.com/sase-org/sase/commit/d857fc7c62feafc37e8be5678b5aab8f602efda4) | feat: add commit filter query language (sase-6s.1) | [sase-6s.1](sase-6s.1.md) | 2026-07-18 08:46:43 EDT |
| sase | [`6f8a97a`](https://github.com/sase-org/sase/commit/6f8a97a6f1ea79c9f55a53f6dca660a62c6547b8) | feat(tui): add commit filter bar completion widget (sase-6s.2) | [sase-6s.2](sase-6s.2.md) | 2026-07-18 09:12:54 EDT |
| sase | [`a18747f`](https://github.com/sase-org/sase/commit/a18747fccf77f5e36b75428a741e82cd3b090685) | feat(tui): integrate live commit filter bar (sase-6s.3) | [sase-6s.3](sase-6s.3.md) | 2026-07-18 09:44:21 EDT |
| sase | [`fd1f865`](https://github.com/sase-org/sase/commit/fd1f865eddaf25511758e83c1893597b4e8559eb) | test(tui): cover commits filter bar visual states (sase-6s.4) | [sase-6s.4](sase-6s.4.md) | 2026-07-18 10:06:44 EDT |
| sase | [`6bd3617`](https://github.com/sase-org/sase/commit/6bd3617f73d9aecfe8f69f853074cc7c8696d23a) | refactor: remove expired filter epic scaffolding (sase-6s) | [sase-6s](README.md) | 2026-07-18 10:30:37 EDT |
| sase--plans | [`sase--plans@d856d2c`](https://github.com/sase-org/sase--plans/commit/d856d2c9d2acd69b5fcb0181b7388adee0ab331c) | docs: mark commits filter epic plan done (sase-6s) | [sase-6s](README.md) | 2026-07-18 10:30:59 EDT |
