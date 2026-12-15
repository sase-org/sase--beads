# Bead: sase-134 — Document hold admission and proc queue semantics

[Bead Pages](../README.md) / sase-134

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11l.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11l.land.md) · **Size:** medium
**Created:** 2026-09-18 17:55:39 EDT · **Closed:** 2026-09-26 19:58:14 EDT

## Description

Documentation follow-up explicitly requested by the approved sase-11l plan section 4.10 and phase sase-11l.10 note #1. Audited xprompts.md still has no hold row or proc queue guidance. The code feature remains in landing repair; perform this update after sase-11l completes. Scope is a bounded reference-note addition and one decision strand, so size medium. No duplicate in hold/queue memory searches, last-week task sweep, or the in-progress epic inventory.

---

\## Memory update

- **Path:** `xprompts.md`

Proposed by sase-11l.10 note #1. Add a %hold directive row and brief semantics to xprompts.md: scope, pending versus live selectors, mandatory bounded TTL, fail-open admission, family/proc terminal release, no running-work mutation, no %repeat/%dispatch composition. Document %queue on stand-alone procs, including default weight 0 and capacity behavior. Add a concise decisions web strand for the accepted pull model, fail-open TTL, and family-scoped release, with alternatives, costs, and reopening condition. Consult the completed hold implementation and plan:202609/hold_directive.md; do not claim unfinished landing repairs are complete. Publish authorized changes with sase memory init.

## Notes

[2026-09-26T11:16:04Z · sase-1ae.1] Reconcile audit (epic sase-1ae, phase reconcile): audited correction — ttl= is optional with a bounded default (default 2h, cap 12h), not mandatory; use _session_ terminology (agent-session rename sase-17m is closed) instead of the older _family_ wording. This bead already depends on sase-11l; adding the more precise sase-11l.11 dependency. Post-landing verification must check the landed hold contract before publishing. See consolidated audit (research:202609/memory_bead_backlog_audit/memory_bead_backlog_audit.md).

[2026-09-26T23:58:14Z · sase-1aq.10.land] Verified published hold and proc queue guidance in audited xprompts.md and decisions:hold-pull-fail-open against docs/xprompt.md and docs/cli.md: optional TTL default 2h/cap 12h, pre-admission scope, running-work immunity, session/proc release, fail-open store, selector/rejection/CLI matrix, and proc weight 0 at dispatch. sase memory init --check passed on 2026-09-26. This fulfills the corrected task scope from note #1.

## References

- [plan:202609/hold\_directive.md](https://github.com/sase-org/sase--plans/blob/main/202609/hold_directive.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-134: Document hold admission and proc queue semantics [closed]"]
```

## Dependencies

- **Depends on:** [sase-11l](../sase-11l/README.md) ✓ · ⧖ 2026-09-15
- **Depends on:** [sase-11l.11](../sase-11l/sase-11l.11.md) ✓ · ⧖ 2026-09-18

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0sz][1] | Trace the unresolved remote-dispatch and memory-task blockers | 1 |
| read-by | [agent:research.d.grk][2] | Audit pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][3] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-1aq.10.5][4] | publish_memory needs hold task authorization and status | 1 |
| read-by | [agent:sase-1aq.10.7.5.6][5] | dispatch_memory scope check | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0sz/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.5.6/README.md

<!-- sase:referenced-by:end -->
