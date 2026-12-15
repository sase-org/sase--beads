# Bead: sase-yd — Record a decisions-web strand for the machine artifact-link write lane (hidden host-owned clones, never the primary)

[Bead Pages](../README.md) / sase-yd

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-y3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-y3.land.md) · **Size:** small
**Created:** 2026-09-08 08:12:33 EDT · **Closed:** 2026-09-26 08:31:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ye][1] | Both are follow-ups proposed by phase bead sase-y3.4 and filed by the sase-y3 land agent; the decision record should describe the machine write lane whose publication retry gap sase-ye tracks. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ye/README.md

<!-- sase:links:end -->

## Description

Epic sase-y3 ("Keep machine artifact-link mutations out of primary sidecar clones")
established a durable architectural invariant that is currently recorded nowhere in
sase memory: only in the epic's plan file and its code comments. Phase sase-y3.4
proposed capturing it as a decisions-web record (PROPOSED FOLLOW-UP note #1); the
epic's land agent is filing it because phase workers may not create beads.

Per the decisions-web policy, phase workers and land agents must not write memory
files directly, so this task carries the proposed record for a worker with the
user's explicit permission to run the memory-write path.

---

\## Memory update

- **Path:** `decisions/machine-link-writes-off-primary.md`

Add a new decisions-web strand recording the invariant epic sase-y3 established.

Claim: SASE machine (background) artifact-link mutations never target the sidecar
clones nested under a project's primary (human) workspace checkout. The machine write
lane is the hidden host-owned clone at `~/.sase/projects/<key>/repos/<role>`
(`hidden_sidecar_clone_dir`), following the agents-sidecar precedent; the primary's
nested `repos/<role>` clones are human-owned and converge only through the existing
pull-based `sync_primary_sidecar_role` auto-sync.

Why this over the alternatives:

- Committing from the primary (the pre-epic behavior, reached by a defaulted `user`
  mutation origin) makes host background jobs indistinguishable from the human and
  strands worktree dirt when the ownership gate refuses an honest `machine` origin.
- Relaxing `authorize_store_mutation`'s primary-#0 refusal would weaken the
  fail-closed ownership contract for every caller, not just link maintenance.
- Writing to a numbered workspace clone ties durable host state to an evictable lease.

Cost: a second on-disk clone per document sidecar role per project, and machine writes
become visible in the primary only after auto-sync runs.

Reopen condition: if hidden host-owned clones stop being materializable on demand, or
if the ownership contract gains a first-class machine lane into primary-nested clones.

Implementing code: `src/sase/sdd/_artifact_link_machine_store.py`
(`resolve_machine_artifact_link_store`), `AccessKind.HOST_OWNED_SIDECAR` and
`_hidden_sidecar_machine_context` in `src/sase/workspace_provider/`, and the
`project.primary_sidecar_link_dirt` doctor check.

Link it to [[decisions/...]] neighbors as appropriate and reference the epic plan
`plan:202609/machine_link_mutations_off_primary.md`.

## Notes

[2026-09-26T12:31:08Z · sase-1ae.3] Verified sase memory read decisions:machine-link-writes-off-primary renders claim/why/cost/reopens; sase memory init --check clean; implementation refs exist in tree

## Lineage

```mermaid
flowchart TD
    n0["sase-yd: Record a decisions-web strand for the machine artifact-link write lane (hidden host-owned clones, never the primary) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Audit pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][2] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-1ae.3][3] | Phase sase-1ae.3 needs decision bead scope | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ae.3/README.md

<!-- sase:referenced-by:end -->
