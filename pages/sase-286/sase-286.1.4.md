# Bead: sase-286.1.4 — Switch athena, apollo, and the Mac to 4x units

[Bead Pages](../README.md) / [sase-286.1](sase-286.1.md) / sase-286.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.md) · **Assignee:** `sase-286.1.4` · **Size:** medium
**Created:** 2026-12-29 18:30:47 EST · **Closed:** 2026-12-30 09:05:44 EST
**Plan:** [202612/role\_queue\_weights.md](https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md)

## Description

switch: change every number that is written in capacity units, then switch the three machines through one gate after old agents drain.

## Notes

[2026-12-30T09:59:39Z · sase-286.1.4] Repo edits verified. sase-research-artifacts: check run 953433863a84735d606a19a2d8ccc1f9 passed. chezmoi: fmt, lint-py/lua/md and all four test suites pass; lint-keep-sorted fails only on Bryan's q..q4 snippet order, which upstream already fixed in dad093d8. The Mac file is now sase_hypnos.yml. Machines are untouched; the switch waits for the gate turn, whose follow-up closes this bead.

[2026-12-30T14:05:22Z · sase-286.1.4] PROPOSED FOLLOW-UP: Editing a waiting agent from an integer to a multiplier budget makes admission snapshots use the machine limit — in src/sase/core/runner_slots/_admission_capacity_records.py, _record_queue_capacity falls back to agent_meta.json when waiting.json has only queue_capacity_multiplier, so the stale integer survives while queue_capacity_explicit is read from the marker as false. Rust then ignores the multiplier and returns the global limit. Reproduced: marker 0.6x over meta 3 gives capacity=3, multiplier=0.6. Seen on apollo with bob-cli-1av and 1aw (edited from %q:3 to 0.6x): the snapshot said limit 20 and eligible at 15 units in use, but the runner did not start until later; the first one also blocked the second as queue-order. Fix: when the marker carries any capacity form, take capacity, multiplier and explicit from the marker only.

[2026-12-30T14:05:44Z · sase-286.1.4] Repo edits are on master: chezmoi bcda604e, sase-research-artifacts 65935e8 (check run 04ab52c701dad449d37576bd49c75365 passed, 229 tests). No gate ran: chezmoi update was run on all three hosts at 07:35 EST on 2026-12-30, before this turn, without the planned drain. Verified live on athena, apollo and hypnos: same installed sase (9e4cc6194), core and research plugin; default layer has the three role_weights keys; Rust resolver gives coder/epic_phase/epic_land 4 and default 1; limits 32, 20, 4; no overrides; accounting valid. Launches after the switch hold 4 units: sase-292--code (coder) and dev-48.1.1, dev-48.1.2 (epic_phase) on athena; bob-cli-1aq.1.2 and 1aq.1.3 on apollo. hypnos was idle, so no agent was observed there.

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
| read-by | [agent:sase-286.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-28c][2] | Scope and status of the coder role work | 1 |
| read-by | [agent:sase-293][3] | Phase status for sase-293 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-28c/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-293/README.md

<!-- sase:referenced-by:end -->
