# Bead: sase-286.1.1 — A budget below an agent's weight means "run alone"

[Bead Pages](../README.md) / [sase-286.1](sase-286.1.md) / sase-286.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.md) · **Assignee:** `sase-286.1.1` · **Size:** small
**Created:** 2026-12-29 18:30:47 EST
**Plan:** [202612/role\_queue\_weights.md](https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md)

## Description

admission: in sase-core, lift a per-launch budget to the agent's own weight so it can start on an idle machine, expose the role weight rule, and reserve the plan-decision id `weight`.

## Notes

[2026-12-30T00:51:04Z · sase-286.1.1] PROPOSED FOLLOW-UP: `_lint-symvision` fails in fresh ephemeral `sase_<N>` workspaces unless `sase-bob` is opened — Justfile passes `--external-repo-path sase/repos/linked/sase-bob`, but `sase-bob` has `auto_clone: false`, so symvision falls back to remote/stale checks and reports 6 `https://github.com/bobs-org/sase-bob.git` pragma failures (seen across 9+ runs in `sase tool failures`); opening `sase-bob` via `sase repo open sase-bob` immediately makes `_lint-symvision` pass.

## Dependencies

- **Blocks:** [sase-286.1.2](sase-286.1.2.md) ◐ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-286.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.1.md) | [sase-286.1.1](sase-286.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@5307ec6`](https://github.com/sase-org/sase-core/commit/5307ec6b6e25d865977fad8a887bc683807b4a26) | feat(runner-capacity): lift small launch budgets to weight and add role weight resolver | [sase-286.1.1](sase-286.1.1.md) | 2026-12-29 23:30:09 EST |
| sase | [`96e13c9`](https://github.com/sase-org/sase/commit/96e13c9f02b877c70d37700697d667e5c26e33b2) | feat(queue): document lifted launch budgets and reserve plan decision id weight | [sase-286.1.1](sase-286.1.1.md) | 2026-12-29 23:31:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-28c][1] | Current status before reporting | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-28c/README.md

<!-- sase:referenced-by:end -->
