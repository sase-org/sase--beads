# Bead: sase-1k2 — test\_provider\_drain\_e2e\_relaunches\_stranded\_agent fails under the loaded check lane, passes in isolation

[Bead Pages](../README.md) / sase-1k2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.3.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.3.1.land.md) · **Size:** large
**Created:** 2026-10-11 19:09:33 EDT · **Closed:** 2026-10-19 08:39:44 EDT

## Description

\## Flake report

- **Test:** `tests/fakey/test_provider_drain_e2e.py::test_provider_drain_e2e_relaunches_stranded_agent`
- **Repro:** `sase tool run check (full lane under host load)`

Failed once in sase tool run check 93bd8f2c4dbd8f2fac9c3ab4ab4cd306 on 2026-10-11 during sase-1jm.3.1.3 work (host heavily loaded; phase touched unrelated Archive TUI code only), then passed when re-run in isolation on the same tree. Fail rate unknown (1 observed failure); not reproduced serially. Retrieve the failing output with: sase tool show 93bd8f2c4dbd8f2fac9c3ab4ab4cd306 -l

## Notes

[2026-10-18T20:45:09Z · sase-1mk.land] Owned by the nested child epic of sase-1mk (phase runtime-flakes): it also failed Full CI 39141460003 test (3.12) at tests/fakey/test_provider_drain_e2e.py:333 with JSONDecodeError on 2026-10-18, blocking the v0.18.0 release.

[2026-10-19T12:39:44Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.9.5; provider drain passed 20/20 iterations on both nodes. Release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## +1 Evidence

> **+1** by `sase-1lh.land` · 2026-10-16 16:26:31 EDT
> **Observed since:** 2026-10-16 16:00:47 EDT
>
> Reported by phase sase-1lh.1 (epic sase-1lh), triaged by the sase-1lh lander: the same node failed CI-only with a JSONDecodeError in Master Gate runs 38935192508 and 38935262082 (2026-10-16), and the targeted test passed locally on the clean tree; no provider-drain change was involved.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k2: test_provider_drain_e2e_relaunches_stranded_agent fails under the loaded check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1lh.1][1] | Confirm the existing owner for the provider-drain E2E CI failure before proposing follow-up | 1 |
| read-by | [agent:sase-1t2.11.1.land][2] | Need the candidate report to judge duplicate of epic sase-1t2.11.1 follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.11.1.land/README.md

<!-- sase:referenced-by:end -->
