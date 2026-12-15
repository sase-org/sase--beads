# Bead: sase-1a4 — Credit bead reopens to the acting reopener instead of the creator

[Bead Pages](../README.md) / sase-1a4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-19p.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-19p.land.md) · **Size:** medium
**Created:** 2026-09-25 21:17:46 EDT · **Closed:** 2026-11-17 11:04:25 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15a][1] | Both correct agent actor identity in bead events; 15a globalizes names while this task fixes reopen event ownership. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15a/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase sase-19p.1 note #1 while implementing agent-close attribution. This is an independent, out-of-scope attribution defect; epic sase-19p fixes close events only.

In sase-core `crates/sase_core/src/bead/mutation/close_remove.rs`, `open_issue` appends `IssueOpened` with `&issue.created_by` and `reopen_closed_ancestors` appends each ancestor's `IssueOpened` with `&ancestor.created_by`. The API has no acting-reopener parameter. The touch index maps `IssueOpened` to `reopened` by the envelope actor, so the bead creator gets credit for a different agent's reopen. Ancestor creators are likewise credited when reopening cascades.

Reproduce in a temporary bead store: create a bead as agent A, close it, reopen it as agent B, refresh the touch index, then compare `sase bead history` and `sase bead touched --json` for both agents. The opened event and `reopened` touch name A. Include a closed parent and child to cover automatic ancestor reopening. Pass the acting reopener through the Rust mutation and binding, Python CLI, and any other agent-facing call path; human actions should fall back to the store owner. Add regression tests for direct and ancestor reopens. This source was rechecked on sase-core HEAD 9d049aa during sase-19p landing.

---

\## Bug

- **Location:** `crates/sase_core/src/bead/mutation/close_remove.rs:open_issue,reopen_closed_ancestors`

Agent B reopens a bead created by A; IssueOpened actor and the touch-index reopened verb are attributed to A. Closed ancestor reopens similarly credit the ancestor creator.

Agent history and Context Beads rows falsely credit creators with reopens performed by another agent.

## Notes

[2026-11-17T16:04:25Z · 1dg] Backlog triage: fixed by sase-core 28159925 "feat(bead): thread opener actor through core open mutation" plus a6fe55c1be "feat(bead): record acting opener and skip no-op reopen" (sase-1rg.10); run_open stamps the acting opener, including ancestor reopens.

## References

- file:explicit:de36399b1d1123473fa3ec0f

## Lineage

```mermaid
flowchart TD
    n0["sase-1a4: Credit bead reopens to the acting reopener instead of the creator [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-19p.4.land][1] | Need follow-up bead status | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-19p.4.land/README.md

<!-- sase:referenced-by:end -->
