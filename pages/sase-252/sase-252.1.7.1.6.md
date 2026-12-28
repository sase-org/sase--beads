# Bead: sase-252.1.7.1.6 — Warn before a paused workspace expires

[Bead Pages](../README.md) / [sase-252.1.7.1](sase-252.1.7.1.md) / sase-252.1.7.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.md) · **Assignee:** `sase-252.1.7.1.6` · **Size:** small
**Created:** 2026-12-27 15:08:33 EST · **Closed:** 2026-12-28 02:53:08 EST
**Plan:** [202612/reboot\_paused\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/reboot_paused_agents.md)

## Description

expiry: post and remember a warning ahead of the configured deadline and keep expiry safe on a missed tick, failed notification or failed snapshot.

## Notes

[2026-12-28T06:32:52Z · sase-252.1.7.1.6] Verified 232 tests across reboot expiry, pause, hijack custody, recovery, snapshot readback, labels and stale cleanup. Warning delivery survives a retry or dismissal without changing consent. Missed sweeps, failed delivery or readback, changed claims, concurrent resume and disabled expiry keep custody. The new caller replaces this phase’s Justfile exemption. The CLI phase can read expires_at, warned_at and warning_error via sase.reboot.expiry.expiry_status(record, ttl_days). Direct close found only the upstream exemption. The host will retry closure after publishing its removal.

[2026-12-28T07:31:09Z · sase-252.1.7.1.6--1] PROPOSED FOLLOW-UP: Track the stale Symvision external cache under sase-20b — monitor a99dryrqba9e and a clean git archive of 32c964c542 reproduced the same six missing sase-bob references (observe, BeadBindingError, BeadBindingConflictError, BindTurnBeadResult, bind_turn_bead, launch_proc_status). Opening sase-bob at a6e5caa restored all six. Both plain just _lint-symvision and the explicit SYMVISION_EXTERNAL_REPO_PATHS variant passed with no pragma edits.

[2026-12-28T07:50:23Z · sase-252.1.7.1.6--1] All 255 focused tests passed together on the rebuilt Rust binding, including warning retries, missed deadlines, recovery, readback, race and custody tests. The original just check stopped before the full test lane on the clean-base failure in note 2. Its failed Symvision gate passed twice with sase-bob open. Docs lint, SASE validation and committed plan validation (6,080 plans) passed separately. Direct closure still sees the exemption only on origin/master. Requesting host closure with its removal.

[2026-12-28T07:53:08Z · sase-252.1.7.1.6--1] Closed by explicit `sase stitch create -B close` after create_commit landed 0845e0245c ("feat(reboot): warn before paused workspaces expire and verify snapshots before release"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.7.1.6` if more work remains.

## Dependencies

- **Depends on:** [sase-252.1.7.1.5](sase-252.1.7.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-252.1.7.1.9](sase-252.1.7.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.7.1.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.1.6.md) | [sase-252.1.7.1.6](sase-252.1.7.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0845e02`](https://github.com/sase-org/sase/commit/0845e0245c8c776ed872bdbc1286e287ded50f6b) | feat(reboot): warn before paused workspaces expire and verify snapshots before release | [sase-252.1.7.1.6](sase-252.1.7.1.6.md) | 2026-12-28 02:51:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.7.1.6--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-252.1.7.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.1.6.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md

<!-- sase:referenced-by:end -->
