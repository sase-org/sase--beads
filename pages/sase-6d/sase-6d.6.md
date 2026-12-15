# Bead: sase-6d.6 — Enabled projects and chezmoi home migration

[Bead Pages](../README.md) / [sase-6d](README.md) / sase-6d.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6d.6`
**Created:** 2026-07-16 12:38:11 EDT
**Plan:** [202607/canonical\_sase\_directories.md](https://github.com/sase-org/sase--plans/blob/main/202607/canonical_sase_directories.md)

## Description

Phase `enabled-project-home-migration` in approved epic plan `sase/repos/plans/202607/canonical_sase_directories.md`.

## Notes

[2026-07-16T18:27:27Z · bryanbugyi34@gmail.com] COMMIT: b826d77

[2026-07-30T21:59:02Z · bryanbugyi34@gmail.com] [2026-07-16T18:20:06Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Migrated actstat and bob-cli project config/memory to sase/, regenerated managed instructions (including canonical bob-cli cli_rules.md references), migrated the chezmoi project plus home xprompts/memory, applied the canonical home paths, and confirmed 75 generated provider skills were current. Fixed nested audited external repos inheriting the host checkout marker and added regression coverage. Validation: actstat just check, bob-cli just all, chezmoi just check, focused SASE tests, and full SASE just test pass (17,699 passed). just check reaches validation but reports the expected still-active sase-6d.5 project migration and primary chezmoi-source drift; no files owned by sase-6d.5 were changed.

[2026-07-30T21:59:08Z · bryanbugyi34@gmail.com] [2026-07-16T18:23:36Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: f27cccc29

[2026-07-30T21:59:12Z · bryanbugyi34@gmail.com] [2026-07-16T18:25:17Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: b6533814

[2026-07-30T21:59:16Z · bryanbugyi34@gmail.com] [2026-07-16T18:26:26Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 23de539

## Dependencies

- **Depends on:** [sase-6d.2](sase-6d.2.md) ✓ · ⧖ 2026-07-16
- **Depends on:** [sase-6d.3](sase-6d.3.md) ✓ · ⧖ 2026-07-16
- **Blocks:** [sase-6d.7](sase-6d.7.md) ✓ · ⧖ 2026-07-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6d.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.6/README.md) | [sase-6d.6](sase-6d.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8985b05`](https://github.com/sase-org/sase/commit/8985b05247d25a5994685c956868e28d12468271) | fix: isolate nested external repository identity (sase-6d.6) | [sase-6d.6](sase-6d.6.md) | 2026-07-16 14:23:46 EDT |
