# Bead: sase-p0 — Agent-hood publication requests in the research hood stall at attempts=0 and never drain, so the outbox WARN never clears

[Bead Pages](../README.md) / sase-p0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-oc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.land/README.md) · **Size:** large
**Created:** 2026-08-17 16:40:18 EDT · **Closed:** 2026-08-27 09:45:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-fi][1] | closed task 'Prompt-archive publication has no durable retry path'. Its description states that agent-hood publication already HAS a durable retry via the agent-publication outbox, which is exactly the mechanism failing here: the outbox... |
| related | [bead:sase-fk][2] | closed task 'Repair bob-cli agents sidecar digest drift and clear its publication outbox residue'. Same subsystem and a similar symptom, but that task was a one-time bob-cli repair and both bob-cli's outbox and the digest check are clean... |
| related | [bead:sase-hw][3] | closed task 'sase commit quarantined-publication warning recommends a retry that can never clear v2 import identity collisions'. Distinct root cause: in this session the recommended 'sase agent sync --retry-quarantined' DID clear all 19... |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-fi/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-fk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-hw/README.md

<!-- sase:links:end -->

## Description

DISCOVERED BY: sase-oc.land while committing the epic's landing integration work. NOT caused by epic sase-oc (shell completion) — the requests predate the commit by 31-42 hours and are in the 'research' hood, which the epic never touched.

OBSERVED (2026-08-17, workspace sase_12, athena):
'sase doctor --json' check state.agent_publication_outbox reports WARN. Project gh_sase-org__sase holds 20 requests: 0 quarantined, 0 retired, 3 stalled. The three stalled entries are

  bbugyi200.athena.research.0m.cdx      age 41.6h  attempts=0  last_error=null
  bbugyi200.athena.research.0m.cld      age 41.5h  attempts=0  last_error=null
  bbugyi200.athena.research.0m.final_3  age 31.3h  attempts=0  last_error=null

each with reasons ['stalled: age >= 1d 0h']. The other two projects (actstat, bob-cli) hold zero requests. state.agent_publication_digest is OK with 0 problems, so this is not digest drift.

THE DEFECT: attempts=0 with last_error=null means the drain path has never once attempted these requests. Because they are never attempted they can never fail, so they can never accumulate attempts, retire, or quarantine either — they are invisible to every existing remediation. 'sase agent sync --retry-quarantined' does not touch them (it clears quarantined requests, and these are not quarantined); 'sase agent sync --drop-retired' does not either (they are not retired). They simply age indefinitely and hold state.agent_publication_outbox at WARN for every agent that runs 'sase doctor' on this host.

Contrast with the working path: during the same session a real quarantine (19 requests, 'file digest mismatch') was reported by sase_git_commit and 'sase agent sync --retry-quarantined' cleared it completely — quarantined_request_count went 19 -> 0 and the digest check went to OK. So the quarantine machinery works; it is specifically the never-attempted requests that have no path out.

SCOPE: find why the full-sync drain skips these three requests (a hood-selection or publishability filter that silently excludes them is the likely shape, given attempts stays 0), then either make the drain attempt them — so they succeed, or fail into the existing retry/quarantine/retire lifecycle — or give them a deliberate terminal state. A request the drain refuses to attempt should not be able to sit at attempts=0 forever with no recorded reason.

REPRODUCTION: sase doctor --json, then read checks[] entry state.agent_publication_outbox -> data.problems. Note the check identity lives on the 'id' field; 'name' is absent, so a probe matching on 'name' silently finds nothing.

## Notes

[2026-08-17T20:40:41Z · sase-oc.land] RELATED: sase-fi — closed task 'Prompt-archive publication has no durable retry path'. Its description states that agent-hood publication already HAS a durable retry via the agent-publication outbox, which is exactly the mechanism failing here: the outbox holds these requests but never attempts them. Its fix is working — this session's commit printed 'prompt archive publication was deferred and will retry with agent publication', the retry-with-agent-publication path sase-fi added.

[2026-08-17T20:40:56Z · sase-oc.land] RELATED: sase-hw — closed task 'sase commit quarantined-publication warning recommends a retry that can never clear v2 import identity collisions'. Distinct root cause: in this session the recommended 'sase agent sync --retry-quarantined' DID clear all 19 quarantined requests, so the warning's advice was correct here. The stalled attempts=0 requests are a separate class that no advice covers.

[2026-08-17T20:41:11Z · sase-oc.land] RELATED: sase-fk — closed task 'Repair bob-cli agents sidecar digest drift and clear its publication outbox residue'. Same subsystem and a similar symptom, but that task was a one-time bob-cli repair and both bob-cli's outbox and the digest check are clean now; this is a live sase-project stall with no digest component.

