# Bead: sase-tn — Restore \`feature\` as an agent-creatable task type in every project

[Bead Pages](../README.md) / sase-tn

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0dk](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0dk.md) · **Assignee:** `sase-tn.land`
**Created:** 2026-08-25 12:36:21 EDT · **Closed:** 2026-08-25 13:21:13 EDT
**Plan:** [202608/feature\_task\_type\_default.md](https://github.com/sase-org/sase--plans/blob/main/202608/feature_task_type_default.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/feature_task_type_default.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-tq][2] | Epic sase-tn's phase-2 create_refusal change is the direct cause of this snapshot drift; its plan's D4 deliberately deferred the regeneration to after the epic landed. |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/feature_task_type_default.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tq/README.md

<!-- sase:links:end -->

## Description

The builtin `feature` task type is agent-creatable everywhere by default: no machine-global `bead.task_types` entry suppresses it, the `sase` project no longer carries a re-enable override, and the shipped `create_refusal` copy no longer names one machine's policy.

## Notes

[2026-08-25T17:21:13Z · sase-tn.land] VERIFIED (step 1 — both phases, against source and commits, not reports):

sase-tn.1 (chezmoi, no commit in this repo): the top-level `bead:` block is gone from
`home/dot_config/sase/sase.yml` in the chezmoi source, `grep -rn builtin@feature` over the
whole chezmoi repo returns nothing, and the deployed `~/.config/sase/sase.yml` matches the
source — so chezmoi's `commit_hooks.after` redeploy really did fire. chezmoi's worktree is
clean.

sase-tn.2 (5ca05f6a5): the diff is exactly the four planned paths. `_feature_spec()` carries
the D2 copy verbatim; `sase/sase.yml`'s `bead.task_types` list now starts at `flag` with the
`use: builtin@feature` entry and its two comment lines deleted; `tests/task_types/test_builtin.py`
gained the banned-substring loop and the PROPOSED FOLLOW-UP assertion; `sase/task_types.json`
changed only inside the `feature` object (source project->builtin, package project->sase,
digest 9445f917->c461e1e8, new create_refusal), with agent_creatable already true.

Live behavior confirms both phases composed: `sase bead task-type show feature --json` reports
agent_creatable true and provenance.source builtin/package sase; `sase bead task-type list -a`
shows feature agent-creatable while flag and github stay uncreatable; the `Feature` row and the
`sase/memory/task_types/feature.md` strand are present. `sase validate` passes all seven checks
including `init memory --check`, and `tests/task_types/` is 43 passed. Grepping the repo for
`machine-global`, `feature bead only`, `only in SASE`, and `builtin@feature` finds no stale
policy text outside the test's own banned-substring list. Neither child bead nor the epic
carried any PROPOSED FOLLOW-UP note.

INTEGRATED (step 2): the epic's commit is HEAD and equals origin/master, so nothing landed
after it. The one commit that landed inside the epic's window — 50d9c3bc2 (12:57), which trimmed
the generated agent instruction files and reworked src/sase/main/init_memory/ rendering — sits
directly under 5ca05f6a5 and does not conflict: `sase memory init --check --diff` plans no
changes at all, so the epic's regenerated snapshot is consistent with the new renderers. No
other code in the repo duplicated or contradicted what this epic added.

FOLLOW-UP: filed sase-tq (task(memory), small, ready, linked related->sase-tn). actstat and
bob-cli each ran `sase init memory` at 13:02, one minute after 5ca05f6a5, using an installed
`sase` that had phase 1 but not phase 2. Both therefore committed a half-updated `feature`
snapshot: agent_creatable/source/package correct, but digest still 9445f917 and create_refusal
still the retired copy that names one machine's config layer. The epic plan's D4 deferred this
regeneration out of every phase on purpose, and running it rewrites files under `sase/memory/`
in two other projects, which needs the project owner's go-ahead rather than a plan's
authorization — so it is recorded rather than done here. `sase validate` in each repo reports
the drift and names the fix, so nothing fails silently. Nothing else was proposed and nothing
was declined.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-tn.1](sase-tn.1.md) | Drop the machine-global \`feature\` disable from chezmoi | ✓ closed | small | 2026-08-25 | 0 | 0 |
| [sase-tn.2](sase-tn.2.md) | Neutralize the builtin refusal copy and retire the sase re-enable override | ✓ closed | small | 2026-08-25 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-tn: Restore `feature` as an agent-creatable task type in every project [closed]"]
    n1["sase-tn.1: Drop the machine-global `feature` disable from chezmoi [closed]"]
    n2["sase-tn.2: Neutralize the builtin refusal copy and retire the sase re-enable override [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-tn.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-tn.2/README.md) | [sase-tn.2](sase-tn.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5ca05f6`](https://github.com/sase-org/sase/commit/5ca05f6a57a6b4513559e04c62d08c80b3ca7f6b) | feat(task-types): neutralize feature refusal copy | [sase-tn.2](sase-tn.2.md) | 2026-08-25 13:01:05 EDT |
