# Bead: sase-s3 — Recover 0ak and make plan/finalizer provenance truthful

[Bead Pages](../README.md) / sase-s3

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0av](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0av.md) · **Assignee:** `sase-s3.land`
**Created:** 2026-08-22 09:57:32 EDT · **Closed:** 2026-08-22 13:22:50 EDT
**Plan:** [202608/0ak\_failure\_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202608/0ak_failure_recovery.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/0ak_failure_recovery.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/0ak_failure_recovery.md

<!-- sase:links:end -->

## Description

The approved monitor-kill lifecycle is complete on a released Rust core, commit finalization recognizes its own reconciliation commits, and every family surface shows the latest authoritative plan.

## Notes

[2026-08-22T16:51:58Z · 0b4] Implemented the approved 0.31.0 integration: sase-core changelog 0.31.0 now describes a metadata/version follow-up with unchanged runtime from 0.30.0 (0.30.0 still records schema-4 agent-cleanup). tools/ratchet_core_window applied sase-core-rs>=0.31.0,<0.32.0 and refreshed uv.lock with no unrelated package churn. Installed binding reports package 0.31.0 / wire schema 4 and plan_agent_cleanup is the Rust built-in. sase-core just check passed; focused planner/wire/PyO3/parity tests passed (41+10+2). SASE focused facade/python/targets/execution/persist/named-kill/TUI live-monitor-kill/stop-action/owner-cleanup tests: 97 passed. tools/ratchet_core_window --check is clean; tools/probe_core_floor --json is ok. just check lint gates passed then test-scoped escalated (packaging-config, core-identity-changed, contract-set-only). Handing exhaustive just check-full to a monitor before closeout.

[2026-08-22T17:22:50Z · 0b4--1] Verified schema-4 0.31.0 land: installed sase-core-rs 0.31.0, agent_cleanup_wire_schema_version()=4, plan_agent_cleanup is the Rust builtin. sase-core CHANGELOG 0.31.0 now describes a metadata/crate-version follow-up with unchanged runtime from 0.30.0; 0.30.0 still records schema-4 agent-cleanup. Window is sase-core-rs>=0.31.0,<0.32.0 (pyproject.toml + uv.lock via tools/ratchet_core_window; no unrelated lock churn). ratchet --check clean; probe_core_floor ok.

just check-full (monitor sv3pqqtqxf2e): lint gates passed; just test-cost (full pytest cost lane) passed; flake-baseline (selection-health --fail-on-new-flake) failed on 6 historical durable-store nodes, none caused by this 0.31.0 window and none failed in this run's test-cost lane. Tree is landable.

Follow-up triage:
- sase-lk (sase-s3.2): already READY; not among this gate's 6; no independent reproduction this run; no +1.
- Missing .venv/bin/sase-xprompt-lsp (sase-s3.3/sase-s3.4): local workspace rebuild artifact, later recovered; not a product defect.
- Plan-approval archive "no project could be resolved" (sase-s3.3): already fixed independently by eae9cf76b; not remaining sase-s3 work.
- Stale tests/contract_manifest.txt (sase-s3.3/sase-s3.4): recovered after fast-forward; historical closed sase-iv/sase-is. Gate also named test_contract_set_manifest_entry_budget_has_no_hidden_headroom; sase-iu is already READY for that historical class; this run's test-cost passed so no live mismatch; no +1.
- Gate also named sase-rv's skills-inventory node (already READY); this run did not fail it; no +1.
- Four other historical names (directive-completion candidates/interactions, metric_def_count, ace/lsp directive-name parity) were not independently reproduced on this tree and were not filed.

Epic symbols: none. Parent plan 202608/0ak_failure_recovery.md frontmatter status set to done.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-s3.1](sase-s3.1.md) | Recover and publish the Rust monitor-cleanup contract | ✓ closed | medium | 2026-08-22 | 1 | 2 |
| [sase-s3.2](sase-s3.2.md) | Bind the committed Python cleanup path to the released core | ✓ closed | medium | 2026-08-22 | 1 | 1 |
| [sase-s3.3](sase-s3.3.md) | Preserve auto-commit proof across finalizer reconciliation | ✓ closed | small | 2026-08-22 | 1 | 1 |
| [sase-s3.4](sase-s3.4.md) | Prefer the latest authoritative family plan everywhere | ✓ closed | small | 2026-08-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-s3: Recover 0ak and make plan/finalizer provenance truthful [closed]"]
    n1["sase-s3.1: Recover and publish the Rust monitor-cleanup contract [closed]"]
    n2["sase-s3.2: Bind the committed Python cleanup path to the released core [closed]"]
    n3["sase-s3.3: Preserve auto-commit proof across finalizer reconciliation [closed]"]
    n4["sase-s3.4: Prefer the latest authoritative family plan everywhere [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-s3.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s3.1/README.md) | [sase-s3.1](sase-s3.1.md) | 2 |
| [bbugyi200.athena.sase-s3.2](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-s3.2.md) | [sase-s3.2](sase-s3.2.md) | 1 |
| [bbugyi200.athena.sase-s3.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s3.3/README.md) | [sase-s3.3](sase-s3.3.md) | 1 |
| [bbugyi200.athena.sase-s3.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s3.4/README.md) | [sase-s3.4](sase-s3.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@c7447f0`](https://github.com/sase-org/sase-core/commit/c7447f03d3094fbbaf9b67973f04baf76662bd63) | feat(agent-cleanup)!: add monitor cleanup side effects | [sase-s3.1](sase-s3.1.md) | 2026-08-22 10:10:31 EDT |
| sase | [`e674ffc`](https://github.com/sase-org/sase/commit/e674ffc6f2cbced56e60088eaf51c1a08619999c) | fix(ace): prefer latest family plan previews | [sase-s3.4](sase-s3.4.md) | 2026-08-22 10:41:23 EDT |
| sase | [`cf72b00`](https://github.com/sase-org/sase/commit/cf72b00d1885113147072a501473d3ab0eb3829d) | fix(finalizers): prove auto-commits with pre-reconciliation ledger | [sase-s3.3](sase-s3.3.md) | 2026-08-22 10:54:26 EDT |
| sase-core | [`sase-core@7e1d09b`](https://github.com/sase-org/sase-core/commit/7e1d09b4f68c34324ba5cf7b6100ead7cf2cc8ff) | feat(agent-cleanup)!: add monitor cleanup side effects | [sase-s3.1](sase-s3.1.md) | 2026-08-22 10:55:50 EDT |
| sase | [`959d559`](https://github.com/sase-org/sase/commit/959d55926de21dc2106a65d943fb3e8e268d1f3b) | feat: raise sase-core-rs floor to 0.30.0 | [sase-s3.2](sase-s3.2.md) | 2026-08-22 12:03:33 EDT |
