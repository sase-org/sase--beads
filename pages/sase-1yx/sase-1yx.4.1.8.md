# Bead: sase-1yx.4.1.8 — sase-bob · draft the bob bead and claim the task

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.8` · **Size:** medium
**Created:** 2026-12-15 16:20:20 EST · **Closed:** 2026-12-16 00:12:45 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

bridge-draft: create the `bob` task bead through the Python API with the bob:req external ref, permanent dedupe, snapshot and return instructions the worker reads, then claim the task through bob with --expect.

## Notes

[2026-12-16T05:11:43Z · sase-1yx.4.1.8] IMPLEMENTED (sase-bob): bob_sase.sase_api (the one adapter for sase Python: Beads protocol + SaseBeads.draft(project, external_ref, draft|None) -> DraftResult(matches, created, published); machine_store() = writable_bead_store_for_machine + best-effort refresh; draft_in_store() = bead_store_mutation(no_push, machine origin) -> list_issues() over every status -> dedupe by external_ref -> task_type_field_problems -> BeadProject.create(task, bob, medium, external_ref, fields, description, creation_reason "Bob #agent request") -> commit -> publish_bead_claim + resolve_created_bead_id + sidecar-convergence hint; every sase failure re-raised as SaseApiError with class only). bob_sase.draft: Draft and Claim intake-gated tick stages (tick default_stages = INTAKE, DRAFT, CLAIM; TickContext.beads; run_tick(beads=)), WorkerSnapshot (title + <=12 open reqs, <=240 chars, links/images stripped whole) and bead_description (vault rules, fenced snapshot, bob-return contract). BobClient.claim (bind --state claimed --origin dispatch --request --bead, run = request); BindResult.adopted/consumed_tags; AgentNote.request/bead. Docs: docs/dispatch.md (Draft and claim), docs/bob-contracts.md (Claims). Fixtures: agents_bind_claim(_replay), error_request_conflict recorded from a debug bob of bob-cli 02f9dc36 (all existing fixtures re-recorded byte-identical).

[2026-12-16T05:11:49Z · sase-1yx.4.1.8] DESIGN NOTES for launch-gate/harvest/crash-suite: (1) Put every new sase Python call (gates, launch, find_named_agent, notify) in sase_api.py with a contract test; tests/conftest.py now has an autouse _no_real_bead_store guard that patches writable_bead_store_for_machine to raise, so a test that forgets a fake fails closed (contract tests patch their own lease). Use tests/fakes/fake_beads.FakeBeads and FakeVault.claim (models bob claim retry/conflict/pickups). (2) Ledger reasons now written: drafted may carry reason `unpublished` (bead commit did not reach its remote; claim waits until a lookup sees it under that ID, relocation -> held `ID collision`); holds use `changed`, `ID collision`, `request conflict`. Draft/claim holds are ledger-only (no note exists before the claim). (3) A request bead never changes (ledger refuses), so a route change after draft keeps the original bead; drift before draft adopts any bead a lost draft left, then holds. (4) bob claim --expect must be re-read with requests --task before every retry: a stale digest exits 3 even on an exact retry (verified on real bob). (5) A claim landed before a crash is recognized by the bead link on the line (its intent_digest has moved: tag consumed, lane raised, Work Log row), so claim re-binds as an exact retry and the ledger catches up. (6) Re-claim of joined lines (intake note #4): claim re-binds a live claimed request only when its line reads exactly as reserved (a full pre-claim restore), which bob heals with one link and one pickup; any other reappearance is held `changed` by intake.

[2026-12-16T05:12:05Z · sase-1yx.4.1.8] PROPOSED FOLLOW-UP: launch-gate/harvest bead close resolutions — the installed sase 0.18.1 Resolution enum is only done/canceled/superseded (closing with `wontfix` raises "invalid bead resolution"); the plan's Drop (`wontfix`) and closed-task cancel (`obsolete`) must map to `canceled`, or epic 3 adds resolutions in sase.

[2026-12-16T05:12:11Z · sase-1yx.4.1.8] PROPOSED FOLLOW-UP: drop vs revoke for pre-claim drift — draft/claim hold a request `changed` (ledger-only) when its tag is removed, its line is edited, closed, or vanishes, or its route/exposure/store visibility drifts before the claim; an already drafted bead stays open. launch-gate's 24 h revoke would then move that bead to `ready` and raise a triage gate for a request Bryan cancelled; consider closing the bead `canceled` and setting the ledger `dropped` for the tag-removed and task-closed cases instead.

[2026-12-16T05:12:17Z · sase-1yx.4.1.8] PROPOSED FOLLOW-UP: bob-cli exact claim retry leaves a restored tag — when a sync restores `#agent` next to the claim's own link, `bob agents bind` claim retry answers changed:false and keeps the tag (bind.rs skips tag consumption when already_linked; verified on a debug bob of 02f9dc36), and intake holds the request `changed` (the claim's Work Log row moved intent_digest). Once that generation turns terminal, tag+link reads as Bryan's explicit re-tag and reserves a new generation. Either re-consume a family tag on an exact claim retry in bob, or have the bridge tell a pre-terminal restored tag from a re-tag.

