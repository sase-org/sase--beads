# Bead: sase-6v — Script-only chops with structured launch proposals

[Bead Pages](../README.md) / sase-6v

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-18 15:41:27 EDT · **Closed:** 2026-07-18 23:01:37 EDT
**Plan:** [202607/chops\_redesign.md](https://github.com/sase-org/sase--plans/blob/main/202607/chops_redesign.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/chops_redesign.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/chops_redesign.md

<!-- sase:links:end -->

## Description

Chops become script-only, are referenced by full script name, emit a versioned structured JSON result that the axe runner turns into supervised sase agent launches, and gain declarative triggers/guards, fail-closed validation, keyed composition, and generic multi-target fan-out. Personal chop scripts move to the bbugyi200/bugyi-chops PyPI plugin, and the chop-owned xprompt workflows are retired in favor of shared sase functionality.

## Notes

[2026-07-19T03:11:27Z · bryanbugyi34@gmail.com] COMMIT: 5114a69ef

[2026-07-30T22:04:25Z · bryanbugyi34@gmail.com] [2026-07-19T03:02:07Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: c38956fff

[2026-07-30T22:04:28Z · bryanbugyi34@gmail.com] [2026-07-19T03:02:33Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 84533a1

[2026-07-30T22:04:32Z · bryanbugyi34@gmail.com] [2026-07-19T03:09:37Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 9116e2c

[2026-07-30T22:04:35Z · bryanbugyi34@gmail.com] [2026-07-19T03:10:44Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 34b8f27

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6v.1](sase-6v.1.md) | Rust core chop engine and wire types | ✓ closed | small | 2026-07-18 | 1 | 2 |
| [sase-6v.2](sase-6v.2.md) | Script-only chops with full-name resolution | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6v.3](sase-6v.3.md) | Structured chop results and runner-executed launches | ✓ closed | small | 2026-07-18 | 0 | 0 |
| [sase-6v.4](sase-6v.4.md) | Chop SDK and builtin script consolidation | ✓ closed | small | 2026-07-18 | 0 | 0 |
| [sase-6v.5](sase-6v.5.md) | Declarative triggers, guards, and dedupe keys | ✓ closed | small | 2026-07-18 | 0 | 0 |
| [sase-6v.6](sase-6v.6.md) | Keyed composition, env parity, and target fan-out | ✓ closed | small | 2026-07-18 | 0 | 0 |
| [sase-6v.7](sase-6v.7.md) | Builtin refresh-docs chop and xprompt workflow retirement | ✓ closed | small | 2026-07-18 | 0 | 0 |
| [sase-6v.8](sase-6v.8.md) | bugyi-chops plugin package | ✓ closed | small | 2026-07-18 | 0 | 0 |
| [sase-6v.9](sase-6v.9.md) | Chezmoi config migration and end-to-end verification | ✓ closed | small | 2026-07-18 | 2 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6v: Script-only chops with structured launch proposals [closed]"]
    n1["sase-6v.1: Rust core chop engine and wire types [closed]"]
    n2["sase-6v.2: Script-only chops with full-name resolution [closed]"]
    n3["sase-6v.3: Structured chop results and runner-executed launches [closed]"]
    n4["sase-6v.4: Chop SDK and builtin script consolidation [closed]"]
    n5["sase-6v.5: Declarative triggers, guards, and dedupe keys [closed]"]
    n6["sase-6v.6: Keyed composition, env parity, and target fan-out [closed]"]
    n7["sase-6v.7: Builtin refresh-docs chop and xprompt workflow retirement [closed]"]
    n8["sase-6v.8: bugyi-chops plugin package [closed]"]
    n9["sase-6v.9: Chezmoi config migration and end-to-end verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.chop.refresh\_docs.sase.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.chop.refresh_docs.sase.1/README.md) | [sase-6v.9](sase-6v.9.md) | 1 |
| [bbugyi200.athena.chop.refresh\_docs.sase.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.chop.refresh_docs.sase.2/README.md) | [sase-6v.9](sase-6v.9.md) | 1 |
| [bbugyi200.athena.sase-6v.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6v.1/README.md) | [sase-6v.1](sase-6v.1.md) | 2 |
| [bbugyi200.athena.sase-6v.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6v.2/README.md) | [sase-6v.2](sase-6v.2.md) | 1 |
| [bbugyi200.athena.sase-6v.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6v.land/README.md) | [sase-6v](README.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@85bf2a2`](https://github.com/sase-org/sase-core/commit/85bf2a2d53d39ca6eeb9d4d3bd8819eaddad0a61) | feat: add axe chop domain engine (sase-6v.1) | [sase-6v.1](sase-6v.1.md) | 2026-07-18 16:21:05 EDT |
| sase | [`59a7b71`](https://github.com/sase-org/sase/commit/59a7b717289bed998b56a0ff19f38a2565228f90) | feat: expose axe chop core facade (sase-6v.1) | [sase-6v.1](sase-6v.1.md) | 2026-07-18 16:21:39 EDT |
| sase | [`8e4002b`](https://github.com/sase-org/sase/commit/8e4002bb4dd62d15bf8bf604c510fc517eeb0b90) | feat(axe)!: make chops script-only (sase-6v.2) | [sase-6v.2](sase-6v.2.md) | 2026-07-18 17:08:56 EDT |
| sase | [`da61f9a`](https://github.com/sase-org/sase/commit/da61f9ad4922602e57537e71289e6c83396fee6b) | docs: refresh agent grouping and ACE guides (sase-6v.9) | [sase-6v.9](sase-6v.9.md) | 2026-07-18 22:14:09 EDT |
| sase | [`fe9e8f3`](https://github.com/sase-org/sase/commit/fe9e8f301c46e5f85ac65f5dbaa9b1a3e3e75199) | docs: clarify clan navigation and fork behavior (sase-6v.9) | [sase-6v.9](sase-6v.9.md) | 2026-07-18 22:40:09 EDT |
| sase | [`de315ca`](https://github.com/sase-org/sase/commit/de315ca0f4263f4cefe50d1d66aa281addc6c9f5) | docs: fix stale chop reference in AXE daemon post (sase-6v) | [sase-6v](README.md) | 2026-07-18 23:02:10 EDT |
| sase--plans | [`sase--plans@654ea9d`](https://github.com/sase-org/sase--plans/commit/654ea9d1d3abdec0867193446f62c72b7f758754) | chore(plans): mark chops\_redesign plan done (sase-6v) | [sase-6v](README.md) | 2026-07-18 23:09:40 EDT |
| sase--plans | [`sase--plans@34b8f27`](https://github.com/sase-org/sase--plans/commit/34b8f27afe5e965be68e2f0272a741c88193c1ea) | chore(plans): add bugyi-chops PyPI publication plan (sase-71) (sase-6v) | [sase-6v](README.md) | 2026-07-18 23:10:43 EDT |
| sase | [`f6dc6d7`](https://github.com/sase-org/sase/commit/f6dc6d7c3469de29bf0acb7baa3b74b1211e7a1d) | refactor: drop unused chop symbols after epic close (sase-6v) | [sase-6v](README.md) | 2026-07-18 23:11:33 EDT |
