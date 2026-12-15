# Bead: sase-96.4 — Give production sase temp files a cleanup path

[Bead Pages](../README.md) / [sase-96](README.md) / sase-96.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-96.4` · **Size:** small
**Created:** 2026-07-25 08:15:39 EDT
**Plan:** [202607/tmp\_space\_exhaustion.md](https://github.com/sase-org/sase--plans/blob/main/202607/tmp_space_exhaustion.md)

## Description

'Give production sase temp files a cleanup path' section: audit the mkstemp/mkdtemp/NamedTemporaryFile call sites in src/sase that land in the default system temp dir and ensure each one removes its artifact on both success and failure.

## Notes

[2026-07-25T13:45:43Z · bryanbugyi34@gmail.com] COMMIT: e664727d8

[2026-07-30T22:16:11Z · bryanbugyi34@gmail.com] [2026-07-25T13:44:08Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented managed SASE temp cleanup paths for production temp artifacts: xprompt catalog output now uses ~/.sase/tmp (or SASE_TMPDIR) with atomic PDF replacement and same-dir HTML scratch cleanup; SDD commit message files are removed in a finally path; editor/viewer/wrapper/handoff/workflow fallback temps now use managed SASE temp roots and missing cleanup gaps were closed. Added regressions for catalog placement, SDD message cleanup, Tasks pane editor cleanup, and local-xprompt handoff placement. Verification: targeted cleanup tests passed; just check passed.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-96.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-96.4/README.md) | [sase-96.4](sase-96.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c3316b7`](https://github.com/sase-org/sase/commit/c3316b71948506cebdb15da499b171f02d1ce584) | fix: clean up production temp artifacts (sase-96.4) | [sase-96.4](sase-96.4.md) | 2026-07-25 09:45:48 EDT |
