# Bead: sase-ya — Add a reference memory note documenting remote dispatch operations

[Bead Pages](../README.md) / sase-ya

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-xe.land.md) · **Size:** medium
**Created:** 2026-09-07 17:59:52 EDT · **Closed:** 2026-09-27 00:44:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xe][1] | Epic sase-xe shipped the remote dispatch feature this memory note must document; its plan and phase notes are the primary sources. |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xe/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-xe.15 (note #7) and confirmed by the sase-xe land agent: epic sase-xe deliberately left sase/memory/ untouched (per its own phase instructions), so no reference memory covers the shipped remote-dispatch surface. Anyone landing routine dispatch work must re-derive it from source. The note should cover: the sase machine enrollment/repair flow (bootstrap bundle, installation-identity pinning, quarantine + 'sase machine repair'), the dispatch: config shape (providers/machines/discovery, credential_ref indirection into the 0600 fleet credential store), the follow-store and Focus/Fleet running-count semantics (viewer-local follows, family promotion, unfollow tombstones, partial counts), the %dispatch launch/operation-key recovery model, and operational recovery for a quarantined or unreachable host. Memory writes require /sase_memory_write; this bead is the sanctioned route.

---

\## Memory update

- **Path:** `dispatch.md`

Create a new reference memory note (type: reference) named dispatch.md covering remote dispatch operations: machine enrollment/repair, dispatch: config and credential store shape, follow-store and Focus/Fleet count semantics, %dispatch operation-key recovery, and quarantined/unreachable-host recovery.

## Notes

[2026-09-26T11:16:21Z · sase-1ae.1] Reconcile audit (epic sase-1ae, phase reconcile): audited correction — the deliverable is a short type: reference pointer note (dispatch.md) to docs/remote_dispatch.md, with Focus/Fleet count assertions withheld until parity (sase-133) lands; use _session_ terminology. Adding dependencies on sase-xe.16 and sase-133; verify current operation-key recovery and landed Focus/Fleet facts before adding any count claim, omitting claims parity evidence cannot support. See consolidated audit (research:202609/memory_bead_backlog_audit/memory_bead_backlog_audit.md).

[2026-09-27T04:44:13Z · sase-1aq.10.7.5.6] Evidence: sase/memory/dispatch.md (selector+V1 non-composition, published-source preflight, >=30s same-key settled receipts, machine repair, no-probe picker/Machines, session terms) rechecked against docs/remote_dispatch.md; sase memory init --no-commit/--check clean; audited sase memory read dispatch.md renders; prettier --check green on both edited files; deps sase-xe.16 and sase-133 closed

## Lineage

```mermaid
flowchart TD
    n0["sase-ya: Add a reference memory note documenting remote dispatch operations [closed]"]
```

## Dependencies

- **Depends on:** [sase-133](../sase-133/README.md) ✓ · ⧖ 2026-09-18
- **Depends on:** [sase-xe.16](../sase-xe/sase-xe.16.md) ✓ · ⧖ 2026-09-08

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0sz][1] | Trace the unresolved remote-dispatch and memory-task blockers | 1 |
| read-by | [agent:research.d.grk][2] | Audit pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][3] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-1aq.10.5][4] | publish_memory needs dispatch task authorization and status | 1 |
| read-by | [agent:sase-1aq.10.7.5.6][5] | dispatch_memory close audit | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0sz/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.5.6/README.md

<!-- sase:referenced-by:end -->
