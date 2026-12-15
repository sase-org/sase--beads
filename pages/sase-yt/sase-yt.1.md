# Bead: sase-yt.1 — Add the managed gateway unit

[Bead Pages](../README.md) / [sase-yt](README.md) / sase-yt.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ar.f0.f1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ar.f0.f1.md) · **Assignee:** `sase-yt.1` · **Size:** small
**Created:** 2026-09-09 08:23:13 EDT · **Closed:** 2026-09-09 08:30:10 EDT
**Plan:** [202609/persistent\_gateway\_services.md](https://github.com/sase-org/sase--plans/blob/main/202609/persistent_gateway_services.md)

## Description

provision-service: add and validate the host-scoped chezmoi source for the permanent user unit.

## Notes

[2026-09-09T12:30:10Z · sase-yt.1] Added chezmoi-managed user unit gated to athena/apollo only; verified systemd-analyze --user verify, chezmoi rendered unit contents, hostname-gated managed inclusion/exclusion, git diff scope, and dotfiles just check.

## Dependencies

- **Blocks:** [sase-yt.2](sase-yt.2.md) ✓ · ⧖ 2026-09-09
