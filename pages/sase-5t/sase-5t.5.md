# Bead: sase-5t.5 — Phase 5 — Migrate sase to the published package

[Bead Pages](../README.md) / [sase-5t](README.md) / sase-5t.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-5t.5`
**Created:** 2026-07-12 17:44:54 EDT · **Closed:** 2026-07-14 06:36:11 EDT
**Plan:** [202607/symvision\_extraction\_1.md](https://github.com/sase-org/sase--plans/blob/main/202607/symvision_extraction_1.md)

## Description

Work in the sase repo/workspace and run just install first. Replace the vendored pyvision integration with symvision>=0.1.0,<0.2.0, rename pragmas and live references, update tests/config/docs, and verify just symvision plus just check. Memory files, AGENTS.md, and provider shims require explicit user permission in this phase agent's own conversation; otherwise leave them untouched and flag the follow-up.

## Notes

[2026-07-13T11:03:03Z · bryanbugyi34@gmail.com] Registry verification and the consumer migration were previously performed from ephemeral workspace state, so the earlier closure did not prove a landed SASE change. Recovery baseline on 2026-07-13 confirms the consumer migration is durably reachable from origin/master as commit 039204fe2.

Recovery implementation completed in the current workspace with user-authorized protected-memory edits: memory/pyvision.md was replaced by memory/symvision.md; root and tools agent instructions, generated memory index, and provider shims were refreshed through sase memory init --no-commit; the public symvision recipe now delegates to _lint-symvision; regression coverage prevents restoration of _lint-pyvision or tools/pyvision-*.

Verification: just install resolved symvision==0.1.0 from the registry; just symvision passed; focused Justfile/CI tests passed (14 passed); sase memory init --check passed and provider shims match their AGENTS.md sources; the live-surface audit has no pyvision references outside intentional negative regression assertions; just test passed (16,787 passed, 7 skipped). just check passed Python/Markdown formatting and all lint stages (keep-sorted, ruff, mypy, pyscripts, symvision, toobig), then stopped at SASE validation only because the pre-existing plans companion needs generated SDD README/map refresh; memory init and sdd validate themselves are current/passing, and no recovery change touches SDD state.

Keep Phase 5 and epic sase-5t open until these uncommitted recovery edits have a durable SASE commit and ChangeSpec/PR reachable from origin/master.

[2026-07-30T21:48:04Z · bryanbugyi34@gmail.com] [2026-07-12T22:26:40Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Migration implemented in the sase workspace: added symvision>=0.1.0,<0.2.0 dev dependency; replaced pyvision Justfile recipes/stages with the published symvision CLI; renamed live source pragmas/comments and non-protected docs/config references; updated recipe/CI tests; deleted tools/pyvision-260708. Protected memory/*.md, AGENTS.md, and provider shims were intentionally untouched because this conversation did not grant explicit permission. Verification against GitHub tag v0.1.0 (e865044): just symvision clean; focused tests 12 passed; full just test 16742 passed, 7 skipped; just check passed formatting and every lint stage including symvision, then stopped at a pre-existing init-memory freshness failure reproduced on clean origin/master. BLOCKED: just install cannot resolve symvision from PyPI because sase-5t.4 publishing failed invalid-publisher; Bryan must register the trusted publisher and rerun the publish job, then this phase must rerun registry-based just install and just check before closing.

[2026-07-30T21:48:13Z · bryanbugyi34@gmail.com] [2026-07-12T22:43:01Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Migration is implemented and rebased as commit 39451d036. Added symvision>=0.1.0,<0.2.0; replaced vendored pyvision recipes/stages with symvision; preserved the upstream sase-5u(get_max_running_agents) epic allowance in both private and public recipes; renamed live pragmas/comments and non-protected docs/config references; updated tests; deleted tools/pyvision-260708. Protected memory/*.md, AGENTS.md, and provider shims remain untouched because this conversation did not explicitly authorize those files. Verification: exact v0.1.0 GitHub tag e865044 installs and reports 0.1.0; just symvision passes; focused tests 12 passed; formatting and all lint stages in just check pass. Full just test: 16755 passed, 7 skipped, with one unrelated pre-existing runner-slot/Rust binding failure in tests/test_core_agent_scan_options.py. just check stops at the pre-existing init-memory freshness failure. BLOCKED: PyPI JSON returns 404 and registry-based just install remains unsatisfiable because phase sase-5t.4 is still in_progress after invalid-publisher. Register the PyPI trusted publisher and complete sase-5t.4, then rerun registry-based just install and just check before closing this bead.

[2026-07-30T21:48:21Z · bryanbugyi34@gmail.com] [2026-07-12T23:00:04Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Registry-based migration verification completed in the sase workspace: 'just install' resolved 98 packages with --no-sources and installed the project successfully, including symvision>=0.1.0,<0.2.0 from the registry; 'just symvision' passed cleanly against src/sase with the preserved sase-5u(get_max_running_agents) allowance. 'just check' passed all formatting and lint gates, then stopped only at the known pre-existing init-memory freshness gate for memory/README.md and provider shims; those edits are explicitly out of scope. Running the test gate separately passed 16,756 tests with 7 skipped.

[2026-07-30T21:48:29Z · bryanbugyi34@gmail.com] [2026-07-13T10:53:55Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Registry verification and the consumer migration were previously performed from ephemeral workspace state, so the earlier closure did not prove a landed SASE change. Recovery baseline on 2026-07-13 confirms the consumer migration is now durably reachable from origin/master as commit 039204fe2. Phase reopened to complete the explicitly authorized memory/pyvision.md -> memory/symvision.md migration, regenerate protected instructions through the sanctioned workflow, and record verification. Do not close until all recovery changes are durably landed.

## Dependencies

- **Depends on:** [sase-5t.4](sase-5t.4.md) ✓ · ⧖ 2026-07-12
- **Blocks:** [sase-5t.6](sase-5t.6.md) ✓ · ⧖ 2026-07-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.7e](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.7e.md) | [sase-5t.5](sase-5t.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`039204f`](https://github.com/sase-org/sase/commit/039204fe2e8d62d685f1e7d089ba077989ed128a) | feat: Migrate from pyvision to symvision (sase-5t.5) | [sase-5t.5](sase-5t.5.md) | 2026-07-13 06:50:19 EDT |
| sase | [`3d5fe9c`](https://github.com/sase-org/sase/commit/3d5fe9c50a8e3d68f04bf1a5a033247e65f79c0a) | fix: complete Symvision migration recovery (sase-5t.5) | [sase-5t.5](sase-5t.5.md) | 2026-07-13 07:04:43 EDT |
