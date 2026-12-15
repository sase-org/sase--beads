# Bead: sase-s1.6 — Reproduce every failed lane and run exhaustive verification

[Bead Pages](../README.md) / [sase-s1](README.md) / sase-s1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0al](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0al.md) · **Assignee:** `sase-s1.6` · **Size:** medium
**Created:** 2026-08-22 08:30:23 EDT · **Closed:** 2026-08-22 10:42:58 EDT
**Plan:** [202608/restore\_github\_actions.md](https://github.com/sase-org/sase--plans/blob/main/202608/restore_github_actions.md)

## Description

integration-verification: combine the repairs, run focused reproductions plus full repository and visual gates, and inspect the resulting Actions signal.

## Notes

[2026-08-22T13:53:20Z · sase-s1.6] Focused reproductions on the combined master tree: workflow contract + ratchet tests + parser/skills 141 passed on 3.14; tox py312 84 passed for the same parser/skills files; freshly built sase-xprompt-lsp 0.29.13; directive/finalizer parity 28 passed; visual idle stale-caret regressions 2 passed; confirm_dialog_neutral still mismatches 6605 px from the known split-badge {█} at header y=91-115 with a single focused search caret and no blurred-TextArea double caret; just phase7-perf-check passed (persistent_query_keystroke rust 146.09us vs python 4188.42us, ceiling 193.44us); scratch release-please worktree ratchet 0.29.9->0.29.13 plus uv lock is idempotent on 3.12 and 3.14 (only sase version and sase-core-rs stanzas). Combined phase diffs had no golden PNGs, release-branch files, or linked-repo files. just validate passed. Remaining: full just test-visual, just check-full, and settled Actions inspection (gh token/rate-limit blocked mid-turn).

[2026-08-22T13:57:22Z · sase-s1.6] PROPOSED FOLLOW-UP: Rebaseline ACE PNG goldens for product chrome that predates this epic — just test-visual 352 failed/431 passed/1 skipped; majority 6556/6605 px teal split-badge {█} at header y=91-115 vs empty expected (same class as sase-s1.3); plus family-roster/Shells copy, models-panel, footer/help, AXE chrome. Inspected confirm_dialog_neutral: one focused search caret, no blurred-TextArea double caret. Do not mass-rebase in sase-s1.6; the caret-cache repair is not the remaining class.

[2026-08-22T14:42:02Z · sase-s1.6--1] just check-full on 104e02e: 16 failed / 36003 passed / 12 skipped. In-scope leftover: tests/contract_manifest.txt missing test_ratchet_core_window_source_normalization.py (sase-s1.5 pytest.mark.contract). Recurated to 54 entries, measured 26.9s serial (30s budget); focused contract+ratchet tests 35 passed; just lint passed. Remaining 15 failures are plan-archive project resolution (sase-s2).

[2026-08-22T14:42:27Z · sase-s1.6--1] PROPOSED FOLLOW-UP: Plan-approval archive cannot resolve a project from test action data — check-full and CI test(3.14) fail 15 tests with GateError/PlanApprovalActionError (missing project in keys like bundle_path, original_plan_file, plan_tier); sase-s2 already recorded this as a DISCOVERED ISSUE, not an sase-s1 diagnosed lane.

[2026-08-22T14:42:58Z · sase-s1.6--1] Verified combined sase-s1 tree (HEAD 104e02e contains fd1e42e97, b05d2d5bf, e52cc27d8, 0438e70e7, c718da911). Focused: workflow+ratchet+parser/skills 141 on 3.14; tox py312 84; LSP 0.29.13; directive/finalizer 28; visual idle caret regressions 2; confirm_dialog_neutral 6605 px split-badge only (no blurred-TextArea double caret); phase7-perf-check rust 146.09us vs python 4188.42us ceiling 193.44us; scratch release-please ratchet 0.29.9->0.29.13 uv lock idempotent. just check-full: 16 failed, 36003 passed, 12 skipped. In-scope leftover: stale contract_manifest missing test_ratchet_core_window_source_normalization.py (sase-s1.5); recurated to 54 entries (26.9s serial, 35 focused tests passed, just lint passed). Remaining 15 failures are sase-s2 plan-archive project resolution (PROPOSED FOLLOW-UP; already DISCOVERED ISSUE on sase-s2). just test-visual: 352 failed/431 passed/1 skipped; diagnosed caret class gone; remaining split-badge and family/footer/AXE chrome. Actions on f8a0dd8 (all five commits): build-core green, LSP 0.29.13 in test 3.14, lint green, perf-floors green; test 3.14 same 16 failures; visual-test split-badge+product chrome not caret; Publish sync-release-metadata green (diagnosed asttokens trailing-slash gone); Publish release job failed GitHub API rate limit. Did not re-run escalated full just check: manifest edit fires selection-tooling and remaining failures are the classified sase-s2 cluster. epic-symbols: none. Did not close parent sase-s1.

## Dependencies

- **Depends on:** [sase-s1.1](sase-s1.1.md) ✓ · ⧖ 2026-08-22
- **Depends on:** [sase-s1.2](sase-s1.2.md) ✓ · ⧖ 2026-08-22
- **Depends on:** [sase-s1.3](sase-s1.3.md) ✓ · ⧖ 2026-08-22
- **Depends on:** [sase-s1.4](sase-s1.4.md) ✓ · ⧖ 2026-08-22
- **Depends on:** [sase-s1.5](sase-s1.5.md) ✓ · ⧖ 2026-08-22

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5507cc0`](https://github.com/sase-org/sase/commit/5507cc069bbebbebaacb78021b65a551f64bc9a7) | feat: Reproduce every failed lane and run exhaustive verification (sase-s1.6) | [sase-s1.6](sase-s1.6.md) | 2026-08-22 11:21:10 EDT |
