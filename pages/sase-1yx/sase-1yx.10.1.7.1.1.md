# Bead: sase-1yx.10.1.7.1.1 — sase-core · extract v3 UserQuestion items from gate bundle payload

[Bead Pages](../README.md) / [sase-1yx.10.1.7.1](sase-1yx.10.1.7.1.md) / sase-1yx.10.1.7.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.1.7.md) · **Assignee:** `sase-1yx.10.1.7.1.1` · **Size:** small
**Created:** 2026-12-19 03:46:22 EST
**Plan:** [202612/epic5\_prove.md](https://github.com/sase-org/sase--plans/blob/main/202612/epic5_prove.md)

## Description

core-question-items: extend user_question_identity_from_notification in sase-core so v3 UserQuestion gate bundles extract MobileQuestionItemWire items from request.json payload.questions (falling back to legacy response_dir/question_request.json), add sase_core and sase_gateway tests, and run sase-core guarded checks.

## Dependencies

- **Blocks:** [sase-1yx.10.1.7.1.3](sase-1yx.10.1.7.1.3.md) ◐ · ⧖ 2026-12-19
