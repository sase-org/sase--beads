# Bead: sase-sa — Glossary "Proc Shell" still says a proc shell belongs to an agent, but sase-s6 shipped stand-alone xprompt-proc proc shells

[Bead Pages](../README.md) / sase-sa

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-s6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s6.land/README.md) · **Size:** small
**Created:** 2026-08-23 08:38:33 EDT · **Closed:** 2026-09-26 08:11:27 EDT

## Description

The `Proc Shell` glossary definition still says a proc shell belongs to a sase agent.
Epic sase-s6 (`typed_launch_units`, phases sase-s6.5 and sase-s6.7) made that false.

Current definition, in `sase/sase.yml` under `glossary.terms.Proc Shell` (the canonical
source that `sase memory init` renders into `sase/memory/glossary.md`):

> A proc shell is a named supervised proc belonging to a sase agent, with durable
> output and lifecycle state. A family-attached proc shell is a monitor and may carry
> timeout, workspace-claim, and follow-up policy.

What shipped instead: a `%proc` launch unit is stored as lifecycle `proc-shell` with
origin `xprompt-proc` (`src/sase/agent/launch_proc_runtime.py`,
`src/sase/procs/service.py`). It belongs to no agent, is never nested under a family,
allocates no agent runner or agent artifact, and is projected into the Agents tab as its
own row kind counted separately from agents
(`src/sase/ace/tui/models/agent_proc_shells.py`; the Agents-tab header renders
`N agents · M procs`).

Verify with:

\```bash
sase glossary read "Proc Shell" -r "check whether stand-alone proc shells are covered"
grep -n "belonging to a sase agent" sase/sase.yml
grep -rn "XPROMPT_PROC_ORIGIN" src/sase/procs/ src/sase/ace/tui/models/agent_proc_shells.py
\```

Proposed change: reword the definition so it covers both an agent-owned proc shell (the
monitor case, which keeps the family-attached sentence) and a stand-alone
`xprompt-proc` proc shell dispatched by a `%proc` launch unit, or split the two into
related terms. Keep `Sase Monitor` accurate as the family-attached specialization.

Closing this requires explicit user permission for the memory edit, then editing
`sase/sase.yml` and running `sase memory init` to regenerate `AGENTS.md`, the provider
instruction shims, and `sase/memory/glossary.md`; `sase memory init --check` must be
clean afterwards.

PROPOSED BY phase bead sase-s6.8 (epic sase-s6). Not edited during the epic because no
explicit user permission for a memory-file edit was given in those conversations.

---

\## Memory update

- **Path:** `sase/sase.yml`

Reword the "Proc Shell" glossary definition (or split it into related terms) so it covers both agent-owned monitor proc shells and stand-alone xprompt-proc proc shells that belong to no agent, then run sase memory init.

## Notes

[2026-09-26T11:15:35Z · sase-1ae.1] Reconcile audit (epic sase-1ae, phase reconcile): audited correction — the actual glossary source path is sase/memory/glossary/proc-shell.md (a decisions-web-era strand file), not sase/sase.yml; verify the current definition there before the reference-phase edit. The edit must cover both session-attached monitors and stand-alone beta %proc shells sharing shell_kind proc, their distinct ownership/counting, and why an execution-phase gate remains shell_kind gate. See consolidated audit (research:202609/memory_bead_backlog_audit/memory_bead_backlog_audit.md, section A).

[2026-09-26T12:11:27Z · sase-1ae.2] Applied audit A5 (actual path glossary/proc-shell.md, not sase/sase.yml). Verified: request.py:40 default, launch_proc_runtime.py:267-281. Regenerated; sase memory show glossary:proc-shell renders correctly; sase validate green.

## Lineage

```mermaid
flowchart TD
    n0["sase-sa: Glossary \"Proc Shell\" still says a proc shell belongs to an agent, but sase-s6 shipped stand-alone xprompt-proc proc shells [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Audit pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][2] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-1ae.2][3] | reference phase needs task state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ae.2/README.md

<!-- sase:referenced-by:end -->
