# Bead: sase-252.1.7.1.1 — Distinguish a reboot from a personal hijack

[Bead Pages](../README.md) / [sase-252.1.7.1](sase-252.1.7.1.md) / sase-252.1.7.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.md) · **Assignee:** `sase-252.1.7.1.1` · **Size:** medium
**Created:** 2026-12-27 15:08:30 EST · **Closed:** 2026-12-27 18:34:01 EST
**Plan:** [202612/reboot\_paused\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/reboot_paused_agents.md)

## Description

origin: carry reboot provenance through the Rust ledger, recovery markers, scan wires and continuation prompt, with compatible Python adapters.

## Notes

[2026-12-27T23:33:35Z · sase-252.1.7.1.1] CONTRACT FOR LATER PHASES (rules, labels, hold, expiry, successor, startup)

Whose hold is it: call `sase.agent.hijack.core.agent_hijack_provenance(source)` with a ledger record, a done.json `recovery` object or a list row. In Rust it is `agent_hijack::agent_hijack_provenance(origin, restart_id)`. `held_by` is `person`, `reboot` or `uncertain`; only `reboot` carries a `restart_id`, and only `uncertain` a `problem`. Never compare the raw `origin`: a reboot hold without its restart, a personal one with a restart, and an unknown origin are all `uncertain` and must not lead to anything automatic. A missing origin is personal.

Making a reboot hold: pass `restart_id` and `interrupted_turn` to `execute_stop_transaction` (or `ledger.new_requested_record`). A blank restart id is refused before anything is stopped (`reason=record_refused`). `interrupted_turn` takes turn_dir, artifacts_dir, pid, process_identity, claim, turn_phase, finalizer_phase. Read the phases BEFORE the stop, because the stop rewrites them. No event changes origin, restart_id or interrupted_turn. `stop_agent_for_hijack` does not take them: it resolves by name and can latch.

Save result: `cas_advance_record(record, {"event": "record_save", "save_result": {"state": "verified"|"failed", "reason": ..., "snapshots": [{repo, reference, fingerprint, manifest}]}})`. Legal in `stopping` and `held`, for reboot holds only. It keeps the state, raises the revision and leaves `error` alone. A failure needs a reason. The newest result replaces the one before, so carry over snapshots that still hold. `manifest` is the durable locator; `RepoSnapshot.as_record()` does not fill it yet.

Markers: `sase.agent.hijack_provenance.provenance_fields(record)` gives the fields to repeat in an intent or a `recovery` object. Personal markers are unchanged and carry no origin. Settling a stop also adds the origin to a marker that a runner from an older SASE wrote without it.

Prompt: the reboot frame says that a restart interrupted the turn. For a restart canceled in the same boot (`hold`) that wording needs its own variant. A reboot hold with scope `processless` is only `unstarted` if its recorded phase says so.

[2026-12-27T23:34:01Z · sase-252.1.7.1.1] Reboot holds are now distinct from personal hijacks in the Rust ledger, done markers, full and compact scans, Python wires and the continuation prompt. Verified: sase-core `sase tool run check` passed (run c5618d20); sase check run c490fb6a passed every lint gate and 72083 tests with 1 failure, test_collect_disk_footprint_attributes_owned_paths_and_strays. That one is the existing bug sase-21i (large ambient CARGO_TARGET_DIR under load): same KeyError, code not touched here, and the file passes alone 3 of 3. New tests cover old and new records, both runner writers, the fallback writer, expiry, dismissal and continuation rewrites, and all three prompt modes; a personal hijack's prompt is asserted word for word.

## Dependencies

- **Blocks:** [sase-252.1.7.1.3](sase-252.1.7.1.3.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.7.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.1/README.md) | [sase-252.1.7.1.1](sase-252.1.7.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d1ec1d4`](https://github.com/sase-org/sase-core/commit/d1ec1d4ac7dbb10fabe93e82dc892a9c221e37d0) | feat(agent-hijack): record whether a person or a restart holds a turn | [sase-252.1.7.1.1](sase-252.1.7.1.1.md) | 2026-12-27 18:35:12 EST |
| sase | [`5e109df`](https://github.com/sase-org/sase/commit/5e109df8654da0753d123ae59f970051144a5f7f) | feat(reboot): tell a restart's hold from a personal hijack | [sase-252.1.7.1.1](sase-252.1.7.1.1.md) | 2026-12-27 18:37:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.7.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-252.1.7.1.2][2] | Check whether the parallel origin phase owns manifest persistence in the hijack wire | 2 |
| read-by | [agent:sase-252.1.7.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md

<!-- sase:referenced-by:end -->
