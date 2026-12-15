# Bead: sase-y2 — Keep machine artifact-link mutations out of primary sidecar clones

[Bead Pages](../README.md) / sase-y2

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04n](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04n.md) · **Assignee:** `sase-y1.land`
**Created:** 2026-09-07 14:58:56 EDT
**Plan:** [202609/machine\_link\_mutations\_off\_primary.md](https://github.com/sase-org/sase--plans/blob/main/202609/machine_link_mutations_off_primary.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/machine_link_mutations_off_primary.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/machine_link_mutations_off_primary.md

<!-- sase:links:end -->

## Description

SASE background link maintenance never dirties or commits into the sidecar clones nested under a project's primary (human) workspace checkout: rename-repair deletions are committable, every background writer authorizes before mutating with an honest machine origin, machine writes land in hidden host-owned sidecar clones that push to the remote, the primary's clones converge via pull-based auto-sync only, and the currently stranded deletions are healed with a doctor guardrail against recurrence.

## Notes

[2026-09-08T12:15:40Z · sase-y3.land] STRAY DUPLICATE (found by the sase-y3 land agent): sase-y2 is a never-worked duplicate of sase-y3. All three of sase-y1, sase-y2, and sase-y3 were created by 04n from the same plan file plan:202609/machine_link_mutations_off_primary.md within 18 minutes on 2026-09-07; sase-y1 was canceled with 'I'm going to recreate this epic bead and its children', and the plan's bead_id: frontmatter points at sase-y3. sase-y2's four phases carry sase-y1.* assignees, have no notes, and no commit anywhere in the repo references sase-y2. Epic sase-y3 is the one that was implemented and is being landed. Recommended disposition, left to the owner because this bead is outside the sase-y3 land agent's assignment: sase bead close sase-y2 --force --reason 'stray duplicate of sase-y3 from a repeated plan-propose' --resolution superseded

[2026-09-13T11:10:43Z · r] DISCOVERED ISSUE: The hidden-clone artifact-link tests fail on every Master Gate run today with git 'Author identity unknown' (exit 128), because temporary/hidden clones commit without a test-owned identity and CI runners have no ~/.gitconfig (developer machines mask the non-hermeticity). Master Gate run 34752937763 (2026-09-13, HEAD a12a1abdf6) fails tests/sdd/test_artifact_link_publication_retry.py (3 nodes) and tests/sdd/test_artifact_link_hidden_clone_e2e.py::TestHiddenCloneWritesConvergeToPrimaryViaAutoSync::test_rename_repair_commits_in_the_hidden_clone_and_primary_fast_forwards; the seven completed Master Gate runs sampled today all fail with this class dominant, and closed phase sase-100.2's notes independently recorded the same class. Suggested shape: fixture-owned GIT_CONFIG_GLOBAL/GIT_CONFIG_SYSTEM plus author/committer env defaults for every test-created repo, with a HOME-redirected guard test. Full analysis: file:explicit:5abdb378c6bd4640277a27e9 (research:202609/test_feedback_speedup_decision.md).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-y2.1](sase-y2.1.md) | Make removed link indexes committable | ◐ in_progress | small | 2026-09-07 | 0 | 0 |
| [sase-y2.2](sase-y2.2.md) | Authorize before mutating, with honest machine origin | ◐ in_progress | medium | 2026-09-07 | 0 | 0 |
| [sase-y2.3](sase-y2.3.md) | Machine writes move to hidden host-owned sidecar clones | ◐ in_progress | large | 2026-09-07 | 0 | 0 |
| [sase-y2.4](sase-y2.4.md) | Heal stranded deletions and add a doctor guardrail | ◐ in_progress | small | 2026-09-07 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-y2: Keep machine artifact-link mutations out of primary sidecar clones [in_progress]"]
    n1["sase-y2.1: Make removed link indexes committable [in_progress]"]
    n2["sase-y2.2: Authorize before mutating, with honest machine origin [in_progress]"]
    n3["sase-y2.3: Machine writes move to hidden host-owned sidecar clones [in_progress]"]
    n4["sase-y2.4: Heal stranded deletions and add a doctor guardrail [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```