[2026-12-16T05:12:23Z · sase-1yx.4.1.8] PROPOSED FOLLOW-UP: harvest/doctor should surface orphan bob beads — a request held `ID collision` before draft (two matching beads, a non-bob bead, foreign fields, or a bead another request owns) never records a bead ID, so any bead carrying its external_ref stays open and launch-gate's revoke cannot hand it to triage; report such orphans (counts only) and let Bryan close them.

[2026-12-16T05:12:29Z · sase-1yx.4.1.8] PROPOSED FOLLOW-UP: epic 3 needs a generic machine bead publish in sase · sase-bob publishes drafted beads through sase.bead.sync.publish_bead_claim (the only public non-raising machine publish; bead_store_mutation without no_push raises on an unpublished commit), so a failed draft publish logs a misleading "Failed to publish bead claim transition" warning; a public publish_bead_mutation(beads_dir, description) would fit.

[2026-12-16T05:12:45Z · sase-1yx.4.1.8] bridge-draft landed in sase-bob (inert; committed by this turn finalizer). Verified: `sase tool run check` in sase-bob passed (ruff, ruff format, mypy --strict, 548 tests, coverage 98.4%), including 12 contract tests against the installed sase 0.18.1 on a throwaway git bead store: create of an open bob task bead with fields validated by task_type_field_problems, dedupe by external_ref across every status (a canceled bead still matches), lookup-only never writes, store mismatch refuses, relocated IDs resolve, and `sase bead read` output contains both the quoted snapshot and the bob-return contract. Unit tests (fake vault + fake bead store + fake clock) cover: crash after draft then retry -> one bead (adopted); crash after claim then retry -> one note, one link, one pickup; double reserve then draft -> one bead; closed bead with the same external_ref adopted; ID collisions (two matches, non-bob type, wrong digest/generation, bead owned by another request, tampered ledger digest) hold with no create; description carries only the title and open reqs (sentinels in notes, images, mail links, note names, met/dropped reqs and a sibling task never cross; ledger dump has no vault text); route change before draft holds with no bead, after a lost draft adopts then holds, after draft keeps the original bead and never drafts in the new project; exposure/visibility/dispatch_ok drift, tag removed, line edited, task closed or vanished all hold `changed`; claim digest race stays drafted; request_conflict holds; not_writer stops the stage; unpublished drafts wait for a lookup; kill switch off -> zero bead and bob calls. Fixtures for claim/replay/request_conflict recorded from a debug bob of bob-cli 02f9dc36 (existing fixtures byte-identical); an end-to-end run against that real bob on a temp vault went settle -> anchor -> reserve -> draft -> claim in one tick with one note, one link, one pickup. No epic symbols; no sase or sase-core diffs.

## Dependencies

- **Blocks:** [sase-1yx.4.1.10](sase-1yx.4.1.10.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.4.1.4](sase-1yx.4.1.4.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.4.1.7](sase-1yx.4.1.7.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md) | [sase-1yx.4.1.8](sase-1yx.4.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@04717bb`](https://github.com/bobs-org/sase-bob/commit/04717bb6c0ffd0677f45e5a1ba710fcfe73681c1) | feat(dispatch): draft one bob bead per reserved request and claim its task | [sase-1yx.4.1.8](sase-1yx.4.1.8.md) | 2026-12-16 00:13:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.10][1] | Build on bridge-draft, bridge-intake and bridge-ledger notes for the launch-gate phase | 1 |
| read-by | [agent:sase-1yx.4.1.4][2] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.7][3] | Check whether the dependent bridge-draft phase is already editing sase-bob | 1 |
| read-by | [agent:sase-1yx.4.1.8][4] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.4.1.land][5] | Need exact note text for the verbatim rollup to sase-1yx.4 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->
