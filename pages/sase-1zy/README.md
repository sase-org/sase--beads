# Bead: sase-1zy — Fix Antigravity unhonored reasoning-effort persistence and follow-up re-emission

[Bead Pages](../README.md) / sase-1zy

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1nx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1nx.md) · **Assignee:** `sase-1zy.land`
**Created:** 2026-12-17 14:09:01 EST · **Closed:** 2026-12-17 19:04:40 EST
**Plan:** [202612/fix\_antigravity\_effort.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_antigravity_effort.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fix_antigravity_effort.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fix_antigravity_effort.md

<!-- sase:links:end -->

## Description

Unhonored non-explicit reasoning_effort is never persisted on no-effort or mismatched providers (such as Antigravity) and never re-emitted as an explicit failing directive by monitor, gate, hijack, escalation, or TUI surfaces, while explicit unsupported effort requests continue to raise LLMInvocationError.

## Notes

[2026-12-18T00:04:40Z · sase-1zy.land] Verified all 3 child phases complete against plan:202612/fix_antigravity_effort.md and governing DECISIONS (size-alias-effort-ladder, rust-core-required, below-floor-strands-escalate, check-full-is-explicit): (1) sase-1zy.1 (sase-core 8e9f9de4, included in sase-core-revision.txt 1185cadc and live sase_core_rs) prevents apply_model_and_effort from leaking inherited_effort onto overridden models and replaces prior policy-branch effort on cli_model override unless cli_effort is explicit; (2) sase-1zy.2 (sase 1c9d952040) added honoured_reasoning_effort in provider registry and stripped unhonored non-explicit defaults across launch selection, reservation redemption, runner re-exec/metadata build, prompt step launch/markers, accepted-plan follow-ups, and follow-up artifacts while preserving explicit unsupported-effort LLMInvocationError; (3) sase-1zy.3 (sase d9e3bec5d2) guarded monitor outcome_policy/followup, gate followup, turn_routing_prefix, hijack custody/preview/recovery/bootstrap, escalation_facts, alias_history, and TUI readers. Verified 99/99 targeted tests pass and live Rust freeze_continuation_policy drops inherited effort on cross-provider override. Audited all post-epic commits in sase (c008cd8b9c..d611a69e16) and sase-core (5ad7af5a..1185cadc) plus all reasoning_effort references in src/sase/: no conflicts, duplications, or missing integration; no NO COMMIT child notes; no --epic-symbol entries. Follow-up triage: (a) sase-1zy.2 #1 (split test_agy_completion_guard.py) declined — already resolved on master by d611a69e16 (now 394 lines); (b) sase-1zy.2 #2 (GIT_EDITOR=false overriding -c core.editor=true on git rebase --continue) filed as ready bug task sase-200; (c) sase-1zy.2 #3 (mid-just-check _refresh-sase-core-checkout triggering repeated sase_core_rs rebuilds) filed as ready bug task sase-201; (d) sase-1zy.3 #1 (countdown_tick_gc flake) corroborated existing ready flake task sase-1vx (+1).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1zy.1](sase-1zy.1.md) | Stop continuation policy from leaking inherited effort onto overridden models | ✓ closed | small | 2026-12-17 | 1 | 1 |
| [sase-1zy.2](sase-1zy.2.md) | Add honoured\_reasoning\_effort helper and stop persisting unhonored defaults | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zy.3](sase-1zy.3.md) | Guard continuation, hijack, escalation, and TUI readers against unhonored effort | ✓ closed | medium | 2026-12-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1zy: Fix Antigravity unhonored reasoning-effort persistence and follow-up re-emission [closed]"]
    n1["sase-1zy.1: Stop continuation policy from leaking inherited effort onto overridden models [closed]"]
    n2["sase-1zy.2: Add honoured_reasoning_effort helper and stop persisting unhonored defaults [closed]"]
    n3["sase-1zy.3: Guard continuation, hijack, escalation, and TUI readers against unhonored effort [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zy.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.1/README.md) | [sase-1zy.1](sase-1zy.1.md) | 1 |
| [bbugyi200.athena.sase-1zy.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.2/README.md) | [sase-1zy.2](sase-1zy.2.md) | 1 |
| [bbugyi200.athena.sase-1zy.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.3/README.md) | [sase-1zy.3](sase-1zy.3.md) | 1 |
| [bbugyi200.athena.sase-1zy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.land/README.md) | [sase-1zy](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@8e9f9de`](https://github.com/sase-org/sase-core/commit/8e9f9de4e11635bb45a62ae951d03b99daad44ad) | fix(continuation): avoid leaking inherited effort onto overridden models | [sase-1zy.1](sase-1zy.1.md) | 2026-12-17 14:29:18 EST |
| sase | [`1c9d952`](https://github.com/sase-org/sase/commit/1c9d952040fe8a98ce207dd18594942728e49dfb) | feat(llm-provider): add honoured\_reasoning\_effort and drop unhonored defaults | [sase-1zy.2](sase-1zy.2.md) | 2026-12-17 18:17:54 EST |
| sase | [`d9e3bec`](https://github.com/sase-org/sase/commit/d9e3bec5d21a2346bd9e2f03bf0397067303de16) | feat(llm-provider): guard follow-up readers against unhonored effort | [sase-1zy.3](sase-1zy.3.md) | 2026-12-17 18:57:39 EST |
| sase--plans | [`sase--plans@1c9bcb2`](https://github.com/sase-org/sase--plans/commit/1c9bcb2b1c589fc7a521e894519a34b3d6d4ec24) | docs(plans): mark sase-1zy fix\_antigravity\_effort plan done | [sase-1zy](README.md) | 2026-12-17 19:06:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zy.1][1] | Need epic DECISIONS and full context | 1 |
| read-by | [agent:sase-1zy.2][2] | Need parent epic status, decisions, and sibling phases | 1 |
| read-by | [agent:sase-1zy.3][3] | Need epic scope and decisions | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zy.2.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.3/README.md

<!-- sase:referenced-by:end -->
