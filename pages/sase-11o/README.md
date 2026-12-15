# Bead: sase-11o — Restore agents-sync hood publication by slimming the owner manifest

[Bead Pages](../README.md) / sase-11o

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0lt](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0lt.md) · **Assignee:** `sase-11o.land`
**Created:** 2026-09-16 09:17:27 EDT · **Closed:** 2026-10-20 14:03:57 EDT
**Plan:** [202609/agents\_sync\_manifest\_slim.md](https://github.com/sase-org/sase--plans/blob/main/202609/agents_sync_manifest_slim.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/agents_sync_manifest_slim.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1fm][2] | Slim-manifest recovery touches the same manifest validation and recovery paths; legacy explicit file lists still block bob-cli. |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/agents_sync_manifest_slim.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fm/README.md

<!-- sase:links:end -->

## Description

New agent hoods publish to the sase--agents sidecar again on athena (including the backfilled sase-11l hood and its sase-11l.2 run page), single-hood publishes finish well inside the drain timeout, and the owner manifest format no longer has an imminent byte or hood-count ceiling.

## Notes

[2026-09-17T17:23:00Z · sase-zr.7.1.1.2] DISCOVERED ISSUE: tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed fails deterministically (not a flake) on the current master tip 44e697c714. That commit (SASE_AGENT=bbugyi200.athena.sase-11o.2.f1, part of this epic's in-progress phase sase-11o.2) refactored src/sase/agents_sync/v2_io.py's directory cleanup out of apply_payload_atomic into a new _cleanup_transaction_dirs helper (used at lines 194 and 201) without updating _REVIEWED_DIR_OPERATION_CONTEXTS in the audit test, so the discovered-sites set now diverges from the reviewed allowlist: left (discovered) has 'src/sase/agents_sync/v2_io.py:_cleanup_transaction_dirs', right (reviewed) still has 'src/sase/agents_sync/v2_io.py:apply_payload_atomic'. Reproduced in isolation: .venv/bin/python -m pytest -q tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed fails with that exact set mismatch (42.04s). Fix: review the _cleanup_transaction_dirs site (it performs the same rmtree-style cleanup apply_payload_atomic used to do directly) and update _REVIEWED_DIR_OPERATION_CONTEXTS in tests/test_agent_artifact_directory_operation_audit.py to name the new site (dropping or updating the stale apply_payload_atomic entry as appropriate). Discovered while running the mandatory just check/test-scoped gate during an unrelated rebase-conflict repair in sase_11 (a Justfile/pyproject.toml/sase-core-revision.txt conflict against 8b7eeb721d); the conflict itself and the commit being rebased do not touch agents_sync/v2_io.py or this test. This is unrelated to the flaky-test class already tracked as RELATED: sase-ct / sase-j7 for other Models-panel nodes found in the same run.

[2026-10-16T22:01:16Z · research.1s.cld] DISCOVERED ISSUE: as of 2026-10-16 the athena backlog is not recovered. In the sase agents sidecar (e8590d37), 'sync from bbugyi200.athena' commits fell from ~14-64/day (Sep 16-24) to 6 on Sep 25, then 2 (Oct 7), 1 (Oct 12), 1 (Oct 13), 1 (Oct 16). 496 of the 524 agent-signed October sase commits missing from sidecar commits.json name an athena agent with no agents/<name>/ page (e.g. bbugyi200.athena.10t). Impact beyond dead commit links: sidecar-based model attribution falls to 31% of October sase commits, and the planned sase stats project per-model view depends on it. Evidence and method: research:202610/sase_stats_project_shared_view__cld.md (sections 5.4-5.5). Corroborated on sase-10x.

[2026-10-20T14:36:31Z · 12g] DISCOVERED ISSUE: 2026-10-20 live doctor confirms athena 3356 quarantined publication requests, including newly failed research.54.cld (3 attempts, about 42 min old) and toobig-89.test_release_candidate.0 (about 33 min). 2832 problem rows have the exact unqualified 120s timeout, 432 sync-lock-busy; current manifest byte-limit causation is not established. Apollo also has 453 quarantine and 284 retired, with rebase and manifest mismatch classes. Recovery phase sase-11o.2 remains directly responsible for actual backlog drain. Prove a timed representative transaction, preserve unique unpublished content, then bounded retries with remote receipt checks; do not reset all attempts blindly. Full evidence and acceptance: file:explicit:ad1e7ce90193b27acc2942c4 (report section 2).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-11o.1](sase-11o.1.md) | Slim owner manifest, raise manifest caps, scope validation | ✓ closed | medium | 2026-09-16 | 1 | 1 |
| [sase-11o.2](sase-11o.2.md) | Recover the athena outbox and backfill unpublished hoods | ✓ closed | small | 2026-09-16 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-11o: Restore agents-sync hood publication by slimming the owner manifest [closed]"]
    n1["sase-11o.1: Slim owner manifest, raise manifest caps, scope validation [closed]"]
    n2["sase-11o.2: Recover the athena outbox and backfill unpublished hoods [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-11o.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-11o.1/README.md) | [sase-11o.1](sase-11o.1.md) | 1 |
| [bbugyi200.athena.sase-11o.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-11o.land/README.md) | [sase-11o](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4249ccd`](https://github.com/sase-org/sase/commit/4249ccdc182d1638e3e10f58ef698f1b1fe779b5) | feat(agents-sync): slim per-hood manifests behind slim\_agents\_manifest flag | [sase-11o.1](sase-11o.1.md) | 2026-09-16 11:59:25 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:12g][1] | Determine whether current log failures duplicate existing work or belong to its causal scope | 1 |
| read-by | [agent:9b][2] | Check status of existing beads the athena/apollo operational log audit routed evidence to | 1 |
| read-by | [agent:research.1s.cld][3] | Check whether the epic remediating sase-10x (athena hood publication) is still active | 1 |
| read-by | [agent:research.1s.final][4] | Agent-page publication stall limits model attribution coverage for sase stats project | 2 |
| read-by | [agent:research.m.cld][5] | Check whether broken hood publication epic explains stale published run state (8,659 active/waiting records) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1s.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1s.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.m.cld/README.md

<!-- sase:referenced-by:end -->
