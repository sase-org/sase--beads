# Bead: sase-1w8.1 — Defer selected-pane removal until launch acceptance

[Bead Pages](../README.md) / [sase-1w8](README.md) / sase-1w8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1it](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1it.md) · **Assignee:** `sase-1w8.1` · **Size:** medium
**Created:** 2026-12-01 17:10:30 EST · **Closed:** 2026-12-01 17:35:37 EST
**Plan:** [202612/composer\_placeholder\_fill.md](https://github.com/sase-org/sase--plans/blob/main/202612/composer_placeholder_fill.md)

## Description

pane-lifecycle: stop g<enter> / chooser-current from removing the selected pane before the Prompt Inputs panel opens. Prompt-mode Submitted messages carry a PromptSubmissionOrigin, and the pane is removed only after launch acceptance. This fixes the existing data loss when the panel is cancelled.

## Notes

[2026-12-01T22:35:37Z · sase-1w8.1] Deferred selected-pane removal until launch acceptance. g<enter>/chooser-current posts PromptSubmissionOrigin and leaves the pane mounted; consume_submitted_pane runs after _accept_resolved_launch. Prompt Inputs cancel, PromptInputError, and project-tag preflight keep the pane. CaptureApp consumes on submit by default. 135 targeted tests passed. No leftover --epic-symbol entries.

## Dependencies

- **Blocks:** [sase-1w8.4](sase-1w8.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w8.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.1.md) | [sase-1w8.1](sase-1w8.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`82bb79e`](https://github.com/sase-org/sase/commit/82bb79ecb4abb445f1042aef6ec4e69067735482) | feat(tui): defer selected-pane removal until launch acceptance | [sase-1w8.1](sase-1w8.1.md) | 2026-12-01 18:36:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w8.1--2][1] | Need assigned bead status and scope before host completion | 1 |
| read-by | [agent:sase-1w8.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md

<!-- sase:referenced-by:end -->
