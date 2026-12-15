# Bead: sase-19d — test\_sudo\_local\_flow\_never\_persists\_canary\_credentials flakes under the full just check lane, passes in isolation

[Bead Pages](../README.md) / sase-19d

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17m.5.1.6.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17m.5.1.6.5.land.md) · **Size:** large
**Created:** 2026-09-25 12:08:14 EDT · **Closed:** 2026-11-27 10:09:28 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15h][1] | adjacent sudo-under-parallel flake in sase-core sudo_runner; different node and repo, shared load-sensitive sudo path |
| related | [bead:sase-1gh][2] | Sibling canary node in tests/test_sudo_acceptance_credentials.py; different assertion and node id |
| related | [bead:sase-ct][3] | retired umbrella for full-parallel/pass-isolation flakes; close reason forbids +1 and routes this shape to a node-specific task |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15h/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gh/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-17m.5.1.6.5.1 (PROPOSED FOLLOW-UP #1) while landing the retry-session visual repair. Details are in the flake report below.

---

\## Flake report

- **Test:** `tests/test_sudo_acceptance_credentials.py::test_sudo_local_flow_never_persists_canary_credentials`
- **Repro:** `just check`

On 2026-09-25, sase-17m.5.1.6.5.1 ran just check and the full suite reported 47365 passed with 3 load-flaky failures. This node was one of them. The same node then passed in isolation on that unchanged tree. Fail rate was not measured; no serial root-cause repro was attempted. The change under verification was a retry-session visual query/golden repair and cannot touch sudo credential persistence.

Do not +1 retired umbrella sase-ct. Re-measure with just test-contention.

## Notes

[2026-11-27T15:09:28Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: Fixed by 8959b0e6fc (2026-10-13, sase-1kl.1). It makes the canary credential-length check digit-bounded and ignores inherited env, so random digits can no longer false-match (tests/_sudo_acceptance_helpers.py _contains_sensitive_token). sase-1kl.1's notes #2/#3 list sase-19d as resolved, but the bead was never closed. The only later failure records are 3 broken-tree runs with about 2,310 failures each.

## Lineage

```mermaid
flowchart TD
    n0["sase-19d: test_sudo_local_flow_never_persists_canary_credentials flakes under the full just check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1g4.1.1.4--5][1] | Need the candidate sudo canary flake report | 1 |
| read-by | [agent:sase-1kl.1][2] | Need current task scope to identify which fixes this phase resolves | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1g4.1.1.4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kl.1/README.md

<!-- sase:referenced-by:end -->
