# Bead: sase-26s.1.2 — Check processes on macOS without starting ps

[Bead Pages](../README.md) / [sase-26s.1](sase-26s.1.md) / sase-26s.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.plan.md) · **Assignee:** `sase-26s.1.2` · **Size:** medium
**Created:** 2026-12-28 15:53:18 EST · **Closed:** 2026-12-28 19:04:24 EST
**Plan:** [202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Description

process-checks: read process state, start time and boot time through macOS system calls, keeping the commands as a fallback.

## Notes

[2026-12-29T00:04:08Z · sase-26s.1.2] PROPOSED FOLLOW-UP: five tests in tests/project_onboarding/test_configured.py fail on clean master ca13106c9f — test_layers_and_repo_provenance, test_missing_catalog_cli_and_refresh, test_conflict_invalid_and_skipped_aliases, test_bare_git_remains_explicit_and_fields_override and test_project_config_cannot_redirect_parse_probe_or_checkout. At least the bare_git one fails because gh:org/code is "not recognized as a repository reference" with sase-github 0.2.12 installed. They fail identically with and without this phase (check run c8c7e23b033a053e3bad4938d07b41f2). Also reported in the notes of sase-252.1.8.1.2, .3 and .4.

[2026-12-29T00:04:15Z · sase-26s.1.2] PROPOSED FOLLOW-UP: two smaller macOS ps callers remain outside this phase — _process_start_token in src/sase/ace/patch/locking.py (its stored token is the text ps:<lstart>, so a change must keep matching old locks) and _pid_is_zombie in src/sase/axe/_process_stop.py. Neither is reached by the session poll; only worth doing if mac-rollout still sees ps starts from the idle TUI.

[2026-12-29T00:04:24Z · sase-26s.1.2] Added src/sase/core/darwin_process.py (proc_pidinfo with arg=1, sysctlbyname kern.boottime) and used it in process_identity.py and hooks/processes.py; ps/sysctl remain the fallback on EPERM, a short record or no library, and ESRCH starts no ps. Boot time is not cached. Verified on the Mac over SSH from a temporary copy (since removed; installed SASE untouched): 53 tests passed, including live, zombie, exited and root-owned processes against ps and a live_sessions() poll that starts no process; new and old identity strings matched for all 494 processes readable both ways. That Mac run predates merging sase-26r's additions to process_identity.py, which did not touch the changed functions. On Linux after the merge, sase tool run -k check passed every lint gate and 72840 tests; its only 5 failures reproduce identically on the clean base (see PROPOSED FOLLOW-UP).

## Dependencies

- **Blocks:** [sase-26s.1.5](sase-26s.1.5.md) ◐ · ⧖ 2026-12-28
- **Blocks:** [sase-26s.1.7](sase-26s.1.7.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26s.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.2/README.md) | [sase-26s.1.2](sase-26s.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`14c5437`](https://github.com/sase-org/sase/commit/14c543784c983e6ab5607f9af4e8a2f531331fff) | perf(process): check macOS processes without starting ps | [sase-26s.1.2](sase-26s.1.2.md) | 2026-12-28 19:05:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26s.1.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.2/README.md

<!-- sase:referenced-by:end -->
