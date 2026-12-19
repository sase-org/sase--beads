# Bead: sase-1yx.4.1.10 — sase-bob · one "Launch \<bead\>?" gate per request, drift re-check, Drop, revoke

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.10` · **Size:** medium
**Created:** 2026-12-15 16:20:21 EST · **Closed:** 2026-12-16 00:46:26 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

launch-gate: stage one custom gate per claimed request (or one batch gate), whose Launch command re-checks drift and calls submit_task_launch_for_project, plus Drop and the 24 h or 2-failure revoke to ordinary triage.

## Notes

[2026-12-16T05:45:49Z · sase-1yx.4.1.10] IMPLEMENTED (sase-bob): bob_sase.launch_gate - the gates tick stage (every tick, intake=False; default_stages = INTAKE, DRAFT, CLAIM, GATES) and the gate commands. Stage: one custom gate per claimed request (request_id bob-launch-<bead>, title Launch <bead>?, body = bead title + "-> <project display name> lock|globe · <size>", options Launch/Drop, no timeout), or one batch gate (bob-launch-batch-<hex12>, "Launch <n> agent requests?") when more than batch_gate_over claims wait; ledger records the gate before creating it (Ledger.stage_gate claimed->gated), missing gates are re-created, answered-without-effect gates are re-staged after 5 min as -2/-3, then held `gate closed`; pending gates of requests that left gated are cancelled. Launch command (python_gate_command_script -> gate_command, exit 0, one JSON {status ok|refused|busy|partial|failed, detail}): waits <=90 s for the ledger lock, CAS gated->launching (double submit = refused no-op), re-check (paused/trip, digest12, daily cap, review backlog, requests --task open lane, own link on line, recheck_destination + store visibility, writer pin via no-op anchor replay, bead open/bob/this generation) -> drift holds, else submit_task_launch_for_project(origin=api) + ack; tick_launch_cap per answer/tick, rest stay approved for next ticks. Drop: gated->dropped, bead closed canceled "dropped from the launch gate", note dropped. Revoke: held >= held_revoke_hours or failures >= max_failed_launches -> revoked `handed to triage`, gate cancelled, note held, open bead -> ready. Note sync via new BobClient.dispatch_update (update --origin dispatch). sase_api: SaseGates (create/state/cancel/command_script), SaseLauncher, Beads.bead/close/hand_to_triage, validate_gate_spec. Ledger schema v2 (gates_staged, gate_state, launch_submitted_at, launch_proc_id, launch_acked_at, note_state, note_reason, bead_settled; Ledger.annotate, requests_for_gate, writer_lock wait_seconds). Docs: docs/dispatch.md (The launch gate, follow-through facts), docs/bob-contracts.md (Dispatch updates), README.

[2026-12-16T05:45:57Z · sase-1yx.4.1.10] DESIGN NOTES for harvest/crash-suite: (1) Unproven launch = state launching with launch_submitted_at set and launch_acked_at NULL (Request.acknowledged False); Request.approved (launching, not yet submitted) belongs to the gates stage, never harvest. The ack is launch_proc_id + launch_acked_at. (2) launch_gate.desired_note() keeps notes for gated/launching/held/revoked/dropped in step every tick and records note_state/note_reason via Ledger.annotate; it returns None for launched and harvested terminal states, so harvest owns those writes. (3) Harvest closed-task cancel only needs transition(..., to=dropped, reason="task closed"): the gates stage then cancels the pending gate, closes the bead canceled with the ledger reason as close reason (bead_settled), and writes note dropped (task closed). Resolution `obsolete`/`wontfix` do not exist in sase 0.18.1; canceled is used. (4) Intake/draft ledger-only holds of claimed or gated requests now reach the note (resolves bridge-intake follow-up #3). (5) Register harvest after GATES in tick.default_stages. (6) Tests: tests/fakes/fake_gates.py (FakeGates answer()/pending(), FakeLauncher fail_next), FakeBeads.ops/fail_ops/get(), FakeVault.dispatch_update/note(); conftest _no_real_launch refuses real submit_task_launch_for_project.

[2026-12-16T05:46:03Z · sase-1yx.4.1.10] PROPOSED FOLLOW-UP: paused launches cannot resume — a Launch re-check that finds dispatch.enabled false or an active trip holds the request (`dispatch paused`) from launching, and the ledger has no held(from launching)->gated move, so after `sase bob dispatch resume` such requests wait out held_revoke_hours and go to TaskTriage instead of getting a fresh launch gate; harvest/resume could re-gate them (needs a ledger move held->gated for held_from=launching).

[2026-12-16T05:46:09Z · sase-1yx.4.1.10] PROPOSED FOLLOW-UP: a batch launch gate is all-or-nothing — Launch and Drop act on every bead the batch lists, so Bryan cannot drop one request of a batch from the gate (per plan; epic 3 card actions could add per-bead Drop). Also bridge-draft follow-up #4 (drop vs revoke for pre-claim drift) still applies: revoke hands any held bead to triage, as the plan specifies.

[2026-12-16T05:46:26Z · sase-1yx.4.1.10] launch-gate landed in sase-bob (inert; committed by this turn finalizer). Verified: `sase tool run check` in sase-bob passed (ruff, ruff format, mypy --strict, 627 tests, coverage 98.29%), including contract tests against the installed sase 0.18.1: the single and batch gate specs validate (GateSpec + validate_gate_spec), a real custom gate is created once (idempotent by request_id), polled pending, cancelled, and re-cancel is a no-op; the generated python_gate_command_script runs gate_command and prints one JSON line (refused on a host with no ledger); bead lookup/close (canceled + reason)/ready on a throwaway store are idempotent and hint sidecar convergence; SaseLauncher calls submit_task_launch_for_project(project, bead, origin=api). Unit tests (fake vault + beads + gates + launcher + clock): one gate per request and re-creation idempotent; batch gate over batch_gate_over; failed create repaired next tick; 15 drift classes each hold with nothing launched (paused, tripped, daily cap, review backlog, task closed, link removed, task vanished, rerouted, not dispatch_ok, went public, blocked, not writer, bead closed/in_progress/foreign fields) plus tampered digest and writer-probe race; double submit launches once; crash after submit and crash before the ack recorded both stay launching/unacknowledged and never relaunch; busy vault at re-check defers to the tick; tick_launch_cap starts 2 now and the rest on later ticks; Drop closes the bead canceled and writes only the note; revoke after 24 h and after 2 failures cancels the gate, notes held/handed to triage, bead ready, and the bridge never acts again; answered-without-effect gates re-stage then hold; answer_gate busy/no-ledger/unknown option/schema error; outputs and ledger carry no vault text. New fixtures agents_update_dispatch(_older).json recorded from a debug bob of bob-cli 02f9dc36 (all existing fixtures byte-identical); an end-to-end run against that real bob on a temp vault went claim -> gates (notes needs_you) -> Launch (anchor-replay writer probe passed, note queued) / Drop (note dropped, bead canceled) / Launch as apollo (held not writer, athena tick synced note held). No sase or sase-core diffs; no epic symbols.

## Dependencies

- **Blocks:** [sase-1yx.4.1.11](sase-1yx.4.1.11.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.4.1.8](sase-1yx.4.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md) | [sase-1yx.4.1.10](sase-1yx.4.1.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@d00414a`](https://github.com/bobs-org/sase-bob/commit/d00414a0a11206872d81ea817626dd8c1fbbda61) | feat(dispatch): gate every launch behind one Launch \<bead\>? gate with drift re-check, Drop, and revoke | [sase-1yx.4.1.10](sase-1yx.4.1.10.md) | 2026-12-16 00:47:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.10][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.4.1.11][2] | Need launch-gate notes and landed work harvest depends on | 1 |
| read-by | [agent:sase-1yx.4.1.4][3] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.land][4] | Need the child scope and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->
