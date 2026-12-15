# Bead: sase-yt — Persistent SASE gateway services on Athena and Apollo

[Bead Pages](../README.md) / sase-yt

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ar.f0.f1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ar.f0.f1.md) · **Assignee:** `sase-yt.land`
**Created:** 2026-09-09 08:23:12 EDT · **Closed:** 2026-09-09 09:35:38 EDT
**Plan:** [202609/persistent\_gateway\_services.md](https://github.com/sase-org/sase--plans/blob/main/202609/persistent_gateway_services.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/persistent_gateway_services.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/persistent_gateway_services.md

<!-- sase:links:end -->

## Description

Athena and Apollo run their loopback-only SASE gateways from enabled, durable, chezmoi-managed user services that survive process failure and host restart without disrupting the existing Tailscale Serve endpoints or Apollo enrollment.

## Notes

[2026-09-09T13:35:38Z · sase-yt.land--1] LANDING VERIFIED: Reviewed the epic record, linked plan, both closed phases, and every child note. Source/commit verification: chezmoi commit 287bcd328 adds only the Athena/Apollo-gated .chezmoiignore rule and the 13-line user unit; the unit uses the stable uv-tool gateway, binds only 127.0.0.1:7629, shares %h/.sase, wants/starts after network-online.target, restarts on failure after 5s, and installs under default.target. systemd-analyze --user verify passes, the linked chezmoi tree is clean, and its full just check passes. Live recheck on 2026-09-09 confirms Athena and Apollo services are enabled, active/running, loaded from ~/.config/systemd/user/sase-gateway.service, linger-backed, and each owns the sole loopback 7629 listener; Apollo proof service is inactive. Both local health endpoints and both cross-tailnet HTTPS health probes return healthy sase_gateway protocol 1, and both installed unit hashes equal the committed source. Phase .2 also recorded successful explicit restart checks and authenticated Apollo hello without changing credentials. Post-start drift: reviewed main commits 1852f091a (xprompt alias completion) and a1b08d06c (artifact-sidecar preservation), including their source diffs; neither overlaps, duplicates, or should consume gateway supervision. Chezmoi has no post-287bcd32 drift. Verification monitor p42rjgz2v8xf passed every format/lint/SASE/committed-plan stage and all 39,956 tests with 14 skips and zero global leak poisonings. It exited only at the pre-existing test-cost budget defect: three aggregate CPU causes narrowly exceeded tolerance. This epic adds no SASE tests or ACE/parser/pilot code; the exact recording is file:explicit:cfdd2c7e9c2bc6a7137a14d8 and independent evidence was added as +1 #6 to existing ready task sase-xc, with no budget change or redundant task. FOLLOW-UP DISPOSITIONS: (1) sase-yt.2 note #1, missing dispatch.machines.apollo for sase machine status, remains reproducible but predates and is independent of gateway supervision. Duplicate/recent-task searches found no standalone match; it is recorded on causal active remote-dispatch epic sase-xe.16.11 note #2 for phase .11.5 to restore durably, so no task was created. (2) The non-failing core-floor advisory is also unrelated: the two v0.32.53 checkpoint-recovery capabilities are already recorded on causal active epic sase-yh note #3, while the still-unpublished filter_model_alias_shortcut_entries capability is now recorded on causal active epic sase-ys note #1. Older tasks sase-wg and sase-xn concern distinct already-exceeded bindings, so neither was corroborated and no duplicate task was created. No unresolved issue caused by sase-yt remains, and epic-symbol inspection found no entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-yt.1](sase-yt.1.md) | Add the managed gateway unit | ✓ closed | small | 2026-09-09 | 0 | 0 |
| [sase-yt.2](sase-yt.2.md) | Deploy and verify both gateways | ✓ closed | small | 2026-09-09 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-yt: Persistent SASE gateway services on Athena and Apollo [closed]"]
    n1["sase-yt.1: Add the managed gateway unit [closed]"]
    n2["sase-yt.2: Deploy and verify both gateways [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.40.final][1] | Check prior wait_checks perf epic scope before filing dead-waiter bug | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.40.final/README.md

<!-- sase:referenced-by:end -->
