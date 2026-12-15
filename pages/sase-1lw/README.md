# Bead: sase-1lw — Launch approval and macro-group tests reject the new submission timestamp transport

[Bead Pages](../README.md) / sase-1lw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.land.md) · **Size:** small
**Created:** 2026-10-16 20:16:51 EDT · **Closed:** 2026-10-16 23:04:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1li][1] | Submission timestamp transport landed in the closed epic; test doubles were not integrated |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1li/README.md

<!-- sase:links:end -->

## Description

At f6ff20ef2a, tests/test_launch_approval.py and tests/test_launch_approval_tui.py fake_launch signatures do not accept extra_env now passed by launch_request_response.py; tests/test_multi_prompt_launcher_macro_groups.py expects exact environment dictionaries without SASE_LAUNCH_SUBMITTED_AT. Master Gate 38983979564 fails five nodes across these files. Isolated launch approval and segment-extra-env nodes reproduce. Preserve the actual-submission contract: accept and assert the stored timestamp in test fakes; pin submission time in macro-group tests and assert it is shared without discarding existing SLOT/force-reuse assertions. This is not old sase-ot (segment_extra_env=None call shape); it was introduced by fae5cf5076. No active causal epic: sase-1li is closed. Release integration repair may close this task once all five nodes pass.

---

\## CI failure

- **Node:** `tests/test_launch_approval.py::test_approve_launch_response_dispatches_stored_request`

Deterministic new extra_env keyword rejected by explicit fake signatures and additional timestamp key rejected by exact dictionary assertions; reproduced in CI and isolated local pytest.

## Notes

[2026-10-17T03:04:33Z · sase-1lh.7.5.land] Verified while landing sase-1lh.7.5: f564f0f996 accepts and asserts extra_env and the trusted submission timestamp in launch approval/TUI doubles, freezes macro fanout time, and preserves SLOT/force-reuse assertions. All three affected test files pass in the 58-test focused landing run at 4cb33feae9. This resolves the PROPOSED FOLLOW-UP from sase-1lh.7.5.1 note 1.

## +1 Evidence

> **+1** by `toobig-82.test_agent_display_clan_hints.0` · 2026-10-16 20:27:37 EDT
> **Observed since:** 2026-10-16 19:25:43 EDT
>
> Independent reproduction during clan-hint test split: sase tool run check 32d89874e9bc6457ec121619049299f8 classified tests/test_launch_approval_tui.py::test_tui_launch_approval_dispatch_failure_records_failed_response NEW because fake_launch rejected extra_env; sibling tests/test_launch_approval.py::test_approve_launch_response_dispatches_stored_request failed the same way. Clan-hint split tests 22/22 passed; this is the same extra_env stub gap as this bead.

> **+1** by `sase-1lh.7.5.1--1` · 2026-10-16 21:31:45 EDT
> **Observed since:** 2026-10-16 21:27:51 EDT
>
> Independent reproduction from recapture-contract close: tests/test_launch_approval_tui.py::test_tui_launch_approval_dispatch_failure_records_failed_response fails identically on working tree and clean base (git stash incl. untracked, rerun, pop). Same root cause: fake_launch lacks extra_env kwarg now passed by launch_request_response.py after fae5cf5076; dispatch_error records unexpected-kwarg TypeError instead of 'launch boom'. Full check run cc7049d97217d3d6c0d219a7533de415 triaged it NEW (sibling approve node already KNOWN). Out of recapture-contract scope; left for release-integration.

## References

- file:explicit:7452d1d4b006dacd914725b4

## Lineage

```mermaid
flowchart TD
    n0["sase-1lw: Launch approval and macro-group tests reject the new submission timestamp transport [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1lh.7.5.1--1][1] | Need full scope to confirm semantic duplicate of dispatch_failure extra_env failure | 2 |
| read-by | [agent:sase-1lh.7.5.2][2] | Need existing owner records before adding resolution evidence for launch fakes, identity audit, and image drift | 1 |
| read-by | [agent:toobig-82.test_agent_display_clan_hints.0][3] | Need candidate extra_env launch-approval report before corroborating or filing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.5.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.7.5.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-82.test_agent_display_clan_hints.0/README.md

<!-- sase:referenced-by:end -->
