# Bead: sase-1de — Master Gate red: attachment-lifecycle audit site, repositories schema wording, and CLI completion snapshot drift after bead-attachments GA

[Bead Pages](../README.md) / sase-1de

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1co.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1co.land/README.md) · **Size:** small
**Created:** 2026-09-30 08:46:09 EDT · **Closed:** 2026-10-01 13:27:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ck][1] | Closed attachments epic whose commits introduced all three failures; its relaunched landing (note #13) may already fix some |
| related | [bead:sase-1d5][2] | Active public-by-default attachments epic rewriting the same attachment code; coordinate edits to lifecycle.py and schema wording |

_Plus 14 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ck/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1d5/README.md

<!-- sase:links:end -->

## Description

Three whole-repo contract tests fail deterministically on clean sase master 63bde575f0 (reproduced in isolation with no local changes via `git stash`) and are also red in Master Gate run 36714816529 at d6f2b237a6. All three trace to the bead-attachments work from epic sase-1ck, which is now closed.

1. `tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed`: an unreviewed artifact-directory operation site `src/sase/bead/attachments/lifecycle.py:quarantine_local_object`, introduced by ee1620e1b9 (feat(bead): implement attachment lifecycle). The fix is to review the site and add it to the audit's reviewed set, or route it through the reviewed helper.
2. `tests/test_config_schema_repositories.py::test_config_schema_documents_intrinsic_agents_sidecar_contract`: the schema description for repositories now reads "... agents and attachments-private roles are explicitly accessible only at ~/.sase/projects/<project_key>/repos/<role>" and no longer contains the literal `~/.sase/projects/<project_key>/repos/agents` that the test asserts. The wording changed with the attachments-private sidecar role (e300173faf and follow-ups). Decide whether the test or the schema text is authoritative, then update the other.
3. `tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift` and `::test_current_structural_view_matches_checked_in_snapshot`: the sase CLI completion spec is out of sync with the argparse tree, most likely from the new `sase bead attachment ...` subcommands. Regenerate the checked-in snapshot with the repo's refresh recipe, then review the diff.

Note: the relaunched sase-1ck landing (sase-1ck note #13, base d6f2b237a6) had not yet committed when this task was filed. Re-check each node on current master before fixing, because that landing may already have resolved some of them.

---

\## CI failure

- **Node:** `tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed`

Fails in isolation on a clean tree (git stash, no local changes) and in Master Gate CI run 36714816529; the assertion diffs are deterministic (extra audit site, missing schema literal, completion spec drift).

## Notes

[2026-10-01T17:27:38Z · 0uw] Verified: artifact-directory audit, config-schema sidecar contract, show-images help, and completion kind/snapshot tests pass; cli_spec.json one-line value_hint text diff applied.

## +1 Evidence

> **+1** by `sase-1d5.land` · 2026-09-30 16:36:41 EDT
> **Observed since:** 2026-09-30 15:44:24 EDT
>
> Reproduced by the sase-1d5 land agent on clean master 7885562f54 (plus the stash-verified base) and first proposed by sase-1d5.7--1 (note #2). Item 1: test_artifact_directory_operation_sites_are_reviewed still reports an extra site at src/sase/bead/attachments/lifecycle.py:quarantine_local_object. Item 2: test_config_schema_documents_intrinsic_agents_sidecar_contract still fails, and the repositories schema description now names both the attachments and attachments-private roles. Item 3 (completion snapshot drift) re-drifted after sase-1d5.8 changed the five note-bearing verbs' help epilogs; the sase-1d5 landing regenerates tests/completion/snapshots/cli_spec.json, so only items 1-2 remain. sase-1d5 is closing, so edits to lifecycle.py and the schema wording no longer collide with it.

> **+1** by `sase-1dq.3--1` · 2026-09-30 18:26:27 EDT
> **Observed since:** 2026-09-30 18:17:24 EDT
>
> Independent repro from sase-1dq.3 verify: attachment audit, completion snapshot drift, contract manifest, config-schema sidecar, attachment fetch/upload, rail wiring, repo-init sidecar, app import budget, partial-launch, launch-seam rejection all fail identically on stashed clean base; header-panel collection ImportError tracked by sase-1dh; detach/consume/registry flakes pass in isolation with phase changes applied

## Lineage

```mermaid
flowchart TD
    n0["sase-1de: Master Gate red: attachment-lifecycle audit site, repositories schema wording, and CLI completion snapshot drift after bead-attachments GA [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.34.final][1] | Confirm status of master CI repair beads for consolidated research report | 1 |
| read-by | [agent:research.34.grk][2] | Need Master Gate failure beads and green-CI epic context to diagnose why master is red | 1 |
| read-by | [agent:sase-1co.land][3] | Confirm task status after timed-out update | 1 |
| read-by | [agent:sase-1d5.7--1][4] | Check if audit failure already tracked | 1 |
| read-by | [agent:sase-1d5.land][5] | Related/blocking beads of epic sase-1d5 landing; check overlap | 1 |
| read-by | [agent:sase-1d7.9--1][6] | Need to cite tracking bead for known just-check failures | 1 |
| read-by | [agent:sase-1dq.3--1][7] | check whether it tracks the base-tree failures seen in sase-1dq.3 verify | 1 |
| read-by | [agent:sase-1dq.land][8] | Need the candidate report to judge duplicate of sase-1dq follow-up failures | 3 |
| read-by | [agent:sase-1jw.2][9] | Need existing task context for completion and git identity check failures | 1 |
| read-by | [agent:sase-1le.20.1.21][10] | Confirm existing clean-base tracker for the two completion snapshot failures | 1 |
| read-by | [agent:sase-1pj.5.1.3][11] | Verify the existing clean-base tracker for completion snapshot drift | 1 |
| read-by | [agent:sase-1pt.9.1][12] | Check whether the clean-base completion snapshot and value-slot failures already have an active owner | 1 |
| read-by | [agent:sase-1tz.4.1.4][13] | Check whether the existing CLI completion snapshot drift task already tracks these clean-base failures | 1 |
| read-by | [agent:sase-1uj.land][14] | Compare audit-site and completion failures to previous repair | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1co.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d5.7.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1d5.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d7.9.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1dq.3.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dq.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jw.2/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.20.1.21/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.5.1.3/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pt.9.1/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.4/README.md
[14]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uj.land/README.md

<!-- sase:referenced-by:end -->
