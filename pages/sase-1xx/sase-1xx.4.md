# Bead: sase-1xx.4 — Add mode for project and model completion in sase-core

[Bead Pages](../README.md) / [sase-1xx](README.md) / sase-1xx.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6l.plan.md) · **Assignee:** `sase-1xx.4` · **Size:** medium
**Created:** 2026-12-13 19:18:37 EST · **Closed:** 2026-12-13 21:53:30 EST
**Plan:** [202612/multi\_project\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)

## Description

accept: in sase-core, add an Add mode beside Replace for the project and model completion planners, and fix both planners corrupting `%m:%{a | b}` prompts.

## Notes

[2026-12-14T02:53:16Z · sase-1xx.4] CONTRACT for phase composer (sase-core, no new bindings, only a new optional last argument mode="replace"|"add" on three existing ones; move sase-core-revision.txt past this commit before passing it). project_tag_apply_selection(text, trigger_span, insertion, workflow_names, targets, mode) -> {text, cursor, status, message}. model_shortcut_edit / model_alias_shortcut_edit(text, position, entries, value, mode) -> the same dict as before plus status and, unless applied, message. status is applied | already_present | refused; any other mode raises ValueError. already_present: only the typed query is removed; message reads "+sase is already included" / "haiku is already included". refused: text or edit changes nothing (keep the caret and menu) and message is the sentence to show; for projects it is the launch target check message, so it can be about 150 characters. Add with nothing to join equals Replace, and a trigger inside a %{...} branch expands in place in both modes. To mark rows with a check, plan each row with mode="add" and look for already_present. Rust: CompletionAcceptModeWire/CompletionAcceptStatusWire in editor::accept_mode, add_project_tag_selection, model_shortcut_edit_with_mode.

[2026-12-14T02:53:24Z · sase-1xx.4] PROPOSED FOLLOW-UP: Replace (Ctrl+F) on a model ignores a %{%m:opus | %m:sonnet} group — accepting =large in such a prompt leaves the group and writes a second %m, so each agent gets two models. Unchanged old behavior, pinned by the sase-core test alternation_branches_are_never_targets; Add mode already extends that group, so Replace could replace it.

[2026-12-14T02:53:30Z · sase-1xx.4] Add mode landed in sase-core beside Replace for the project and model accept planners, and Replace now treats %m:%{a | b} as one directive (it also expands correctly when typed inside such a value). Verified: sase tool run check green on the final sase-core tree (run 1649ad96b45b); new tests cover every row of both plan tables, refusals, CRLF, non-ASCII, and that added models plan to the right agents; 1039 related sase tests pass against a build of this core, same as the installed one; replay over 12,906 local prompts gave byte-identical Replace output and no Add result that broke a launch plan. No sase repo change; the core pin still has to move past this commit before callers pass mode.

## Dependencies

- **Depends on:** [sase-1xx.2](sase-1xx.2.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [sase-1xx.8](sase-1xx.8.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xx.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.4/README.md) | [sase-1xx.4](sase-1xx.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@ca87db4`](https://github.com/sase-org/sase-core/commit/ca87db4887bc8b598988fe5859877b02eb343239) | feat(completion): add an Add mode to project and model accepts | [sase-1xx.4](sase-1xx.4.md) | 2026-12-13 21:54:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.4][1] | Check for notes added while working | 2 |
| read-by | [agent:sase-1xx.5][2] | sibling scope | 1 |
| read-by | [agent:sase-1xx.6][3] | Prior phase notes inform counts work | 1 |
| read-by | [agent:sase-1xx.8][4] | Completion contract added by dependency phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.8/README.md

<!-- sase:referenced-by:end -->
