# Bead: sase-20w.2 — Pin the core fixes and expose the active task launch to Bob

[Bead Pages](../README.md) / [sase-20w](README.md) / sase-20w.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ok](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ok.md) · **Assignee:** `sase-20w.2` · **Size:** medium
**Created:** 2026-12-19 08:42:25 EST · **Closed:** 2026-12-19 11:05:27 EST
**Plan:** [202612/bob\_launch\_status.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md)

## Description

host: advance the SASE core revision, verify the journal and session APIs, and expose a read-only check for the exact launch proc.

## Notes

[2026-12-19T16:05:18Z · sase-20w.2] PROPOSED FOLLOW-UP: Fix non-interactive git rebase --continue failures under GIT_EDITOR=false tracked by sase-200 — sase tool run check (9da5798eab07c500b5cacf0ebb986251) reported verdict no_new_failures (17 KNOWN on witness 2322004bc939a7f14a75dbde1951ed76; 18 failed, 67790 passed, 17 skipped across full suite); rerunning all 10 failing files with env -u GIT_EDITOR passed 73/73

[2026-12-19T16:05:27Z · sase-20w.2] Verified sase-core ratchet 00d5085a->2e0a4fa2 (ancestry from 2ac03224 confirmed) and rebuilt sase_core_rs 0.46.12; removed Status.CLOSED/IN_PROGRESS from done_marker_exists in _bead_task_triage_admission.py while keeping reservation settlement intact; added read-only launch_proc_status and is_task_launch_proc (with Justfile --epic-symbol keyed to sase-20w.3); extended triage admission, host_completion (real host_completion_verdict binding), task_launch, and approved_launch tests (117/117 passed); updated bead-approved-launch docs; just fix clean; full mypy 0 issues (6970 files); symvision clean; docs-lint/docs-check clean; sase tool run check 9da5798eab07c500b5cacf0ebb986251 verdict no_new_failures (67790 passed, 18 clean-base GIT_EDITOR=false rebase failures matching sase-200; 73/73 passed under env -u GIT_EDITOR).

## Dependencies

- **Depends on:** [sase-20w.1](sase-20w.1.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-20w.3](sase-20w.3.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20w.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md) | [sase-20w.2](sase-20w.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`23e1983`](https://github.com/sase-org/sase/commit/23e1983f94240011f9f7c2a6012900ecd3a76cff) | feat(bead): ratchet sase-core, refine launch proofs, and add launch\_proc\_status | [sase-20w.2](sase-20w.2.md) | 2026-12-19 11:07:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20w.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-20w.3][2] | Check prior host phase completion for bridge dependencies | 1 |
| read-by | [agent:sase-20w.3--esc_7821f207][2] | Check phase 2 output and host API contract | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.3.md

<!-- sase:referenced-by:end -->
