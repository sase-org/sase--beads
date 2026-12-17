# Bead: sase-1zy.1 — Stop continuation policy from leaking inherited effort onto overridden models

[Bead Pages](../README.md) / [sase-1zy](README.md) / sase-1zy.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1nx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1nx.md) · **Assignee:** `sase-1zy.1` · **Size:** small
**Created:** 2026-12-17 14:09:01 EST · **Closed:** 2026-12-17 14:28:28 EST
**Plan:** [202612/fix\_antigravity\_effort.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_antigravity_effort.md)

## Description

core-policy: in sase-core's continuation/policy.rs, ensure apply_model_and_effort only inherits inherited_effort when the branch uses the inherited model, and let cli_model replace any prior policy-branch effort unless cli_effort is explicit.

## Notes

[2026-12-17T19:28:28Z · sase-1zy.1] Updated apply_model_and_effort in sase-core crates/sase_core/src/continuation/policy.rs to avoid inheriting inherited_effort when model is overridden and let cli_model replace prior policy-branch effort unless cli_effort is explicit; added 6 unit tests and verified freeze_persists_all_branches_and_content_fingerprint; passed sase tool run check (run 4d6a259e0fdf38876caa3eb7ac391010) in sase-core.

## Dependencies

- **Blocks:** [sase-1zy.3](sase-1zy.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zy.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.1/README.md) | [sase-1zy.1](sase-1zy.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@8e9f9de`](https://github.com/sase-org/sase-core/commit/8e9f9de4e11635bb45a62ae951d03b99daad44ad) | fix(continuation): avoid leaking inherited effort onto overridden models | [sase-1zy.1](sase-1zy.1.md) | 2026-12-17 14:29:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zy.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1zy.2][2] | Check phase 1 status and what landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zy.2.md

<!-- sase:referenced-by:end -->
