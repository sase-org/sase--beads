# Bead: sase-260.1.1 — Match configured projects to this machine's records

[Bead Pages](../README.md) / [sase-260.1](sase-260.1.md) / sase-260.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.1` · **Size:** medium
**Created:** 2026-12-27 15:46:08 EST · **Closed:** 2026-12-28 02:30:10 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-290][1] | Note 2 there holds the original observation |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-290/README.md

<!-- sase:links:end -->

## Description

core: expose project matching and automatic add checks through PyO3 and describe first launch in editor hovers.

## Notes

[2026-12-28T06:46:58Z · sase-260.1.1] Integration for config/setup after the planned pin update: the three sase_core_rs bindings accept one schema_version 1 dict. match_configured_projects({entries, records}) returns rows in entry order with status, record_index, project_key, name, aliases, extra_spellings, skipped_aliases, message and hint. Pass name/repo/aliases and target or parse_error. Records take key, name, aliases, state, launchable, workflow_type, normalized workspace_dir and origin_identity (observed only, null if absent, empty string if unparseable). Never pass a discovery.record_identity_keys fallback as an origin. Use match_project_onboarding_record({target, records}) in facts._matching_record for the same index and blocker. Under apply locks check_automatic_project_add takes fresh entries and records, expected {name, workflow_type, identity_key, project_key}, requires_management, remote and local_managed and returns record_index and blocker. Stop on a blocker before effects. Keep the normal planner remote and checkout checks and verify the local marker after clone.

[2026-12-28T07:29:46Z · sase-260.1.1] PROPOSED FOLLOW-UP: Preserve completed check outcomes when the tool run store is busy — sase-core run 1ac9a4977bdf7ee435004d10f4d00d57 exited 0 (succeeded 534370ms) and retained logs show zero failures and script tests OK, but SQLite extended_code=5 prevented recording and sase tool show reconciled it as lost, wrapper_lost. Triage also looked for tests/reproducible_flake_baseline.txt absent in sase-core at 0e5a6694.

[2026-12-28T07:30:10Z · sase-260.1.1] Verified all five configured-project outcomes, origin/provider/path conflicts, case folding, alias and key allocation, locked automatic-add blockers, PyO3 round trips and first-launch editor hover/completion text in sase-core. Focused tests and full sase tool run check exited 0 (1ac9a4977bdf7ee435004d10f4d00d57). Retained logs confirm zero test failures and script tests OK despite the ledger issue in note 2. No epic symbols remain. Python facade and pin are assigned to the config phase.

## Dependencies

- **Blocks:** [sase-260.1.2](sase-260.1.2.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.1/README.md) | [sase-260.1.1](sase-260.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1803e80`](https://github.com/sase-org/sase-core/commit/1803e804f4964265a52da8671d293d70d567295f) | feat(project-onboarding): match configured projects and guard automatic adds | [sase-260.1.1](sase-260.1.1.md) | 2026-12-28 02:30:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-260.1.1][1] | Confirm the integration note, phase status and review decisions before final verification | 3 |
| read-by | [agent:sase-260.1.2][2] | Verify the predecessor phase matching API and landing evidence | 1 |
| read-by | [agent:sase-260.1.5][3] | See what earlier phases landed and noted | 1 |
| read-by | [agent:sase-260.1.6][4] | Check earlier phase notes for the API I build on | 1 |
| read-by | [agent:sase-26s.1.land][5] | Landing sase-26s.1: is the red TUI import budget already recorded | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->
