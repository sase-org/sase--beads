# Bead: sase-1n4 — Guide: inspect and share Projects statistics from the CLI with sase stats project

[Bead Pages](../README.md) / sase-1n4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1m3.land` · **Size:** small
**Created:** 2026-10-19 16:25:35 EDT

## Description

\## Feature proposal

Guide candidate proposed by phase sase-1m3.10 (note #2, epic sase-1m3): add one
task-oriented Guide page under `docs/guides/` that walks a reader through inspecting and
sharing the Admin Center Statistics → Projects report from the CLI with `sase stats
project` — reading the card and coverage line, switching `-r` ranges and `-g`
groupings (project/repo/model/patch), narrowing with `-p`, refreshing refs with `-F`,
and exporting with `-f markdown` or `-j` (piping the versioned JSON envelope to `jq`).
Link facts from `docs/reference/cli/stats.md` and `docs/reference/tui/admin-center.md`
rather than restating them, and follow `docs/contribute/writing-docs.md` (Guide tier,
one goal per page).


Epic sase-1m3 built the command and its generated reference page; its phase workers may
not create beads or new Guide pages, and the docs routing rule records guide candidates
as tasks for the docs-editor flow (see sase-1m1, sase-1m8) instead.

## Lineage

```mermaid
flowchart TD
    n0["sase-1n4: Guide: inspect and share Projects statistics from the CLI with sase stats project [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qz.land][1] | Need precedent task type for guide-candidate follow-ups | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md

<!-- sase:referenced-by:end -->
