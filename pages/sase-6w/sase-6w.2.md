# Bead: sase-6w.2 — FAMILY MEMBERS section and fold-aware family detail

[Bead Pages](../README.md) / [sase-6w](README.md) / sase-6w.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6w.2`
**Created:** 2026-07-18 17:47:40 EDT
**Plan:** [202607/member\_roster\_sections.md](https://github.com/sase-org/sase--plans/blob/main/202607/member_roster_sections.md)

## Description

'Phase 2: Family panel' section: render the FAMILY MEMBERS roster at the top of the family container detail and make every family detail section respond to all three fold levels.

## Notes

[2026-07-18T22:49:33Z · bryanbugyi34@gmail.com] COMMIT: 8072d1a49

[2026-07-30T22:05:12Z · bryanbugyi34@gmail.com] [2026-07-18T22:46:54Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the FAMILY MEMBERS numbered roster and jump-map publication for standalone and clan-nested family containers; added panel/per-section folds for prompt, reply, output variables, workflow variables, context lanes, slow tools, and errors; collapsed family prompt/reply rendering avoids content reads and reuses cached digests after preview. Added focused roster, fold-level, override, no-read, and notification coverage. Static/project gates and the related 313-test prompt-panel suite pass. Full just check passes all nonvisual tests; PNG mismatches are intentionally deferred to epic phase 4 (sase-6w.4).

## Dependencies

- **Depends on:** [sase-6w.1](sase-6w.1.md) ✓ · ⧖ 2026-07-18
- **Blocks:** [sase-6w.3](sase-6w.3.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6w.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6w.2/README.md) | [sase-6w.2](sase-6w.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e6d49ae`](https://github.com/sase-org/sase/commit/e6d49ae6a291fa0b8ebbe23e1f1e579f9ddde9f6) | feat(tui): add fold-aware family detail panels (sase-6w.2) | [sase-6w.2](sase-6w.2.md) | 2026-07-18 18:49:42 EDT |
