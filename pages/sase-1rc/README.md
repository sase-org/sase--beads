# Bead: sase-1rc — Worker publication row retired after 2 attempts: page lacks the run's own post-commit revision (bob-cli-h4.2)

[Bead Pages](../README.md) / sase-1rc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1r8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r8.land/README.md) · **Size:** large
**Created:** 2026-11-04 19:21:21 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nj][1] | Same refusal text, but sase-1nj's cause (pre-commit requested revision) was fixed by sase-1nv.3; this row requests the post-commit SHA |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nj/README.md

<!-- sase:links:end -->

## Description

Discovered by the sase-1r8 land agent on 2026-11-04 while re-checking live publication state for epic sase-1r8. The epic did not cause this: the row retired at 16:14 EST, while the installed sase still predated the epic's code. The reinstall was at 17:58 EST.

**Row** (athena, `~/.sase/projects/gh_bobs-org__bob-cli/agents-publication-outbox.json`):

- `global_agent` = `bbugyi200.athena.bob-cli-h4.2`, scope `revision`
- `primary_revision` = `029b426601d6ef840e33cc24e1472b3a985ef7fe`
- created 2026-11-04 16:08:06 EST; retired (`terminal`) at 16:14:17 after only 2 attempts
- `terminal_reason`: "agent publication for 'bbugyi200.athena.bob-cli-h4.2' not acknowledged: required page exists without the requested primary revision (page agents/bbugyi200.athena.bob-cli-h4.2/README.md, scope revision, revision 029b426601d6)"

**Why this is not sase-1nj.** sase-1nj (closed 2026-10-26) had the same refusal text, but its cause was worker rows that requested the *pre-commit* HEAD. That was fixed by sase-1nv.3, which names publications with the post-commit SHA. Here, the requested revision *is* the run's own post-commit SHA. The run's `done.json` (`artifacts/ace-run/202611/04/20261104150013`) records `meta_new_commit` = `029b426601d6…` (`create_commit`, committed 15:45:28 EST), plus four beads sdd commits. So the page was published, or re-published, without the run's real commit. Alternatively, the gate read a stale page and retired the row within 6 minutes, before a later publication could carry the revision.

**Investigate:**

- whether the published `agents/bbugyi200.athena.bob-cli-h4.2/README.md` now carries `029b426601d6`, which would mean premature retirement or a race;
- why the publication snapshot omitted the commit (for example, commits recorded in `done.json` after the snapshot was built);
- whether 2 attempts is the intended retirement budget for this refusal class.

Read the bob-cli agents sidecar only through `/sase_repo` or `sase artifact read`. Revive the row with `sase agent sync --retry-retired --retry-key bbugyi200.athena.bob-cli-h4.2@029b426601d6ef840e33cc24e1472b3a985ef7fe --retry-limit 1 -p bob-cli` only after the fix, and only through `/sase_gate`.

---

\## Bug

- **Location:** `src/sase/agents_sync publication acknowledgment (decide_publication_request_completion in sase-core agent_publication_recovery/complete.rs) for bob-cli row bbugyi200.athena.bob-cli-h4.2@029b426601d6`

On athena, read ~/.sase/projects/gh_bobs-org__bob-cli/agents-publication-outbox.json: the bob-cli-h4.2 item is terminal with attempts=2 and the 'required page exists without the requested primary revision' reason, while artifacts/ace-run/202611/04/20261104150013/done.json lists meta_new_commit 029b426601d6 as the run's create_commit.

The agent's real commit may never be linked from its published page, and the row is retired rather than retried; any worker hitting the same race silently loses publication of its revision.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rc: Worker publication row retired after 2 attempts: page lacks the run's own post-commit revision (bob-cli-h4.2) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.gem][1] | investigate publication bead sase-1rc | 1 |
| read-by | [agent:research.4a.mus][2] | research next-7 ranking: candidate detail | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md

<!-- sase:referenced-by:end -->
