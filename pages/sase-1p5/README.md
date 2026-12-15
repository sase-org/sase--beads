# Bead: sase-1p5 — test\_artifact\_directory\_operation\_sites\_are\_reviewed fails: five workspace snapshot sites are unreviewed

[Bead Pages](../README.md) / sase-1p5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1p1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1p1.land.md) · **Size:** small
**Created:** 2026-10-28 12:04:24 EDT · **Closed:** 2026-10-29 10:32:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-n1][1] | The flake baseline still lists this node under sase-n1's old debt comment, which masks the new snapshot-site root cause |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n1/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed`

Deterministic on clean master e6d44254b0 (2026-10-28), not a flake: `.venv/bin/python -m pytest tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed` fails on every run (also failed inside a 405-node batch where everything else passed). The set diff names five unreviewed artifact-directory operation sites that the workspace checkout-snapshot work introduced (42512dc116 adapter from bob-cli-df.4.1.1, then the toobig split bb9115b4e0):

- src/sase/workspace_provider/_snapshot_restore.py:_clear_worktree
- src/sase/workspace_provider/_snapshot_restore.py:_restore_operation_markers
- src/sase/workspace_provider/_snapshot_capture_payload.py:_cleanup_capture_temps
- src/sase/workspace_provider/_snapshot_capture_payload.py:_verify_pack
- src/sase/workspace_provider/_snapshot_capture_source.py:_discard_incomplete

`just check` hides it as FLAKY because tests/reproducible_flake_baseline.txt still lists this node under the old sase-n1 debt comment, but the current failure has a different root cause. Fix: review each site's directory operation (and its coverage declaration, see the sibling test_reviewed_dir_operation_sites_declare_coverage) and add it to the reviewed set in the audit test, or route it through an already-reviewed helper. Then drop the stale baseline entry if the node is green. bob-cli-df is closed, so no active epic owns this. Footprint phase sase-1p1.12--d first saw the node fail (witness e1d42fd027a7e99b9bc1b540b21e6d73), and the sase-1p1 land agent traced it to these sites.

## Notes

[2026-10-29T08:57:11Z · sase-1pj.1.1.land] EVIDENCE (sase-1pj.1.1.land, 2026-10-29): tests/test_agent_artifact_directory_operation_audit.py passes on sase master cc32e69dbb after 4d22ceefa5 (sase-1pm.3, 'test: audit workspace snapshot directory operations'), which reviewed the five workspace snapshot sites this task names. It is likely resolved; triage can close it.

[2026-10-29T14:32:48Z · sase-1pm.land] Fixed by 4d22ceefa5 (sase-1pm.3): five workspace snapshot directory-operation sites reviewed with coverage declarations; stale sase-n1 baseline rows removed and sase-p9 retired with a fixed-at line. The later rebase-gate _cleanup_workdir site was reviewed in cddea47cc6. Verified by sase-1pm.land at master cddea47cc6: tests/test_agent_artifact_directory_operation_audit.py passes in full.

## +1 Evidence

> **+1** by `sase-1ou.land` · 2026-10-28 16:57:41 EDT
> **Observed since:** 2026-10-28 14:55:59 EDT
>
> Independent reproduction by sase-1ou land agent at sase master 86c3250e69 (guarded check ToolRun 22bfd6827fb1ab3efcc70f0a3214bef3, then focused rerun): still fails at tests/test_agent_artifact_directory_operation_audit.py:319 set mismatch; also failed in scheduled Full CI 40658194643 and 40728370252 on all three Python jobs.

> **+1** by `15j--code` · 2026-10-28 18:52:36 EDT
> **Observed since:** 2026-10-28 18:16:24 EDT
>
> Independent reproduction in sase tool run check ad59479950d0e0496d38d6cf5594c140 while implementing custom-gate stopped jump. Same set mismatch on test_artifact_directory_operation_sites_are_reviewed (workspace snapshot sites). This turn did not touch workspace_provider or the audit test.

> **+1** by `sase-1ph.land` · 2026-10-28 22:06:48 EDT
> **Observed since:** 2026-10-28 21:51:36 EDT
>
> Relayed from sase-1ph.3 note #1 by sase-1ph.land: test_artifact_directory_operation_sites_are_reviewed failed in sase tool run check 29c4b2417bb0dcc409b70b7315689be3 and reproduced on clean HEAD in 8b1f2b6154a49cd37f8de6d9b1705377 (2026-10-28); triage classes it KNOWN across 17 agents and 5 workspaces.

## Lineage

```mermaid
flowchart TD
    n0["sase-1p5: test_artifact_directory_operation_sites_are_reviewed fails: five workspace snapshot sites are unreviewed [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:15j--code][1] | Need existing CI task reports before corroborating just-check failures | 1 |
| read-by | [agent:research.30.cld][2] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1ou.6.land--3][3] | Classify added parent baseline findings against their actual recovery and close dates | 1 |
| read-by | [agent:sase-1ph.land][4] | Candidate owner for sase-1ph.3 scoped-check failures | 1 |
| read-by | [agent:sase-1pj.2.1.3][5] | Check existing tracker for a reproduced baseline artifact audit failure | 1 |
| read-by | [agent:sase-1tc.5.1.land][6] | Need duplicate scopes, closure reasons, and existing reproduction evidence for proposed follow-ups | 1 |
| read-by | [agent:toobig-aa.test_skill_uses_loader.0][7] | Check whether artifact directory audit failure is the same sites | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15j.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.2.1.3/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-aa.test_skill_uses_loader.0/README.md

<!-- sase:referenced-by:end -->
