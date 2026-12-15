# Bead: sase-5n.5 — Phase 5: Re-Vendor pyvision Into SASE

[Bead Pages](../README.md) / [sase-5n](README.md) / sase-5n.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-5n.5`
**Created:** 2026-07-08 22:17:29 EDT
**Plan:** [202607/pyvision\_markdown\_pragmas.md](https://github.com/sase-org/sase--plans/blob/main/202607/pyvision_markdown_pragmas.md)

## Description

Replace the vendored SASE pyvision script with the updated chezmoi version using pyvendor.

## Notes

[2026-07-09T03:31:37Z · bryanbugyi34@gmail.com] COMMIT: 076745176

[2026-07-30T21:45:20Z · bryanbugyi34@gmail.com] [2026-07-09T03:28:07Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Re-vendored pyvision from chezmoi with pyvendor to tools/pyvision-260708 and updated SASE references. Privatized cli_common.BeadsLocation to _BeadsLocation after the new pyvision exposed it as an unused public implementation type. Validation: just _lint-pyvision passed; just test tests/test_bead/test_cli_resolution.py tests/test_sdd_beads.py passed. just check reached SASE validation and failed init --check because root memory/provider instruction files need regeneration; left those untouched because AGENTS.md/provider shim edits require explicit approval. Parent epic was not closed.

## Dependencies

- **Depends on:** [sase-5n.4](sase-5n.4.md) ✓ · ⧖ 2026-07-08
- **Blocks:** [sase-5n.6](sase-5n.6.md) ✓ · ⧖ 2026-07-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5n.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5n.5/README.md) | [sase-5n.5](sase-5n.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0767451`](https://github.com/sase-org/sase/commit/076745176b11757476355c271d57e59205bbfba7) | chore: re-vendor pyvision linter (sase-5n.5) | [sase-5n.5](sase-5n.5.md) | 2026-07-08 23:31:37 EDT |
