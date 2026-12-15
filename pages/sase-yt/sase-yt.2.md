# Bead: sase-yt.2 — Deploy and verify both gateways

[Bead Pages](../README.md) / [sase-yt](README.md) / sase-yt.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ar.f0.f1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ar.f0.f1.md) · **Assignee:** `sase-yt.2` · **Size:** small
**Created:** 2026-09-09 08:23:14 EDT · **Closed:** 2026-09-09 08:41:56 EDT
**Plan:** [202609/persistent\_gateway\_services.md](https://github.com/sase-org/sase--plans/blob/main/202609/persistent_gateway_services.md)

## Description

rollout-services: apply the landed unit on Athena and Apollo, replace the transient proof service, and verify restart-safe health.

## Notes

[2026-09-09T12:40:43Z · sase-yt.2] PROPOSED FOLLOW-UP: restore managed dispatch alias for apollo — `sase machine status apollo -j` cannot run from Athena because `dispatch.machines` is empty in the loaded config, even though the existing `fleet:apollo` credential and catalog entry are present and Apollo gateway health is ok.

[2026-09-09T12:41:56Z · sase-yt.2] rollout-services verified: Athena applied managed sase-gateway.service from landed chezmoi source after live source update was blocked by dirty dotfiles checkout, target unit matches source, service enabled/active/non-transient from ~/.config/systemd/user, loopback listener on 127.0.0.1:7629, local health ok, Apollo-to-Athena tailnet health ok, and explicit restart stayed healthy. Apollo ran /home/bryan/bin/chezmoi update -a --force to 287bcd32, target unit hash matched managed source, proof unit stopped before permanent service start, permanent service enabled/active/non-transient from ~/.config/systemd/user, sole loopback listener on 127.0.0.1:7629, proof inactive, local health ok, Athena-to-Apollo tailnet health ok, explicit restart stayed healthy, and direct fleet hello with existing fleet:apollo credential returned ok/hello ok for the pinned installation. Required literal 'sase machine status apollo -j' is blocked by missing dispatch.machines.apollo config; PROPOSED FOLLOW-UP recorded on this bead.

## Dependencies

- **Depends on:** [sase-yt.1](sase-yt.1.md) ✓ · ⧖ 2026-09-09
