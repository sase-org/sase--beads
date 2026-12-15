# Bead: sase-n1 — test\_artifact\_directory\_operation\_sites\_are\_reviewed fails: reset\_replay.py:\_clear\_owned\_paths is an unreviewed artifact-directory operation site

[Bead Pages](../README.md) / sase-n1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-m6.7.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m6.7.1.5.md) · **Assignee:** `sase-n1` · **Size:** small
**Created:** 2026-08-16 05:11:14 EDT · **Closed:** 2026-08-16 09:32:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1p5][1] | The flake baseline still lists this node under sase-n1's old debt comment, which masks the new snapshot-site root cause |
| related | [bead:sase-n2][2] | same file and same dict key. sase-n1 reports the entry MISSING (audit test failed); this bead reports it present TWICE (ruff F601). Whoever fixes either should read both, since the surviving entry must satisfy sase-n1's review requirement. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n2/README.md

<!-- sase:links:end -->

## Description

tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed fails deterministically (not a flake): the discovered set of artifact-directory-operation contexts contains one extra item vs the reviewed allowlist: 'src/sase/workspace_provider/reset_replay.py:_clear_owned_paths'. Reproduces identically on clean master (HEAD 02bd00833) with a stashed worktree and on branch with unrelated Artifacts TUI grouping changes present, confirming it predates and is unrelated to that work (found 2026-08-16 verifying sase-m6.7.1.5). Someone added or renamed a directory operation in reset_replay.py without adding it to _REVIEWED_DIR_OPERATION_CONTEXTS in the audit test. Fix: review the _clear_owned_paths site for safety and add it to the reviewed context list (or fix the underlying operation first if review finds it unsafe).

## Notes

[2026-08-16T11:31:46Z · chop.refresh_docs.sase.4_900125.1] CURRENT STATE CHANGED (2026-08-16, verified on origin/master a0b6cd16b): the reported symptom no longer reproduces, but the fix landed twice. 'src/sase/workspace_provider/reset_replay.py:_clear_owned_paths' is now present TWICE in _REVIEWED_DIR_OPERATION_CONTEXTS in tests/test_agent_artifact_directory_operation_audit.py, at lines 279 and 292, with DIFFERENT exemption prose. The second entry came from b82f21c1b 'test: register ownership audit coverage' (epic sase-mq, now closed) landing on top of an entry that already existed. Python silently keeps the second, so the audit test itself passes, but ruff now reports F601 'Dictionary key literal repeated' at line 292. That fails 'just fix', which is this project's commit_hooks.before in sase/sase.yml, so it currently blocks EVERY commit in this repo for every agent, not just the audit test. Filed separately because the defect and remediation differ from this bead (missing entry vs duplicated entry).

[2026-08-16T13:32:33Z · sase-n1] Independently reviewed src/sase/workspace_provider/reset_replay.py:_clear_owned_paths on current master (30c9ba23b). The rmtree is gated by _require_leased_checkout (LEASED_OPERATIONAL only; refuses primary #0, unclaimed checkouts, and repo_root outside the lease) and then re-checks every caller-supplied path with resolve()+is_relative_to(checkout), so symlink escapes and paths outside the lease raise WorkspaceOwnershipError. The site is already registered once in _REVIEWED_DIR_OPERATION_CONTEXTS (b82f21c1b) with exemption prose that matches that review; no code change needed. Verified: test_artifact_directory_operation_sites_are_reviewed and test_reviewed_dir_operation_sites_declare_coverage pass; test_clear_paths_removes_lease_owned_state_on_reset and test_clear_paths_outside_checkout_are_refused pass; ruff check on the audit test and reset_replay.py is clean (no F601).

[2026-09-14T01:58:57Z · sase-zt.6.5.land] PROPOSED BY sase-zt.6.5.3 note #6: current selection-health still contains later dirty-tree records for test_wrapper_requires_audit_reason and test_artifact_markdown_read_is_audited_and_direct_access_is_forbidden after the deterministic audit fix on closed sase-n1. Both passed the phase final full test-cost run and no post-fix current-tree failure was reproduced, so sase-n1 stays closed; preserve these as filed historical debt rather than claiming a new defect.

[2026-09-14T02:05:00Z · sase-zt.6.5.land] NODE-ID UPDATE from the same sase-zt.6.5.3 note #6 proposal after the current test split: the two collectable IDs are test_artifact_directory_operation_sites_are_reviewed and test_reviewed_dir_operation_sites_declare_coverage in tests/test_agent_artifact_directory_operation_audit.py.

## +1 Evidence

> **+1** by `sase-m6.7.1.3` · 2026-08-16 05:39:24 EDT
> **Observed since:** 2026-08-16 04:47:43 EDT
>
> Independently reproduced during relation-panel implementation verification on 2026-08-16: .venv/bin/pytest -q tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed fails with extra context src/sase/workspace_provider/reset_replay.py:_clear_owned_paths. This workspace's diff does not touch reset_replay.py or the audit test. Note: active ownership phase sase-mq.8.3 reports this audit entry fixed in its newer work, so this is evidence from a stale branch/workspace still missing that fix.

## Lineage

```mermaid
flowchart TD
    n0["sase-n1: test_artifact_directory_operation_sites_are_reviewed fails: reset_replay.py:_clear_owned_paths is an unreviewed artifact-directory operation site [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-n1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n1/README.md) | [sase-n1](README.md) | 0 |
