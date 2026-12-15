# Bead: sase-em — Render every user-facing timestamp in the configured timezone

[Bead Pages](../README.md) / sase-em

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sn](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sn/README.md) · **Assignee:** `sase-em.land`
**Created:** 2026-08-03 07:44:43 EDT · **Closed:** 2026-08-03 11:21:42 EDT
**Plan:** [202608/timezone\_display\_consistency.md](https://github.com/sase-org/sase--plans/blob/main/202608/timezone_display_consistency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/timezone_display_consistency.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/timezone_display_consistency.md

<!-- sase:links:end -->

## Description

Every timestamp SASE shows a human — TUI panes, CLI tables, generated Markdown pages — is rendered in the configured `timezone`, never in UTC and never in the host system clock, and a repo-wide guard test keeps new UTC/system-clock display sites from landing.

## Notes

[2026-08-03T15:21:42Z · sase-em.land] Verified all 6 phases against source, not just reports: parse_local/format_local land in src/sase/core/time.py:122,149 with docstrings and __all__ exports; tests/test_timezone_display_consistency.py carries 45 regressions including the AST guard for bare system-clock display sites (1-entry allowlist); the artifact-file calendar-date fix is real in sase-core (naive_local().date() bucketing, released in 0.17.15); docs updated in configuration.md, development.md, and ace.md. Reviewed every child note and every epic note; all were addressed.

Integration with changes that landed mid-epic surfaced two real gaps, both fixed here:
1. Commit 8cc3913fc (a different epic's land agent) set the sase-core-rs floor to >=0.17.14 AFTER sase-em.5 shipped its core-side fix, which only exists in 0.17.15. A published install would have silently failed acceptance criterion 1 (tests/test_timezone_display_consistency.py:393 asserts query_artifact_files(index, since=...) == [], which only holds with 0.17.15 bucketing). Bumped pyproject.toml, uv.lock, and the smoke expectation to >=0.17.15.
2. Commit 671999252 (sase-ej.6, 10:12) added a _load_agent_cli_history_config -> enabled=False monkeypatch to the visual fixture helper. sase-em.6 (10:43) regenerated config_center_agent_clis_marked_120x40.png and config_center_agent_clis_update_preview_120x40.png from a pre-rebase base where the history panel still rendered its empty-state box, so both goldens were stale at HEAD and failed. Confirmed the current render is correct (plugins_browser_agent_clis_history.py:49 gates on enabled) and version-independent (identical failure under core 0.17.14 and 0.17.15), then regenerated exactly those two goldens; no collateral drift.

Full 'just check' is green end to end: all fmt/lint stages including symvision, SASE validation, committed plans, and the complete test suite.

Follow-ups: created sase-ex (legacy artifact created_at offset normalization) and sase-ey (two CLI display sites the plan's site survey missed). Corroborated sase-e2 (+1, bead-lock flake) and sase-ct (+1) for tests/ace/tui/widgets/test_prompt_xprompt_highlight.py::test_xprompt_highlight_overlay_marks_spans_and_registers_styles, which failed once under full-suite load, passed in isolation and under -n 8, was never touched by this epic, and did not recur in the final green run. No follow-up proposals were declined.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-em.1](sase-em.1.md) | Shared display helpers in sase.core.time | ✓ closed | small | 2026-08-03 | 1 | 1 |
| [sase-em.2](sase-em.2.md) | Artifacts tab and artifact CLI | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-em.3](sase-em.3.md) | ACE modals, tools panel, and file panel | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-em.4](sase-em.4.md) | CLI tables, generated Markdown pages, and telemetry defaults | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-em.5](sase-em.5.md) | Artifact-file calendar dates in the configured timezone | ✓ closed | medium | 2026-08-03 | 1 | 2 |
| [sase-em.6](sase-em.6.md) | Repo-wide guard test and documentation | ✓ closed | small | 2026-08-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-em: Render every user-facing timestamp in the configured timezone [closed]"]
    n1["sase-em.1: Shared display helpers in sase.core.time [closed]"]
    n2["sase-em.2: Artifacts tab and artifact CLI [closed]"]
    n3["sase-em.3: ACE modals, tools panel, and file panel [closed]"]
    n4["sase-em.4: CLI tables, generated Markdown pages, and telemetry defaults [closed]"]
    n5["sase-em.5: Artifact-file calendar dates in the configured timezone [closed]"]
    n6["sase-em.6: Repo-wide guard test and documentation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n1 -.-> n6
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-em.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-em.1/README.md) | [sase-em.1](sase-em.1.md) | 1 |
| [bbugyi200.athena.sase-em.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-em.2/README.md) | [sase-em.2](sase-em.2.md) | 1 |
| [bbugyi200.athena.sase-em.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-em.3/README.md) | [sase-em.3](sase-em.3.md) | 1 |
| [bbugyi200.athena.sase-em.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-em.4/README.md) | [sase-em.4](sase-em.4.md) | 1 |
| [bbugyi200.athena.sase-em.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-em.5/README.md) | [sase-em.5](sase-em.5.md) | 2 |
| [bbugyi200.athena.sase-em.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-em.6/README.md) | [sase-em.6](sase-em.6.md) | 1 |
| [bbugyi200.athena.sase-em.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-em.land/README.md) | [sase-em](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2c70516`](https://github.com/sase-org/sase/commit/2c70516acaad31563eb4a07866a5a3f424204259) | feat(core-time): add parse\_local/format\_local display helpers | [sase-em.1](sase-em.1.md) | 2026-08-03 08:52:56 EDT |
| sase | [`d4be80d`](https://github.com/sase-org/sase/commit/d4be80d3f9a6c96890f6b83c8c4af0a20797f214) | fix(artifacts): render timestamps in configured timezone | [sase-em.2](sase-em.2.md) | 2026-08-03 09:39:09 EDT |
| sase-core | [`sase-core@e153a2e`](https://github.com/sase-org/sase-core/commit/e153a2ea40675cc6e3ab10ad966f9be875f26e4d) | fix(artifacts): honor embedded offsets for calendar dates | [sase-em.5](sase-em.5.md) | 2026-08-03 09:47:39 EDT |
| sase | [`eda7c15`](https://github.com/sase-org/sase/commit/eda7c1564387abf356e601dd32d86c68b4efedd8) | fix(artifacts): mint timestamps in the configured timezone | [sase-em.5](sase-em.5.md) | 2026-08-03 09:48:30 EDT |
| sase | [`c449ce2`](https://github.com/sase-org/sase/commit/c449ce27cf0cd18b0f5a78f80f8742963a7c97f3) | fix: render timestamps in configured timezone | [sase-em.4](sase-em.4.md) | 2026-08-03 09:50:08 EDT |
| sase | [`f0e562b`](https://github.com/sase-org/sase/commit/f0e562bda9965cf42ba6d8c9dbb152a5a4ed2fd7) | fix(tui): render panel timestamps in configured timezone | [sase-em.3](sase-em.3.md) | 2026-08-03 09:59:37 EDT |
| sase | [`6424082`](https://github.com/sase-org/sase/commit/6424082f968b220212dd3656413d076fd1ce9fb0) | fix: guard configured-timezone timestamp display | [sase-em.6](sase-em.6.md) | 2026-08-03 10:43:39 EDT |
| sase | [`f4acb79`](https://github.com/sase-org/sase/commit/f4acb79189412ea61d2a59cd919aaf5aaca79b1c) | build(deps): require sase-core-rs 0.17.15 | [sase-em](README.md) | 2026-08-03 11:23:53 EDT |
| sase--plans | [`sase--plans@3f70059`](https://github.com/sase-org/sase--plans/commit/3f700595b7fe85044244c18b7a619100642c9ecb) | docs: mark timezone display consistency plan done | [sase-em](README.md) | 2026-08-03 11:24:36 EDT |
