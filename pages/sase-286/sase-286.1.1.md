# Bead: sase-286.1.1 — A budget below an agent's weight means "run alone"

[Bead Pages](../README.md) / [sase-286.1](sase-286.1.md) / sase-286.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.md) · **Assignee:** `sase-286.1.1` · **Size:** small
**Created:** 2026-12-29 18:30:47 EST · **Closed:** 2026-12-29 23:32:01 EST
**Plan:** [202612/role\_queue\_weights.md](https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md)

## Description

admission: in sase-core, lift a per-launch budget to the agent's own weight so it can start on an idle machine, expose the role weight rule, and reserve the plan-decision id `weight`.

## Notes

[2026-12-30T00:51:04Z · sase-286.1.1] PROPOSED FOLLOW-UP: `_lint-symvision` fails in fresh ephemeral `sase_<N>` workspaces unless `sase-bob` is opened — Justfile passes `--external-repo-path sase/repos/linked/sase-bob`, but `sase-bob` has `auto_clone: false`, so symvision falls back to remote/stale checks and reports 6 `https://github.com/bobs-org/sase-bob.git` pragma failures (seen across 9+ runs in `sase tool failures`); opening `sase-bob` via `sase repo open sase-bob` immediately makes `_lint-symvision` pass.

[2026-12-30T04:32:01Z · sase-286.1.1--3] Closed by explicit `sase stitch create -B close` after create_commit landed 96e13c9f02 ("feat(queue): document lifted launch budgets and reserve plan decision id weight"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-286.1.1` if more work remains.

## Dependencies

- **Blocks:** [sase-286.1.2](sase-286.1.2.md) ✓ · ⧖ 2026-12-29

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
| read-by | [agent:sase-286.1.1--3][1] | Check assigned bead scope and acceptance criteria before finalization | 1 |
| read-by | [agent:sase-286.1.2][2] | Need upstream phase notes | 2 |
| read-by | [agent:sase-286.1.4][3] | Prior phase notes needed before the unit switch | 2 |
| read-by | [agent:sase-28c][4] | Current status before reporting | 2 |
| read-by | [agent:sase-293][5] | Phase status for sase-293 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.4.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-28c/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-293/README.md

<!-- sase:referenced-by:end -->
