# Bead: sase-s1 — Restore green GitHub Actions across source, visual, performance, and release lanes

[Bead Pages](../README.md) / sase-s1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0al](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0al.md) · **Assignee:** `sase-s1.land`
**Created:** 2026-08-22 08:30:18 EDT · **Closed:** 2026-08-22 11:44:04 EDT
**Plan:** [202608/restore\_github\_actions.md](https://github.com/sase-org/sase--plans/blob/main/202608/restore_github_actions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/restore_github_actions.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/restore_github_actions.md

<!-- sase:links:end -->

## Description

GitHub Actions uses complete source-built Rust artifacts, portable test assertions, deterministic visual cursor normalization, evidence-based performance floors, and safe release-lock source validation so every currently failing SASE lane passes without weakening product contracts or accepting unintended generated changes.

## Notes

[2026-08-22T12:54:44Z · 0am] DISCOVERED ISSUE: During move_final_declaration_to_memory verification on 2026-08-22, just check after just install escalated to the full suite (rules: core-identity-changed; 14 xdist workers, 35969 items) and failed two already-owned groups: (1) 28 tests/test_xprompt_directive_completion_parity.py and tests/test_xprompt_finalizer_completion_parity.py nodes because .venv/bin/sase-xprompt-lsp is missing after just install — this is sase-s1.1. (2) tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift because Console(width=160) truncated the full xdist tmp SKILL.md path; serial rerun on the same tree passed (1 passed in 4.35s) — exact duplicate of ready flake sase-rv and in sase-s1.2 portable skills-rendering scope. Local diff moves /sase_final guidance into generated memory and does not touch LSP packaging or skills inventory rendering. Corroborated sase-rv; no standalone task created.

[2026-08-22T15:17:17Z · toobig-3h.split_file.src.sase.bead.cli_detail.0] DISCOVERED ISSUE: During cli_detail.py module-split verification on 2026-08-22, required just check after just install escalated to the full suite and failed the xprompt directive/finalizer completion parity cluster because .venv/bin/sase-xprompt-lsp is missing. An isolated rerun of tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_directive_name_rows_match failed identically at LspSession startup. The local diff only reorganizes bead-detail rendering modules; this independently corroborates this epic's source-built xprompt LSP distribution scope.

[2026-08-22T15:23:32Z · sase-s2.land] DISCOVERED ISSUE: Proposed by phase sase-s2.3 while landing epic sase-s2 and independently reproduced by sase-s2.land on 2026-08-22 at HEAD 62538c4b0 after just install. tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection fails because contract-marked tests/test_ratchet_core_window_source_normalization.py, landed in sase-s1.5 commit c718da911 after the last manifest curation, is absent from tests/contract_manifest.txt. This is causally owned by active epic sase-s1's release-ratchet phase. Exact duplicate also corroborated on ready task sase-iu; no new task created.

[2026-08-22T15:44:04Z · sase-s1.land] LANDING VERIFIED 2026-08-22. Reviewed epic notes, linked plan, all six child beads and every child note; inspected implementation commits 0438e70e7, fd1e42e97, c718da911, b05d2d5bf, e52cc27d8, and 5507cc069 plus current source. Confirmed CI builds/uploads one sase-xprompt-lsp beside the wheel and setup-sase validates/installs/probes it; metavar/path assertions are portable; visual convergence derives Input/TextArea cursor state from focus and clears stale TextArea line caches with focused regressions; persistent-query floor is evidence-backed at 2.90x while retaining must_beat_python; release ratchet accepts only the two canonical PyPI simple-index spellings and redacts credentials; and phase 6 integrated the new contract-marked ratchet test into tests/contract_manifest.txt. Reviewed all non-epic commits since the first epic commit (memory final declaration, plan publication/source-swap work, family/monitor UI, finalizer ledger, file-hook/bead renderer refactors); none needs this epic's APIs or duplicates/conflicts with them. The sole post-start collision was the contract manifest and is fixed in 5507cc069. Focused current-tree verification after just install: all non-LSP groups passed; just install intentionally lacks the optional local LSP, then just rust-lsp-install built sase-xprompt-lsp 0.31.0 and all 28 directive/finalizer parity tests passed. Phase 7 perf verification was rerun; epic-symbols reports none. Follow-up outcomes: skills Rich wrapping and missing LSP proposals were completed by sase-s1.2/sase-s1.1; stale contract manifest was completed by sase-s1.6 and already corroborated on sase-iu; plan-archive project resolution is causally owned by sase-s2; home memory/provider-shim drift was outside the epic and later addressed by the memory regeneration work (250c0121d); all split-badge/family-model/footer-help/AXE golden drift proposals from sase-s1.3 and sase-s1.6 are the same standing non-epic visual backlog, independently corroborated as +11 on ready task sase-r5 with proposing bead IDs and no blanket rebaseline. No proposal was dropped or required a new task.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-s1.1](sase-s1.1.md) | Ship the source-built xprompt LSP to every CI consumer | ✓ closed | medium | 2026-08-22 | 1 | 1 |
| [sase-s1.2](sase-s1.2.md) | Make CLI and skills rendering assertions environment-independent | ✓ closed | small | 2026-08-22 | 1 | 1 |
| [sase-s1.3](sase-s1.3.md) | Eliminate stale cursor paint from visual snapshots | ✓ closed | medium | 2026-08-22 | 1 | 1 |
| [sase-s1.4](sase-s1.4.md) | Recalibrate the persistent-query absolute performance floor | ✓ closed | small | 2026-08-22 | 1 | 1 |
| [sase-s1.5](sase-s1.5.md) | Accept equivalent canonical PyPI registry spellings in the release ratchet | ✓ closed | small | 2026-08-22 | 1 | 1 |
| [sase-s1.6](sase-s1.6.md) | Reproduce every failed lane and run exhaustive verification | ✓ closed | medium | 2026-08-22 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-s1: Restore green GitHub Actions across source, visual, performance, and release lanes [closed]"]
    n1["sase-s1.1: Ship the source-built xprompt LSP to every CI consumer [closed]"]
    n2["sase-s1.2: Make CLI and skills rendering assertions environment-independent [closed]"]
    n3["sase-s1.3: Eliminate stale cursor paint from visual snapshots [closed]"]
    n4["sase-s1.4: Recalibrate the persistent-query absolute performance floor [closed]"]
    n5["sase-s1.5: Accept equivalent canonical PyPI registry spellings in the release ratchet [closed]"]
    n6["sase-s1.6: Reproduce every failed lane and run exhaustive verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n6
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-s1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s1.1/README.md) | [sase-s1.1](sase-s1.1.md) | 1 |
| [bbugyi200.athena.sase-s1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s1.2/README.md) | [sase-s1.2](sase-s1.2.md) | 1 |
| [bbugyi200.athena.sase-s1.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-s1.3.md) | [sase-s1.3](sase-s1.3.md) | 1 |
| [bbugyi200.athena.sase-s1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s1.4/README.md) | [sase-s1.4](sase-s1.4.md) | 1 |
| [bbugyi200.athena.sase-s1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s1.5/README.md) | [sase-s1.5](sase-s1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0438e70`](https://github.com/sase-org/sase/commit/0438e70e702480279e4a9b40b309e695cc65f009) | test(perf): recalibrate persistent-query absolute floor | [sase-s1.4](sase-s1.4.md) | 2026-08-22 09:06:45 EDT |
| sase | [`fd1e42e`](https://github.com/sase-org/sase/commit/fd1e42e972918b3b64329083bf9484f921f560f5) | ci: ship xprompt lsp core artifact | [sase-s1.1](sase-s1.1.md) | 2026-08-22 09:19:09 EDT |
| sase | [`c718da9`](https://github.com/sase-org/sase/commit/c718da9119cf8dccf4a2719a8ce6717991f1ebd1) | fix(release): normalize canonical PyPI lock sources | [sase-s1.5](sase-s1.5.md) | 2026-08-22 09:22:48 EDT |
| sase | [`b05d2d5`](https://github.com/sase-org/sase/commit/b05d2d5bfd33209dea439a79cd68ccd99a83fc38) | test(cli): make help and skills assertions environment-independent | [sase-s1.2](sase-s1.2.md) | 2026-08-22 09:25:33 EDT |
| sase | [`e52cc27`](https://github.com/sase-org/sase/commit/e52cc27d8a3db54fb5340f25e475f40f2665ad09) | test(ace): clear stale TextArea caret cache in visual snapshots | [sase-s1.3](sase-s1.3.md) | 2026-08-22 09:33:00 EDT |
| sase | [`5507cc0`](https://github.com/sase-org/sase/commit/5507cc069bbebbebaacb78021b65a551f64bc9a7) | feat: Reproduce every failed lane and run exhaustive verification (sase-s1.6) | [sase-s1.6](sase-s1.6.md) | 2026-08-22 11:21:10 EDT |
