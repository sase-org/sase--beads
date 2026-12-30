# Bead: sase-252.1.11 — Guide and the reboot alias

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.11` · **Size:** small
**Created:** 2026-12-26 11:37:13 EST · **Closed:** 2026-12-29 22:40:42 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

switch: write the rebooting guide in the docs and point the reboot alias on athena at sase reboot.

## Notes

[2026-12-30T02:18:34Z · sase-252.1.11] Completed phase switch: (1) wrote docs/guides/rebooting-a-machine.md covering planned restarts (CLI and TUI), what comes back after planned/unplanned restarts, continuing paused agents, reboot.recover_agents and reboot.continue_after_unplanned, and bypassing SASE via sudo reboot when broken; added it to docs/guides/index.md and mkdocs.yml and linked it from docs/reference/agents/service-host.md, docs/reference/automation/monitors.md, docs/reference/automation/monitor-operations.md, docs/reference/automation/reboot-recovery.md, and docs/guides/recover-interrupted-agent.md; regenerated docs/README.md and docs/llms.txt via just fix. (2) Verified sase-252.1.10 passed all three VM restarts (83/83 checks, no row failed) and reboot_alias=yes; updated chezmoi home/dot_config/aliases.sh so reboot runs sase reboot on athena via a shell function (keeping sudo reboot direct despite alias sudo='sudo -E ') while other machines keep alias reboot='sudo reboot', with bashunit coverage in tests/bash/reboot_alias_test.sh. Verified: just fix, just docs-lint (0 errors), just docs-check (mkdocs build --strict + 3312 URLs + blog fixture), just _lint-patch-stitch-terminology, just fmt-docs-check, just docs-gen-check; in chezmoi: bashunit on reboot_alias_test.sh, agent_alias_guard_test.sh, clipboard_helpers_test.sh, zshrc_portability_test.sh, zshrc_ssh_agent_test.sh (26/26 passed, 97 assertions), shellcheck, just fmt-md-check, just lint-keep-sorted. epic-symbols for sase-252.1.11 is empty. Final just check verification handed to prepared-completion monitor with bead_action=close on sase and keep on chezmoi. After the chezmoi commit lands, run 'chezmoi update -a --force' on athena to apply the updated aliases.sh.

[2026-12-30T03:40:42Z · sase-252.1.11--mon-0] Closed by explicit `sase stitch create -B close` after create_commit landed cf821f3a8d ("docs(reboot): add rebooting-a-machine guide and cross-links"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.11` if more work remains.

## Dependencies

- **Depends on:** [sase-252.1.10](sase-252.1.10.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.9](sase-252.1.9.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.11](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.11.md) | [sase-252.1.11](sase-252.1.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cf821f3`](https://github.com/sase-org/sase/commit/cf821f3a8d6942c1fac776b60d1d7e0887ddb3c3) | docs(reboot): add rebooting-a-machine guide and cross-links | [sase-252.1.11](sase-252.1.11.md) | 2026-12-29 22:38:57 EST |
| chezmoi | [`chezmoi@b577c9f`](https://github.com/bbugyi200/dotfiles/commit/b577c9f7257038408910ed595ac42e9405566596) | feat(shell): route reboot to sase reboot on athena | [sase-252.1.11](sase-252.1.11.md) | 2026-12-29 22:41:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 1 |
| read-by | [agent:sase-252.1.5.1.land][2] | Check whether the guide follow-up is already that phase's scope | 1 |
| read-by | [agent:sase-252.1.9.1.land][3] | Where the follow-ups could go | 1 |
| read-by | [agent:sase-252.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
