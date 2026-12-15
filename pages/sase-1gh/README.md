# Bead: sase-1gh — test\_sudo\_runner\_invocation\_keeps\_canary\_out\_of\_process\_argv\_and\_env flakes under full just check

[Bead Pages](../README.md) / sase-1gh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1g4.1.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1g4.1.1.land.md) · **Size:** large
**Created:** 2026-10-05 01:18:26 EDT · **Closed:** 2026-10-26 13:59:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-19d][1] | Sibling canary node in tests/test_sudo_acceptance_credentials.py; different assertion and node id |
| related | [bead:sase-1g4.1.1.4][2] | Proposing phase note #5 |
| related | [bead:sase-j7][3] | sase-j7 note #86 records this full-lane/pass-isolation observation; not confirmed process-global |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19d/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g4/sase-1g4.1.1.4.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1g4.1.1.4 note #5 during surface verification of epic sase-1g4.1.1.

just check ToolRun 5f4761a962676903e627a36a4d0b5365 failed this node under the 14-worker lane with AssertionError: credential length leaked into process metadata (canary length 8119 in /proc environ). Isolation pytest of the same node passed (0.34s call). Fail rate was not measured beyond that one full-lane failure and one isolation pass. The surface diff does not touch sudo.

Ready sibling sase-19d is a different node in the same file (test_sudo_local_flow_never_persists_canary_credentials). Do not +1 retired umbrella sase-ct. sase-j7 note #86 already records this observation; it is not a confirmed process-global leak, so this stays node-specific.

---

\## Flake report

- **Test:** `tests/test_sudo_acceptance_credentials.py::test_sudo_runner_invocation_keeps_canary_out_of_process_argv_and_env`
- **Repro:** `just check`

Proposed by sase-1g4.1.1.4 note #5 during surface verification of epic sase-1g4.1.1.

just check ToolRun 5f4761a962676903e627a36a4d0b5365 failed this node under the 14-worker lane with AssertionError: credential length leaked into process metadata (canary length 8119 in /proc environ). Isolation pytest of the same node passed (0.34s call). Fail rate was not measured beyond that one full-lane failure and one isolation pass. The surface diff does not touch sudo.

Ready sibling sase-19d is a different node in the same file (test_sudo_local_flow_never_persists_canary_credentials). Do not +1 retired umbrella sase-ct. sase-j7 note #86 already records this observation; it is not a confirmed process-global leak, so this stays node-specific.

## Notes

[2026-10-26T17:59:19Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 8959b0e6fc (10-13, sase-1kl.1) matches the credential-length canary only on digit boundaries and only in env entries the child changed, removing the '8119 in /proc environ' false positive; last failure 10-10.

## +1 Evidence

> **+1** by `sase-1j6.land` · 2026-10-09 23:14:20 EDT
> **Observed since:** 2026-10-09 22:19:16 EDT
>
> sase-1j6 land check run 1cf7efd448d1a406baca9f3dc6a33bd4 on master 05bab368af (2026-10-09): failed under the scoped test lane, passed 3/3 in isolation at HEAD and at the pre-epic base 70c51adbdd.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gh: test_sudo_runner_invocation_keeps_canary_out_of_process_argv_and_env flakes under full just check [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kl.1][1] | Need current task scope to identify which fixes this phase resolves | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kl.1/README.md

<!-- sase:referenced-by:end -->
