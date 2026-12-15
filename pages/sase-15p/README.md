# Bead: sase-15p — Antigravity (agy) subscription usage windows and default header indicator

[Bead Pages](../README.md) / sase-15p

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0os](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0os.md) · **Assignee:** `sase-15p.land`
**Created:** 2026-09-21 15:31:51 EDT · **Closed:** 2026-09-21 20:04:45 EDT
**Plan:** [202609/agy\_usage\_windows.md](https://github.com/sase-org/sase--plans/blob/main/202609/agy_usage_windows.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/agy_usage_windows.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-15v][2] | sase-15p.1 landed provider_usage_normalize_agy_usage in sase-core without a pin bump; the broken bot could not propose it, turning the Master Gate red |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/agy_usage_windows.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15v/README.md

<!-- sase:links:end -->

## Description

SASE collects Antigravity's four subscription usage windows on the normal background cadence at zero model cost, and the top-right TUI header shows agy's Gemini weekly window by default (for example `🪐 96% 6d1h`) whenever agy is installed and in use, proven by a live post-landing screenshot saved as a SASE artifact.

## Notes

[2026-09-21T23:06:29Z · sase-15p.land] LAND PROGRESS (sase-15p.land, 2026-09-21): verified phases 1-3 in code (sase-core 45a966c; sase 8e0f38a53, 80c0f549e). Fixed epic-caused bug: usage/agy.py read stderr via buffered stream.read(4096), which blocked until 4096 bytes/EOF so the auth-prompt marker was never seen (logged-out probe hit timeout); now os.read(fd). Ratcheted sase-core-revision.txt 2857d6a -> 8886406 (contains agy binding; Master Gate agy tests + binding lint were red at old pin). Both changes uncommitted in the land workspace pending finalization. just check: ruff/mypy/symvision green, 16 unrelated pre-existing test failures, all 14 agy probe tests pass. Live: sase update + sase usage refresh -p agy -> 4 windows; screenshot PASS file:explicit:ab2704769ca09c43dfddf703 (🪐 93% 5d21h, no family:). BLOCKER: pyproject sase-core-rs floor (>=0.34.70) cannot be raised until sase-core release PR #310 (v0.34.71, contains agy normalizer) is merged and published; gate raised for user. Follow-ups: +1 sase-14i (4th allowlist arm), +1 sase-14u (stale test_usage_config), +1 sase-15o (stale agy trajectory gate + docstring); declined exhausted-payload fixture task (not actionable until a real exhausted payload is observed; already recorded in plan Risks #1).

[2026-09-21T23:36:09Z · research.24.final] DISCOVERED ISSUE (research.24 lead, 2026-09-21): sase master's Master Gate lint step 'Check pinned core bindings' has failed on every master push since 8e0f38a53 (~20:15Z): 'sase_core_rs 0.34.70 is missing 1 of 680 required binding(s): provider_usage_normalize_agy_usage'. sase-core-revision.txt is still 2857d6a, which predates sase-core 45a966c (this epic's sase-15p.1 normalizer). Ratchet sase-core-revision.txt to a sase-core commit >= 45a966c (HEAD is 8886406) during landing. The scheduled ratchet bot cannot do it for you: it is broken (filed as sase-15v).

[2026-09-22T00:04:45Z · sase-15p.land--1] LANDED (sase-15p.land): Verified phases 1-3 in code (sase-core 45a966c normalizer + Gemini weekly anchor; sase 8e0f38a53 hardened agy collector/provider hooks; 80c0f549e header naming, default config, snapshots). Epic-caused fix: usage/agy.py now reads probe stderr with os.read(fd) instead of buffered stream.read(4096), which blocked and hid the auth-prompt marker. Released sase-core v0.34.71 (PR #310, user-approved gate) containing provider_usage_normalize_agy_usage; raised pyproject floor to sase-core-rs>=0.34.71,<0.35.0, refreshed uv.lock (0.34.70->0.34.71), ratcheted sase-core-revision.txt 2857d6a -> c5186cc. just install + sase tool run check: ruff/mypy/symvision green, all 14 agy probe tests pass, 13 pre-existing unrelated failures (session_proc_reporter, cleanup panel clan e2e, bead cli at-path classification, shard table drift, test_usage_config [sase-14u], notification question pane, commit bead hooks). Live proof: screenshot file:explicit:ab2704769ca09c43dfddf703 shows header 🪐 93% 5d21h with 4 agy windows collected. Follow-ups: +1 corroboration on sase-14i (4th allowlist arm), sase-14u (stale test_usage_config), sase-15o (stale agy trajectory gate + docstring); declined exhausted-payload fixture task (not actionable until a real exhausted payload is observed; recorded in plan Risks #1). No epic-symbol entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-15p.1](sase-15p.1.md) | Rust normalizer and Gemini weekly anchor rule | ✓ closed | medium | 2026-09-21 | 1 | 1 |
| [sase-15p.2](sase-15p.2.md) | Hardened agy usage collector and provider hooks | ✓ closed | medium | 2026-09-21 | 1 | 1 |
| [sase-15p.3](sase-15p.3.md) | Header naming polish, default config, and snapshots | ✓ closed | small | 2026-09-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-15p: Antigravity (agy) subscription usage windows and default header indicator [closed]"]
    n1["sase-15p.1: Rust normalizer and Gemini weekly anchor rule [closed]"]
    n2["sase-15p.2: Hardened agy usage collector and provider hooks [closed]"]
    n3["sase-15p.3: Header naming polish, default config, and snapshots [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-15p.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-15p.1/README.md) | [sase-15p.1](sase-15p.1.md) | 1 |
| [bbugyi200.athena.sase-15p.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-15p.2/README.md) | [sase-15p.2](sase-15p.2.md) | 1 |
| [bbugyi200.athena.sase-15p.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-15p.3/README.md) | [sase-15p.3](sase-15p.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@45a966c`](https://github.com/sase-org/sase-core/commit/45a966c64523f21a90959758317088869618b1ee) | feat(provider-usage): add agy usage normalizer and Gemini weekly anchor rule | [sase-15p.1](sase-15p.1.md) | 2026-09-21 15:50:37 EDT |
| sase | [`8e0f38a`](https://github.com/sase-org/sase/commit/8e0f38a532354685635d6534fd351b8c189ce100) | feat(agy): hardened usage collector, provider hooks, fixture, tests, docs (interim; verification pending build) | [sase-15p.2](sase-15p.2.md) | 2026-09-21 16:15:05 EDT |
| sase | [`80c0f54`](https://github.com/sase-org/sase/commit/80c0f549e4dba7467756f2827c05940b82f9b3e5) | feat(agy): header naming polish, default config, and snapshots | [sase-15p.3](sase-15p.3.md) | 2026-09-21 17:56:08 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.24.final][1] | Check whether the agy normalizer epic owns the current pin drift on master | 1 |
| read-by | [agent:sase-14n.15.land][2] | Check agy epic status for agy usage probe test failure | 1 |
| read-by | [agent:sase-15p.3][3] | check epic phase statuses for header-default dependencies | 1 |
| read-by | [agent:sase-15p.land--1][4] | Need the parent link | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.24.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-15p.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-15p.land.md

<!-- sase:referenced-by:end -->
