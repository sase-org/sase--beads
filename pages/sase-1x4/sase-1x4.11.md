# Bead: sase-1x4.11 — Finish escalation floors - exactly-once boundaries, truthful outcomes, and working strand recovery

[Bead Pages](../README.md) / [sase-1x4](README.md) / sase-1x4.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1x4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.land.md) · **Assignee:** `sase-1x4.11.land`
**Created:** 2026-12-12 03:52:25 EST · **Closed:** 2026-12-12 10:07:13 EST
**Plan:** [202612/escalation\_floors\_landing\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors_landing_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/escalation_floors_landing_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1xd][2] | Gap left open by the escalation-floors landing; its plan kept this replay path unchanged |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors_landing_fixes.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xd/README.md

<!-- sase:links:end -->

## Description

Every withheld question or plan boundary from epic sase-1x4 reaches the human exactly once as an actionable gate when its escalation fails, stops, or is never adopted. Strand escalations launched by the chop or the stranded-resolve modal are tracked by their real successor and recorded truthfully. Incident outcomes (resolved, forwarded, failed, cancelled) mean what the outcomes report claims.

## Notes

[2026-12-12T13:41:26Z · sase-1x4.11.land] LAND FOLLOW-UP TRIAGE (sase-1x4.11.land): (1) decisions:escalation-floors accepted-status metadata (.1 #1, .3 #1, .5 #1): filed as memory task sase-1x6 (xsmall, draft raised for triage), because the plan's auto decision was "no" and the edit needs Bryan's authorization. (2) Pipe e2e flake (.2 #1): existing sase-r2, +1 recorded with ToolRun f6e271adbc45b7cf1d695f487c408fbf. (3) Countdown GC flake (.4 #1): existing exact-node sase-1vx, triage note added, no +1 because the lander did not reproduce it. (4) Warmup GC flake (.5 #3): existing exact-node sase-1v2, triage note added, no +1 for the same reason. (5) test_concurrent_modal_and_chop_strand_reservations_claim_one_episode "fails on clean master" (.5 #2): DECLINED. sase-core 320e1171 preserves the strand payload fields, and the test passes in a venv built from the pinned core 89d44947; the phase ran it against an older installed binding. Integration: the only non-epic commit since the epic started is bf93c41a46 (toobig split of escalation_publish), which keeps the facade API; sase-core has no non-epic commits. No epic-symbol entries on sase-1x4.11 or sase-1x4.

[2026-12-12T13:41:32Z · sase-1x4.11.land] LAND VERIFICATION (sase-1x4.11.land): all five phases are closed, their commits are on master, and sase-core 320e1171 and 89d44947 are on origin/master and pinned. 255 focused tests pass against the pinned core (1 skipped). NOT closed: review found defects inside this plan's scope. Reproduced: (a) strand successors get a prompt with no project tag, which normalizes to #git:home, so they run in the wrong project; (b) the chop fails an escalation successor as "successor lost" while its own gate is pending, and republishes the withheld question; (c) a crash after gate creation but before the ledger mark makes every replay raise request_id_conflict; (d) a republish by the chop or Ask now has an empty base prompt, replaces the origin's chat_path with a blank chat, and records a nonexistent planner name on plan gates. Found by code reading, not reproduced: (e) strand incidents resolve while the bead is still settling, so forwarded(stranded) is almost never recorded; (f) the empty voluntary fallback and replayed fallbacks return outcome None, so the runner loop re-runs the origin prompt; (g) detached recovery can launch the prepared successor after a fallback gate was published without a receipt; (h) an error after launch can leave the loop on the origin's prompt; plus small asker-digest, Stop message, and docs fixes. The remaining work is proposed as tale sase_plan_escalation_floors_final_landing.md, whose last step closes this epic and then rechecks parent sase-1x4.

[2026-12-12T15:07:06Z · sase-1x4.11.land] DISCOVERED ISSUE: a republish whose gate creation FAILS once (not crashes) is stuck. Reproduced: make create_gate raise OSError on the first chop pass; the gate member settles 'failed' with no bundle, and every later pass raises GateTurnError 'request id already belongs to a failed gate turn that never published' (_finish_existing_gate_turn, src/sase/gate_turn/transaction.py). The withheld question or plan then never reaches the human and the chop reports check_error each minute. The landing plan says to keep the existing replay path for a member without a bundle, and a naive new-id retry would add a failed row per pass, so this is filed as a separate bug after this epic closes.

[2026-12-12T15:07:13Z · sase-1x4.11.land] Finished the landing plan (plan:202612/escalation_floors_final_landing.md) and verified it.
FIXED: (a) strand successors carry the bead project's tag and refuse to launch without one; (b) the chop judges the chain head from the stranded-work member facts, so a pending gate or running monitor is live, and settled gate/monitor heads wait for their follow-up; (c) a gate that became visible before a crash is found and adopted, not recreated; (d) an offline republish recovers the real prompt, member, role suffix and VCS tag and leaves the origin's chat, suffix and continuation alone; (e) strand incidents resolve only once the leaf has no verdict, so settling then stranded ends forwarded(stranded); (f) empty voluntary fallbacks end 'failed' and replayed gates end 'gated'; (g) recovery never delivers a successor after a fallback marker or a failed/cancelled incident; (h) a post-launch error resumes as the successor, or ends the loop for a detached owner; plus the asker digest, Stop message and docs.
ALSO FOUND AND FIXED: receipts stored escalation_fallback as a boolean, which sase-core's receipt contract rejects, so every live adoption fallback published its gate and then failed writing the receipt. It is now a string.
VERIFIED: sase tool run check passes (run 26408998daa96c3026ee184f0aa1350b) on master 7ea3c61c27, after porting onto the three toobig splits that landed meanwhile. New tests drive the real ledger, dispatcher, recovery and reducer.
FOLLOW-UP TRIAGE (note 1 stands): decisions metadata = sase-1x6; pipe e2e flake = sase-r2; countdown GC flake = sase-1vx; warmup GC flake = sase-1v2; the concurrent-reservation report was declined (older core binding). New: the failed-gate-creation gap in the last note, filed as its own bug.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.11.land.md) | [sase-1x4.11](sase-1x4.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2b60c18`](https://github.com/sase-org/sase/commit/2b60c188f3e131114174d948def1250a90d2b9b0) | fix(escalation): finish the escalation-floors landing | [sase-1x4.11](sase-1x4.11.md) | 2026-12-12 10:13:24 EST |
| sase--plans | [`sase--plans@441c79a`](https://github.com/sase-org/sase--plans/commit/441c79a3a707d537db4363bac45305a17e7d0631) | docs(plans): mark the escalation-floors epics done | [sase-1x4.11](sase-1x4.11.md) | 2026-12-12 10:15:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Avoid recommending fixes that are already assigned to unfinished epics | 1 |
| read-by | [agent:research.6j.cld][2] | Screen active epic overlap with ranked bug beads | 1 |
| read-by | [agent:sase-1x4.11.3][3] | need epic children status | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.3/README.md

<!-- sase:referenced-by:end -->
