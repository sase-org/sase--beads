# Bead: sase-7i.5 — Stale-state recovery and end-to-end verification

[Bead Pages](../README.md) / [sase-7i](README.md) / sase-7i.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7i.5`
**Created:** 2026-07-19 13:20:20 EDT · **Closed:** 2026-07-19 15:33:38 EDT
**Plan:** [202607/fix\_toobig\_split\_chop\_dedupe.md](https://github.com/sase-org/sase--plans/blob/main/202607/fix_toobig_split_chop_dedupe.md)

## Previously Closed

> ↺ Closed 2026-07-19T19:29:04Z · (unrecorded)
>
> (none)
>
> Reopened 2026-07-19T19:30:11Z by a status update

## Description

'Stale-state recovery and end-to-end verification' section: clear the poisoned toobig_split seen state on the host, exercise a real chop run end-to-end, and confirm agents launch for currently oversized files while inhibit_if and dedupe still behave correctly.

## Notes

[2026-07-19T19:34:07Z · bryanbugyi34@gmail.com] COMMIT: e2986ea40

[2026-07-30T22:08:37Z · bryanbugyi34@gmail.com] [2026-07-19T19:33:35Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Host recovery and live verification completed 2026-07-19. Updated the dev uv-tool runtime to sase 09f9151b6 and rebuilt sase-core-rs from c1f46f1. Initial relink evidence: scheduled run 20260719T135609_016224 evaluated 22 proposals, skipped genuine duplicates, relinked transitive waits, and launched 12 agents. Fixed-runtime failure/retry evidence: run 20260719T151858_469614 persisted dedupe keys for 4 launches; after terminal failures its lifecycle logged Released 4 once-per key(s), and dry run 20260719T153037_125973 accepted all 4 keys again with relinked waits. Removed the poisoned 64-entry seen.json. Clean real run 20260719T153143_284346 then accepted all 21 currently oversized files, launched 21 agents, persisted 21 unique keys, and produced a complete serialized wait chain. Immediate CLI rerun was blocked as already running; direct preflight returned skip: inhibited by active agent split_file.tests.test_vcs_log_resolve.a9029207-1 in hood split_file. sase axe chop doctor status: OK (all checks). Parent epic sase-7i intentionally left open.

## Dependencies

- **Depends on:** [sase-7i.1](sase-7i.1.md) ✓ · ⧖ 2026-07-19
- **Depends on:** [sase-7i.2](sase-7i.2.md) ✓ · ⧖ 2026-07-19
- **Depends on:** [sase-7i.3](sase-7i.3.md) ✓ · ⧖ 2026-07-19
- **Depends on:** [sase-7i.4](sase-7i.4.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.fb](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.fb.md) | [sase-7i.5](sase-7i.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d8b67d6`](https://github.com/sase-org/sase/commit/d8b67d602c0df6f4c2c7d26f845ec85dad3bc10e) | feat: support agent families as fork sources (sase-7i.5) | [sase-7i.5](sase-7i.5.md) | 2026-07-19 15:34:17 EDT |
