# Bead: sase-ko.4 — Enable the idle guard on bugyi\_chop\_ci\_watch

[Bead Pages](../README.md) / [sase-ko](README.md) / sase-ko.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.yx](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.yx/README.md) · **Assignee:** `sase-ko.4` · **Size:** xsmall
**Created:** 2026-08-12 16:00:20 EDT · **Closed:** 2026-08-12 16:53:50 EDT
**Plan:** [202608/chop\_agent\_runners\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202608/chop_agent_runners_guard.md)

## Description

ci-watch-idle: add `inhibit_if: {agent_runners: {max: 0}}` to the `ci_watch` chop in the chezmoi-managed config, refresh its description body, and verify the live runtime accepts and honors it.

## Notes

[2026-08-12T20:53:50Z · sase-ko.4] Added inhibit_if: {agent_runners: {max: 0}} to ci_watch in chezmoi's sase_athena.yml, refreshed its description, and committed+applied via chezmoi update -a --force. Verified live: sase axe chop doctor was OK with the guard wired (provenance chezmoi overlay) only after upgrading the installed sase-core-rs 0.26.5->0.26.6 (published core-guard support the local tool hadn't picked up yet, within the existing >=0.26.5,<0.27.0 pin); before the upgrade doctor correctly failed closed with unknown_guard_provider. sase axe chop run ci_watch executed normally with the machine idle, and -f/--force is available to bypass the guard for manual runs.

## Dependencies

- **Depends on:** [sase-ko.2](sase-ko.2.md) ✓ · ⧖ 2026-08-12
