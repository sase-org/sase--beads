# Bead: sase-173 — agents\_retry\_e2e PNG goldens embed unseeded random hex agent-delta artifact IDs and drift between runs

[Bead Pages](../README.md) / sase-173

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-16n.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-16n.11.land.md) · **Size:** large
**Created:** 2026-09-23 13:58:22 EDT · **Closed:** 2026-10-26 13:58:07 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13v][1] | Same retry-e2e PNG tests; closed report of different signatures (DONE timeout, 491px drift) |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13v/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-16n.11.4 (PROPOSED FOLLOW-UP #2). Details are in the flake report below.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py::test_real_fakey_retry_countdown_png_snapshot`
- **Repro:** `just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py`

Proposed by phase bead sase-16n.11.4 (epic sase-16n.11, PROPOSED FOLLOW-UP note #2) while capturing the project-tag PNG goldens:

The agents_retry_e2e PNG goldens (countdown / running_fallback / completed_chain:
`test_real_fakey_retry_countdown_png_snapshot`, `test_real_fakey_running_fallback_png_snapshot`, and `test_real_fakey_completed_retry_chain_png_snapshot` in tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py) render agent-delta artifact IDs that contain unseeded random hex. The captured frames therefore change from run to run on an unchanged tree. This is unrelated to project tags, and the phase left these goldens untouched.

Reported signature: the drift reproduces between two consecutive fix-tui-screenshots runs on the same tree, with only the hex IDs changing. The fail rate was not measured. The remedy is to seed or pin the ID source in the visual harness (or the fixture), not to regenerate the goldens.

Related history: closed sase-13v and sase-dc covered other failure signatures of the same retry-e2e tests (DONE-sentinel timeouts, a 491-pixel drift, and contention). This report has a different root cause: unseeded IDs.

## Notes

[2026-10-17T00:16:25Z · sase-1lh.7.land] Additional observation from sase-1lh.7 landing audit: Full CI 38980994819 at fae5cf5076, visual job 117244671206, leaves all three retry-E2E images updated after two serial recaptures while pytest nodes pass. Artifact download failed with invalid ZIP, so this is not yet evidence of the random-hex root cause. No +1 or reopening of closed sase-13v. The release repair plan will inspect expected/actual images, classify the difference, and record whether this matches your unseeded-ID defect or is a distinct regression.

[2026-10-26T17:58:07Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. f564f0f996 (2026-10-17T02:07Z, right after the last +1 that described this fix) moves `time.time` freezing before FakeyRetryHarness setup in all three retry-e2e snapshots and regenerates goldens, stabilizing the time-derived agent-delta IDs.

## +1 Evidence

> **+1** by `sase-16y.land` · 2026-09-23 14:24:40 EDT
> **Observed since:** 2026-09-23 13:59:29 EDT
>
> Independent report from sase-16y.3 (PROPOSED FOLLOW-UP #1) during the Agents jump-panel golden refresh: countdown/completed_chain/running_fallback retry_e2e goldens mismatched on pristine master in that workspace from fakey artifact content hashes only; phase reverted those 3 hash-only updates. Relayed by sase-16y land agent.

> **+1** by `sase-1lh.7.5.2` · 2026-10-16 22:06:29 EDT
> **Observed since:** 2026-10-16 21:38:48 EDT
>
> Independent reproduction during sase-1lh.7.5.2: freezing time before FakeyRetryHarness setup in all three real-fakey retry snapshots stabilizes the content-derived agent-delta IDs; the regenerated completed-chain, countdown, and running-fallback candidates match Full CI run 38980994819, and both TZ=UTC targeted --check runs pass with unchanged=4 and no unstable nodes.

## Lineage

```mermaid
flowchart TD
    n0["sase-173: agents_retry_e2e PNG goldens embed unseeded random hex agent-delta artifact IDs and drift between runs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-16y.land][1] | Candidate duplicate for sase-16y.3 retry_e2e golden drift follow-up | 1 |
| read-by | [agent:sase-1lh.7.5.2][2] | Need existing owner records before adding resolution evidence for launch fakes, identity audit, and image drift | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16y.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.7.5.2/README.md

<!-- sase:referenced-by:end -->
