# Bead: sase-1yx.10.1.7.1.1 — sase-core · extract v3 UserQuestion items from gate bundle payload

[Bead Pages](../README.md) / [sase-1yx.10.1.7.1](sase-1yx.10.1.7.1.md) / sase-1yx.10.1.7.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.1.7.md) · **Assignee:** `sase-1yx.10.1.7.1.1` · **Size:** small
**Created:** 2026-12-19 03:46:22 EST · **Closed:** 2026-12-19 04:13:00 EST
**Plan:** [202612/epic5\_prove.md](https://github.com/sase-org/sase--plans/blob/main/202612/epic5_prove.md)

## Description

core-question-items: extend user_question_identity_from_notification in sase-core so v3 UserQuestion gate bundles extract MobileQuestionItemWire items from request.json payload.questions (falling back to legacy response_dir/question_request.json), add sase_core and sase_gateway tests, and run sase-core guarded checks.

## Notes

[2026-12-19T09:13:00Z · sase-1yx.10.1.7.1.1] core-question-items done: updated user_question_identity_from_notification and added user_question_items_from_request_path (plus shared gate_envelope_from_notification) in sase-core/crates/sase_core/src/notifications/mobile.rs to extract MobileQuestionItemWire items from v2/v3 request.json payload.questions before falling back to response_dir/question_request.json; added sase_core unit tests (v3 payload extraction without question_request.json and empty/absent payload fallback) and sase_gateway route test notification_detail_returns_v3_user_question_items. Verified: just fmt; just test -p sase_core notifications::mobile (19 passed); just test -p sase_gateway notification_handlers (31 passed); sase tool run check (run 9eed5b11ec8f9d8d49c4525668ef2dc6, 785059ms) succeeded exit 0 across fmt-check, features, clippy, all workspace tests (sase_core 6699+1+1+422, sase_core_py 493, sase_gateway 269, sase_macro_lsp 248+24+1+1), and 140 script tests. Epic-symbols: none. sase-core base HEAD: 37ce565a (commit handed to host builtin@commit via /sase_final).

## Dependencies

- **Blocks:** [sase-1yx.10.1.7.1.3](sase-1yx.10.1.7.1.3.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.7.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.1/README.md) | [sase-1yx.10.1.7.1.1](sase-1yx.10.1.7.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e53a65a`](https://github.com/sase-org/sase-core/commit/e53a65a454dee29b3d060dd769989e87e95bdd47) | feat(notifications): extract v3 UserQuestion items from gate bundle payload | [sase-1yx.10.1.7.1.1](sase-1yx.10.1.7.1.1.md) | 2026-12-19 04:13:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.10.1.7.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.10.1.7.1.3][2] | Confirm Phase 1 check evidence and baseline for newly exposed current-gate state defect | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.3/README.md

<!-- sase:referenced-by:end -->
