# Bead: sase-22l.5 — Fix the replayed-launch error and the escalation job timeouts

[Bead Pages](../README.md) / [sase-22l](README.md) / sase-22l.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pj--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pj.md) · **Assignee:** `sase-22l.5` · **Size:** medium
**Created:** 2026-12-21 17:55:10 EST · **Closed:** 2026-12-21 20:23:16 EST
**Plan:** [202612/fix\_pressing\_recent\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md)

## Description

scheduler-errors: suppress matching launch replays on finished incidents, verify task triage and measure the eligible escalation_chop path to fix its 40-second timeouts (sase-22i, sase-21u).

## Notes

[2026-12-22T00:59:47Z · sase-22l.5] EVIDENCE 1/3, staged_handoff_reconcile (sase-22i): launch_incident now does its lookup, replay guard and transition under one ledger lock. A finished incident whose nonempty staged and launch identities both match returns the stored incident as a normal replay, with no event, no ledger write and no duplicate_launch_replays entry. Any mismatch still goes to core and is rejected. A duplicate launch while still `launched` keeps its old accounting. New tests cover resolved, forwarded, failed, cancelled, mismatched, never-launched and missing incidents, a settlement racing a replay, and a reconcile pass over a finished escalation with no errors. Against the old ledger module, 8 of them fail, with the production errors `resolved + launch` and `forwarded + launch`.

[2026-12-22T01:00:08Z · sase-22l.5] EVIDENCE 2/3, escalation_chop 40s timeout (sase-22i): cause located. Traced one eligible pass on athena against the live index, with an isolated ledger, cursor and name registry and a stubbed submission. Before, with a stale registry: 44.5s, of which attach resolution was 35.9s (full-history snapshot 9.3s, name-registry staleness proof 2.8s, full registry rebuild 19.7s). The rebuild was not in the plan's profile. It runs whenever any agent directory or dismissal has moved since the registry was written, and it restarts when another process writes the registry meanwhile: an earlier trace against the live registry was still in that check after 79s. After: attach 2.0-2.1s (target under 3s), pass 11.1s, retry pass 8.7s, and a candidate starting at 29.5s of the 30s budget finished at 31.6s. One submission per episode across the retry. The real submission is stubbed in these numbers; the live ledger shows it takes about 1.3s from reserved to launched.
Fix: the strand attach already knows its exact suffix, so it reads only the records carrying the needed names (a revalidating index query plus lookup_agent_artifacts, which also matches workflow_name), and checks the names against the current registry file plus only the sources newer than that file. No display cache is used, no sase-core change was needed, and launches through `sase run` keep the full read. In the final comparison, 39 live attach cases in three projects gave the same answer as the existing resolver.

[2026-12-22T01:00:15Z · sase-22l.5] EVIDENCE 3/3, bead_task_triage (sase-21u): no code change. Rechecked the checks routine log at 19:05 on 2026-12-21: the last `timed out after 120s` is 2026-12-20 18:27:58, before faf20ae2fa landed at 18:36:10. That commit is on origin/master. The most recent pass took 5.5s. sase-21u can be closed with faf20ae2fa as evidence.

[2026-12-22T01:00:23Z · sase-22l.5] PROPOSED FOLLOW-UP: cancel_incident and fail_incident can overwrite a concurrent settlement — both read the incident, drop the ledger lock, then pass that snapshot to apply_incident_event as `current`, the same race this phase fixed in launch_incident (src/sase/agent/escalation_ledger.py).

[2026-12-22T01:00:29Z · sase-22l.5] PROPOSED FOLLOW-UP: any agent dismissal or new agent directory makes the next name-reservation read rebuild the whole agent-name registry — on athena one rebuild parses about 29,000 agent directories and 81,000 dismissed bundles (about 20s) and can repeat up to 4 times under concurrent writes. This phase avoids it only for strand attach; every other get_reserved_agent_names caller, including `sase run` launches, still pays it. Options: an incremental rebuild from changed sources, or reserved_spellings_of for callers that check exact names, with exact_names_only for explicit-suffix `sase run` attaches.

[2026-12-22T01:23:16Z · sase-22l.5] Verified: sase tool run check passed (run 92dae012c0be064d7c66fd181a4bc0e4; the test lane escalated to the full suite), and just toobig passed. Replayed launches on finished incidents no longer error; 8 of the new tests fail against the old ledger. An eligible escalation_chop pass on athena dropped from 44.5s to 11.1s with a stale name registry, and a candidate starting at 29.5s finishes at 31.6s, under the 40s limit (submission stubbed; about 1.3s live). bead_task_triage has had no timeout since faf20ae2fa. Only the sase repo changed. The live scheduler keeps the old code until the installed SASE is updated, so recheck the digests for escalation_chop and staged_handoff_reconcile errors after that.

## Dependencies

- **Depends on:** [sase-22l.1](sase-22l.1.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-22l.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.5/README.md) | [sase-22l.5](sase-22l.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9fd9437`](https://github.com/sase-org/sase/commit/9fd9437c64f81b11c4d0120983a123cfad062352) | fix(escalation): stop replayed-launch errors and escalation job timeouts | [sase-22l.5](sase-22l.5.md) | 2026-12-21 20:24:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-22l.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.5/README.md

<!-- sase:referenced-by:end -->
