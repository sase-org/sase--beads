# Bead: sase-b8.8 — Documentation refresh

[Bead Pages](../README.md) / [sase-b8](README.md) / sase-b8.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-b8.8` · **Size:** small
**Created:** 2026-07-30 10:32:59 EDT · **Closed:** 2026-07-30 12:10:17 EDT
**Plan:** [202607/family\_scoped\_agent\_provenance.md](https://github.com/sase-org/sase--plans/blob/main/202607/family_scoped_agent_provenance.md)

## Description

docs: update the commit-workflow, agents-sidecar, and SDD docs to describe lane-scoped provenance and the family page as the durable home of a family's commits.

## Notes

[2026-07-30T16:22:45Z · sase-b8.8] Docs refresh for lane-scoped provenance. Updated docs/commit_workflows.md (SASE_AGENT=<user>.<machine>.<lane>, family member tagged as its family, solo unchanged, family-page destination with no member anchor, all fallback paths emit the lane label; new legacy-tag back-compat paragraph). docs/agents_sidecar.md: split member-<role> anchors (index/neighbor run links) from commit footers (lane links); documented the family page as the durable home of a family's commits (container commits unioned with member rows, '—' role, sha dedupe with member winning); scoped synthesized commit-only runs to solo lanes with family lanes routed through the container plus diagnostics; documented lane-granular import commit evidence with legacy member-name matching still accepted. docs/sdd.md: association sections re-derived at lane granularity, one row per lane, link preference member -> footer destination -> unlinked, bead rows/commit counts follow. Added 'Lanes, families, and commit provenance' to docs/agent_families.md. Verified claims against src/sase/agent_lanes.py, agents_sync/links.py, inventory.py (_historical_associations/_add_commit_only_runs/lane_commits), v2_import_history.py, rendering_family_page.py. just fmt + just check: fmt/lint (ruff, mypy, keep-sorted, symvision, changelog, toobig) all pass; just test: 24359 passed, 1 pre-existing parallel-run flake (tests/fakey/test_retry_pipeline_e2e.py::test_kill_during_retry_wait_stops_before_another_subprocess) that passes in isolation. Pre-existing 'init skills --check' and 'plan links validate' failures are unrelated to this docs-only change. No memory files touched.

## Dependencies

- **Depends on:** [sase-b8.2](sase-b8.2.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-b8.4](sase-b8.4.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-b8.5](sase-b8.5.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-b8.6](sase-b8.6.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-b8.7](sase-b8.7.md) ✓ · ⧖ 2026-07-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-b8.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.8/README.md) | [sase-b8.8](sase-b8.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b030a3b`](https://github.com/sase-org/sase/commit/b030a3b91085af677d76799b1d112185e6a5b692) | docs: describe lane-scoped commit provenance | [sase-b8.8](sase-b8.8.md) | 2026-07-30 12:24:46 EDT |