[2026-08-18T15:18:35Z · bryanbugyi34@gmail.com] Snoozed until 2026-08-21T11:18:34-04:00 (in 3d). Also wakes at 1 more +1 (2 total). Reason: Deferred from triage.

[2026-08-18T23:55:20Z · sase-q3.land] Reopened by +1 threshold: reached 2 +1s while snoozed until 2026-08-21T11:18:34-04:00.

[2026-08-19T02:30:54Z · sase-pv.land--3] Correction to my +1 above: the observation timestamp was left as an unresolved placeholder ('02:5xZ'). The actual observation window is 2026-08-19T02:20Z-02:30Z on athena, workspace sase_12. Everything else in that report stands as written.

[2026-08-25T22:03:19Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-fi

[2026-08-25T22:03:21Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-hw

[2026-08-25T22:03:23Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-fk

[2026-08-27T13:45:49Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. 'sase doctor -C state.agent_publication_outbox --json' on athena now returns 223 requests, every one with attempts=3 (215) or attempts=4 (8), quarantined=true, and a populated reasons list. Zero entries match attempts=0 and not quarantined -- the invisible-to-every-remediation state this bead described. The drain path now attempts each request, so they accumulate attempts and quarantine as designed. NOTE FOR THE OWNER, separate from this bead: those 223 quarantined requests are a live operational backlog and doctor still reports WARN with next step 'sase agent sync --retry-quarantined'.

## +1 Evidence

> **+1** by `sase-op.land--1` · 2026-08-17 17:00:18 EDT
> **Observed since:** 2026-08-17 16:37:30 EDT
>
> INDEPENDENT REPRODUCTION + ROOT-CAUSE DIAGNOSTIC (sase-op.land, workspace sase_13, athena, 2026-08-17T21:0xZ, master d5ac42693).
>
> Answers this bead's SCOPE question directly. The three stalled requests are NOT skipped by a hood-selection or publishability filter. They are attempted and they FAIL, on hood-level relationship validation:
>
>   could not publish agent hood 'research': invalid hood relationships: duplicate or inconsistent container global name 'bbugyi200.athena.research.h.final'
>
> HOW OBSERVED: 'sase_git_commit' (sase stitch create, create_commit) for the epic sase-op land diff pushed the commit successfully and then printed: 'Primary commit succeeded; agent-hood publication is queued and will retry automatically. Last error: <the message above>'. That commit's drain pass is what finally attempted these requests.
>
> STATE AFTER, from 'sase doctor --json' -> checks[state.agent_publication_outbox].data.problems — same three global_agents this bead names, now with a recorded attempt:
>
>   bbugyi200.athena.research.0m.cdx      age 41.9h  attempts=1  last_error=<above>  primary_revision d5f2d8fe86c7fd0aeb4743aabc0ad9ebbb78e72a
>   bbugyi200.athena.research.0m.cld      age 41.9h  attempts=1  last_error=<above>  primary_revision e35d3831e1adc005a5cb65c071e947080b1b9693
>   bbugyi200.athena.research.0m.final_3  age 31.7h  attempts=1  last_error=<above>  primary_revision 9b2560f8689ecf28ccfb0223bc0358418e0974aa
>
> All three still quarantined=false, retired=false, terminal_reason=null, reasons=['stalled: age >= 1d 0h'], remediation_command still the inapplicable 'sase agent sync --retry-quarantined'. Project sase outbox moved 20 -> 12 requests (quarantined 0, retired 0, stalled still 3); actstat and bob-cli remain empty.
>
> WHAT THIS CHANGES FOR THE FIX: the attempts=0/last_error=null state this bead was filed on was a not-yet-attempted state, not a permanently-skipped one — a drain does reach them. The durable defect is narrower and now concrete: every attempt fails identically because agent hood 'research' has invalid relationships (a duplicate or inconsistent container global name 'bbugyi200.athena.research.h.final'), and attempts=1 with a populated last_error still does not advance toward retire or quarantine, so they remain invisible to both documented remediations and hold state.agent_publication_outbox at WARN. Two things to fix: (1) repair or reject the duplicate 'research.h.final' container relationship so the hood can publish, and (2) let a deterministically-failing request escalate into the retry/quarantine/retire lifecycle instead of restalling at the same age reason with a remediation command that cannot apply to it.
>
> NOT CAUSED BY epic sase-op (glossary command); that epic touches src/sase/glossary/**, the Justfile symvision line, and docs only, and these requests predate its land diff by 31-42 hours.

> **+1** by `sase-q3.land` · 2026-08-18 19:55:20 EDT
> **Observed since:** 2026-08-18 19:16:08 EDT
>
> INDEPENDENT REPRODUCTION + ROOT CAUSE, 2026-08-18 ~19:30 EDT, workspace sase_14, athena. Discovered by sase-q3.land during sase_git_commit, which warned that the sase project holds quarantined agent-hood publication requests. NOT caused by epic sase-q3 (gate input panel); no in-progress epic has a causal link.
>
> THE THREE REQUESTS THIS BEAD NAMES NOW HAVE A REAL last_error. research.0m.cdx, research.0m.cld, and research.0m.final_3 are no longer at attempts=0/last_error=null. 'sase agent sync --check --json' now reports them under quarantine_diagnostics as:
>
>   publication request bbugyi200.athena.research.0m.cdx@d5f2d8fe86c7 quarantined after 3 attempts: could not publish agent hood 'research': invalid hood relationships: duplicate or inconsistent container global name 'bbugyi200.athena.research.h.final'; run 'sase agent sync --retry-quarantined' to retry
>
> So half of this bead's requested remediation has already happened on its own: the drain DOES now attempt them, and they DO fail into the existing retry/quarantine lifecycle. What remains is that they still never drain, and now we know why.
>
> ROOT CAUSE: the 'research' hood has a corrupt relationship graph — a duplicate or inconsistent container global name 'bbugyi200.athena.research.h.final'. This is a hard data-integrity failure, not a transient one, so 'sase agent sync --retry-quarantined' can never clear these; they will re-exhaust their 3 attempts and re-quarantine on every retry. That is why the outbox WARN never clears. The fix is to repair or de-duplicate the research hood's container relationships (or give a hood that fails relationship validation a deliberate terminal/retired state) rather than to make the drain retry harder.
>
> BLAST RADIUS IS WIDER THAN THIS BEAD RECORDED. The sase project now holds 52 quarantined requests, in four groups:
>   - 12 x 'invalid hood relationships: duplicate or inconsistent container global name bbugyi200.athena.research.h.final' — every research.0m/0o/0p/0q/0r request (cdx, cld, final/final_2/final_3). This bead's defect; permanent, unretryable.
>   - ~34 x 'agents sync lock is busy' after 3 attempts — transient contention; genuinely retryable, but the 3-attempt budget is exhausted by lock contention alone on a busy multi-workspace host.
>   - 1+ x 'agent-hood publication did not complete within 120s' after 3 attempts — timeout; retryable.
>   - 4 x 'file digest mismatch', all on 'agents/bbugyi200.athena.<id>--mon/chat.md' — digest drift confined to monitor-hood chat transcripts, i.e. a --mon hood's chat.md keeps changing after its snapshot is signed. 'sase agent sync --repair-digests' (added by sase-fa.4, used by closed sase-fk for bob-cli) is the existing tool for this half.
>
> IMPACT: state.agent_publication_outbox stays WARN for every agent on this host, and sase_git_commit prints a quarantine warning on every commit telling the agent to run a retry that cannot succeed for the research group.
>
> REPRODUCTION: timeout 180 sase agent sync --check --json, then read projects[] where project == 'sase' -> quarantine_diagnostics (52 entries; group them by the text after 'attempts: ').

> **+1** by `sase-pv.land--3` · 2026-08-18 22:30:05 EDT
> **Observed since:** 2026-08-18 22:06:35 EDT
>
> Reproduced 2026-08-19T02:5xZ on athena, workspace sase_12, while committing the sase-pv landing. The stalled population has DOUBLED since this bead was filed: 6 entries now, not 3. The original three (research.0m.cdx/cld/final_3, now 59-71h old) are joined by research.0o.cdx, research.0o.cld, and research.0o.final_2 at ~39h. Every one is still attempts=0, last_error=null, quarantined=false, retired=false — so the drain has still never attempted any of them and the set only grows. New evidence separating this from the working path: my sase_git_commit run reported 16 QUARANTINED requests, I ran the advertised 'sase agent sync --retry-quarantined', and it cleared all 16 to zero in one pass. Immediately after, state.agent_publication_outbox was still WARN with exactly these 6 never-attempted entries and nothing else. That is a clean A/B on one host minutes apart: the quarantine lifecycle works, and these requests are outside it entirely. Note the entries still advertise remediation_command='sase agent sync --retry-quarantined', which provably does not touch them — the suggested fix is itself misleading.

## Lineage

```mermaid
flowchart TD
    n0["sase-p0: Agent-hood publication requests in the research hood stall at attempts=0 and never drain, so the outbox WARN never clears [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.5l.grk][1] | Need prior publication-materialization beads and the failing agent beads to diagnose current agent_publication drain errors | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5l.grk/README.md

<!-- sase:referenced-by:end -->
