# Bead: sase-104 — Bound agent.cleanup requests that serialize the entire fleet corpus

[Bead Pages](../README.md) / sase-104

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zn.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zn.land.md) · **Size:** large
**Created:** 2026-09-12 17:17:26 EDT · **Closed:** 2026-09-20 15:58:44 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nb][1] | Different serialization failure at the same cleanup boundary; sase-104 concerns oversized corpus payloads |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nb/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY sase-zn.4 note 1; independently reproduced by sase-zn.land on 2026-09-12 at e498ce822, after proc runtime retention landed. Of 121 retained operation-request.json files, eight exceed 1 MiB; the largest is 12,931,369 bytes. Its agent.cleanup payload carries 7,418,714 bytes of compact-JSON agents_with_children and 1,978,823 bytes of dismissed_identities. The source serializes the complete in-memory corpus in _kill_procs.py and related cleanup producers, then ops/commands/agent.py rehydrates it. This is pre-existing durable argv producer behavior (0835b38d2), not subprocess stdout. Design a bounded cleanup request that preserves family/related-agent resolution, transaction recovery, and dismissal correctness without copying the entire unrelated fleet and dismissed corpus for one action. Runtime retention is already covered by sase-zw.3/e498ce822; preserve it and do not duplicate it. Shared planning/selection and wire behavior belong in Rust. Size large because request ownership, compatibility, and replay need a design pass. All-status task searches, recent-task sweep, and active epic review found no duplicate payload-minimization owner.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agents/_kill_procs.py; cleanup payload producers; src/sase/ops/commands/agent.py`

Read-only: enumerate ~/.sase/procs/runtime/*/operation-request.json by stat size and inspect only operation and serialized field lengths. The audit found agent.cleanup at 12,931,369 bytes with agents_with_children 7,418,714 bytes and dismissed_identities 1,978,823 bytes. In an isolated large-fleet fixture, submitting a single-agent cleanup serializes the whole supplied fleet.

Each cleanup copies and persists megabytes of unrelated fleet state, adding synchronous preparation work and avoidable allocation/disk cost despite bounded stdout and runtime retention.

## References

- file:explicit:02de8d015400f55bd6267c43

## Lineage

```mermaid
flowchart TD
    n0["sase-104: Bound agent.cleanup requests that serialize the entire fleet corpus [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:12g][1] | Compare corpus-sized cleanup request defect with newly reproduced nested view serialization failure | 1 |
| read-by | [agent:9b][2] | Determine whether audit issues are already being addressed by existing epics/phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md

<!-- sase:referenced-by:end -->
