# Bead: sase-25o.1.2 — Teach sase-bob and the capture hook both name forms

[Bead Pages](../README.md) / [sase-25o.1](sase-25o.1.md) / sase-25o.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25o--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25o.md) · **Assignee:** `sase-25o.1.2` · **Size:** small
**Created:** 2026-12-27 09:01:02 EST · **Closed:** 2026-12-27 10:04:00 EST
**Plan:** [202612/strip\_research\_clan\_prefix.md](https://github.com/sase-org/sase--plans/blob/main/202612/strip_research_clan_prefix.md)

## Description

consumers: recognize a research swarm by its recorded tribe or member list in sase-bob, derive clans and owners from any `<clan>.<role>` name, and accept both forms in the chezmoi research capture hook. Changes no names.

## Notes

[2026-12-27T15:03:46Z · sase-25o.1.2] PROPOSED FOLLOW-UP: 13 sase-bob unit tests fail on clean main — 7 in tests/test_reactions.py (test_redo_rechecks_route_before_retrying_failed_draft, test_redo_holds_when_the_live_recipe_drifts_after_reservation[edit|remove|add], test_redo_recovered_bead_must_carry_the_reserved_recipe[text|digest], test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered: hold reason "task changed" where the tests expect "changed", and "store visibility unknown" where one expects "destination not dispatchable") and 6 in tests/test_macro_workflow.py (bind reports already_bound). Reproduced at sase-bob 76a92e7 with no changes, with and without SASE_* variables. The last five CI runs on main are red too.

[2026-12-27T15:03:53Z · sase-25o.1.2] For the flip phase and the land agent: sase-bob e2e (tests/e2e/test_real_sase_{research,capture,blocks}.py, 14 tests) passes both with the current research_swarm macro and with a scratch copy whose clan is `bead_id if bead_id else "{@1}"` and whose veto is `!*.<suffix>`. The e2e names accept both forms, so flip needs no sase-bob change. After the chezmoi commit lands, `chezmoi update -a --force` must run on each machine to deploy bob_research_capture.

[2026-12-27T15:04:00Z · sase-25o.1.2] sase-bob: swarms are recognized by agent_clan_tribe, else clan_tribe, else the member list or the old prefix; clans and owners come from any <clan>.final or <clan>.plan; an unrecorded owner is looked up under both names and recorded only once an agent has it. chezmoi: bob_research_capture credits any <clan>.linker to its lead and finds the task note for <bead>.<role>, never for a bare auto name or .land. Verified: sase tool run check in sase-bob has 3468 passed, 92% coverage, lint and mypy clean, and the same 13 failures as clean main (noted as follow-up); 14 of 14 real-SASE e2e tests pass with the old and the new clan names; chezmoi lint and nvim, hammerspoon, python and bash tests pass (macrec and tmux_status_right only when not run in parallel).

## Dependencies

- **Blocks:** [sase-25o.1.3](sase-25o.1.3.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25o.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.2/README.md) | [sase-25o.1.2](sase-25o.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@75d9898`](https://github.com/bbugyi200/dotfiles/commit/75d9898375a9f5c3da62afc0744666c387df8361) | feat(bob-research-capture): accept swarms named after their bead | [sase-25o.1.2](sase-25o.1.2.md) | 2026-12-27 10:04:54 EST |
| sase-bob | [`sase-bob@fe6c1e8`](https://github.com/bobs-org/sase-bob/commit/fe6c1e8b162a42ef01892c17838d4220f017cbb6) | feat(fanout): recognize a research swarm whatever its clan is called | [sase-25o.1.2](sase-25o.1.2.md) | 2026-12-27 10:05:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25o.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-25o.1.3][2] | See what earlier phases landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.3/README.md

<!-- sase:referenced-by:end -->
