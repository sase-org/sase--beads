# Bead: sase-1wd.1 — Honoured-effort provider capability

[Bead Pages](../README.md) / [sase-1wd](README.md) / sase-1wd.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1iy](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1iy.md) · **Assignee:** `sase-1wd.1` · **Size:** small
**Created:** 2026-12-02 07:08:44 EST · **Closed:** 2026-12-02 08:49:25 EST
**Plan:** [202612/capacity\_row\_models.md](https://github.com/sase-org/sase--plans/blob/main/202612/capacity_row_models.md)

## Description

effort: add an optional provider hook and registry accessor for honoured reasoning-effort levels, then stop model labels and the TUI restart directive from reporting effort the provider never applied (fixes sase-1wa).

## Notes

[2026-12-02T13:49:25Z · sase-1wd.1] Implemented and documented the optional honoured-effort provider capability; all built-in adapters declare their supported levels, unknown registry capability fails open, unsupported effort is hidden from model labels and restart directives.  passed (including scoped tests, 37m 6s); No --epic-symbol entries in this working tree. reported no remaining entries.

## Dependencies

- **Blocks:** [sase-1wd.2](sase-1wd.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wd.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.1/README.md) | [sase-1wd.1](sase-1wd.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`65e1d74`](https://github.com/sase-org/sase/commit/65e1d742a0be7586ae32e1102c9289e409675d2c) | feat(llm-provider): report honoured reasoning effort | [sase-1wd.1](sase-1wd.1.md) | 2026-12-02 08:50:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wd.1][1] | Need the phase scope, design file, decisions, and prior work notes before completing this assigned phase | 2 |
| read-by | [agent:sase-1wd.land--1][2] | Audit every closed phase and note before landing the capacity model epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.land.md

<!-- sase:referenced-by:end -->
