# Bead: sase-252.1.7.1.8 — Inspect a restart and resume paused agents

[Bead Pages](../README.md) / [sase-252.1.7.1](sase-252.1.7.1.md) / sase-252.1.7.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.md) · **Assignee:** `sase-252.1.7.1.8` · **Size:** medium
**Created:** 2026-12-27 15:08:35 EST · **Closed:** 2026-12-28 04:46:54 EST
**Plan:** [202612/reboot\_paused\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/reboot_paused_agents.md)

## Description

cli: expose status, JSON and single or bulk resume through the shared recovery service, update the settlement notice and keep bare reboot help-only.

## Notes

[2026-12-28T08:22:16Z · sase-252.1.7.1.8] PROPOSED FOLLOW-UP: Corroborates sase-252.1.7.1.2 note #1 on the 11 pre-existing test_rescue type errors — supplemental mypy on tests/workspace_provider/test_rescue/_helpers.py alone gives the identical diagnostics in unchanged _snapshot_capture_tests.py, test_bundles.py and test_worktree.py. This is outside the configured src check. Deduplicate with the earlier proposal.

[2026-12-28T09:46:33Z · sase-252.1.7.1.8] PROPOSED FOLLOW-UP: Review queued_model_alias in the tracked marker path audit — deduplicate with sase-264.1.2 note #11. Full check b77a07bceaa6c389433817e6c2cf0d67 marked test_tracked_marker_path_passing_sites_are_reviewed flaky, but the isolated audit on both this tree and a clean git archive of HEAD 15a1e04f50 reported exactly one extra context, src/sase/ace/tui/widgets/prompt_panel/_agent_model_pacing.py:queued_model_alias. Each isolated run had 1 failure and 1 pass.

[2026-12-28T09:46:54Z · sase-252.1.7.1.8] Implemented read-only reboot status and JSON, single and bulk in-place resume through shared hold validation and continuation, help-only bare reboot, updated notices, CLI docs and completions. Verified 504 focused tests, CLI smoke checks, git diff --check and no epic symbols. Full check b77a07bceaa6c389433817e6c2cf0d67 passed lint and docs, with 72,459 tests passed, 21 skipped and one unrelated queued_model_alias audit failure reproduced identically on clean HEAD 15a1e04f50. See follow-up notes for that audit and supplemental test-helper mypy findings.

## Dependencies

- **Depends on:** [sase-252.1.7.1.7](sase-252.1.7.1.7.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-252.1.7.1.9](sase-252.1.7.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.7.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.8/README.md) | [sase-252.1.7.1.8](sase-252.1.7.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`42c41c9`](https://github.com/sase-org/sase/commit/42c41c9c43bf2448ffccce476712a1d14476e9f7) | feat(reboot): inspect restarts and resume paused agents in place | [sase-252.1.7.1.8](sase-252.1.7.1.8.md) | 2026-12-28 04:48:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.7.1.8][1] | Confirm the closure conditions and check for any feedback before recording verification | 2 |
| read-by | [agent:sase-252.1.7.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.8/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md

<!-- sase:referenced-by:end -->
