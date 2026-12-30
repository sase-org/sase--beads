# Bead: sase-286.1.4 — Switch athena, apollo, and the Mac to 4x units

[Bead Pages](../README.md) / [sase-286.1](sase-286.1.md) / sase-286.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.md) · **Assignee:** `sase-286.1.4` · **Size:** medium
**Created:** 2026-12-29 18:30:47 EST
**Plan:** [202612/role\_queue\_weights.md](https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md)

## Description

switch: change every number that is written in capacity units, then switch the three machines through one gate after old agents drain.

## Notes

[2026-12-30T09:59:39Z · sase-286.1.4] Repo edits verified. sase-research-artifacts: check run 953433863a84735d606a19a2d8ccc1f9 passed. chezmoi: fmt, lint-py/lua/md and all four test suites pass; lint-keep-sorted fails only on Bryan's q..q4 snippet order, which upstream already fixed in dad093d8. The Mac file is now sase_hypnos.yml. Machines are untouched; the switch waits for the gate turn, whose follow-up closes this bead.

## Dependencies

- **Depends on:** [sase-286.1.3](sase-286.1.3.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-286.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.4/README.md) | [sase-286.1.4](sase-286.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@bcda604`](https://github.com/bbugyi200/dotfiles/commit/bcda604e424dfc2ea39ea85d594dd09c255e2a56) | feat(sase): count capacity in 4x units on athena, apollo, and hypnos | [sase-286.1.4](sase-286.1.4.md) | 2026-12-30 05:00:31 EST |
| sase-research-artifacts | [`sase-research-artifacts@65935e8`](https://github.com/sase-org/sase-research-artifacts/commit/65935e83821e11ed5a7f1015619ef59f3034febb) | feat(research-swarm): drop the 1.5x budget and 0.25 weight | [sase-286.1.4](sase-286.1.4.md) | 2026-12-30 05:01:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-28c][1] | Scope and status of the coder role work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-28c/README.md

<!-- sase:referenced-by:end -->
