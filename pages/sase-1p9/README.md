# Bead: sase-1p9 — A workspace whose launch preparation refused on nested preservation stays assignable, so every later launch there fails in seconds

[Bead Pages](../README.md) / sase-1p9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.159](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.159.md) · **Size:** large
**Created:** 2026-10-28 12:37:41 EDT · **Closed:** 2026-10-29 19:06:12 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16e][1] | Epic sase-16e.3 made setup failures release (not hold) the workspace; this cascade is the missing refusal memory on top of that release |
| related | [bead:sase-1qv][2] | Closed on the sase-1pn closeout's unlanded claim that quarantine policy moved to Rust |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16e/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qv/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/axe/runner_workspace_protection.py:prepare_launch_workspace_repos; src/sase/axe/run_agent_runner_launch.py:_is_workspace_preparation_failure`

Observed 2026-10-28 in project gh_bobs-org__bob-cli. A nested clone at
`<workspace>/sase/repos/external/projects/sase` held a 13-line uncommitted diff left by
`bob-cli-df.land--code`. Launch-time nested preservation
(`prepare_launch_workspace_repos` -> `preserve_nested_repositories`) refused with a
`PreservationError` (the verified-snapshot 64 MiB cap; the root cause is tracked
separately by the thin-snapshot plan). That raises `WorkspacePreparationError(step="sidecar-protection",
reclone_eligible=False)`. The runner releases the workspace as a final setup failure
(`_is_workspace_preparation_failure` in `src/sase/axe/run_agent_runner_launch.py`). The
next launch is then assigned the same workspace and fails the same way about 5 s after
admission:

- bob-cli_11: `gh_bobs-org__bob-cli_ace-run-261028_071347`, `..._091526`, `..._091809`
- bob-cli_10: bob-cli-dp.1 (`261028_112530`), bob-cli-do.4 (`261028_104757`)

Repro: in a numbered workspace, leave a dirty nested repo that `snapshot_git_repo`
refuses (for example, monkeypatch `SNAPSHOT_MAX_BYTES` to a few bytes). Launch two agents
in sequence. Both fail in preparation, and nothing records the refusal or steers the
second launch to another workspace.


One unpreservable leftover poisons a workspace slot for every later agent until a human
cleans it up. Each victim burns its queue wait (bob-cli-do.4 waited 53 min) and its bead
claim, and surfaces as an unrelated-looking FAILED agent. Fail-closed preservation is
correct. What is missing is remembering the refusal: skip or quarantine that workspace
for new launches, and raise one actionable notification naming the nested repo and its
dirty paths, instead of failing agent after agent.

## Notes

[2026-10-29T23:06:12Z · sase-1pn.land] Implemented quarantine lifecycle policy through the Rust workspace_slot_refusal_policy binding while keeping filesystem, lock, and notification work in Python. Focused verification passed: 88 Python tests across slot refusal, allocator, maintenance, and nested preservation; Rust allocator skip tests passed (3); core refusal policy and Python binding unit tests passed. Primary wrapped check passed as ToolRun 95cc2429d044090509d7d137619d9c36.

## Lineage

```mermaid
flowchart TD
    n0["sase-1p9: A workspace whose launch preparation refused on nested preservation stays assignable, so every later launch there fails in seconds [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1pn.2][2] | Need remaining notes and correction details of sase-1p9 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pn.2/README.md

<!-- sase:referenced-by:end -->
