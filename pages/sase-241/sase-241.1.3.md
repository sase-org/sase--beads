# Bead: sase-241.1.3 — Report a task's email from bob

[Bead Pages](../README.md) / [sase-241.1](sase-241.1.md) / sase-241.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-241.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-241.plan.md) · **Assignee:** `sase-241.1.3` · **Size:** medium
**Created:** 2026-12-23 12:56:18 EST · **Closed:** 2026-12-23 15:32:27 EST
**Plan:** [202612/gmail\_tasks\_for\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/gmail_tasks_for_agents.md)

## Description

mail-read: In bob-cli, fix the Gmail flag, add the opt-in `--mail` read to `bob agents requests`, and ignore request tags inside link labels.

## Notes

[2026-12-23T20:32:14Z · sase-241.1.3] PROPOSED FOLLOW-UP: bob-plugins shows an #agent inside a wikilink label as an armed request, though bob no longer does — The twin named in the plan (018-task-line-tags-twin.js) already agrees with bob: it treats a tag inside [[…]] as protected. Two display-only readers do not. taskTodoHasAgentTag in bob-ledger-tools/src/264a-plugin-task-todos-model.js says it mirrors agent_tags::line_tags but hides only code spans and Markdown links. taskSaseOwnerArmed (069p in bob-sase, 264p in bob-ledger-tools, 319b in bob-navigation-hotkeys) is a bare regex. I ran the twin, the first reader and that regex on "- [ ] #task Read [[mail/a|Ask #agent to pay]]": twin false, the other two true. The effect is a wrong TODO or machine pill; neither starts an agent.

[2026-12-23T20:32:27Z · sase-241.1.3] bob-cli: `bob agents requests -t LOCATOR -m/--mail` adds a top-level `mail[]` beside an unchanged `request` (schema stays 3). Every entry has path, title, sender, thread_id, updated, text and error; error is null or {code, message} with mail_note_missing, mail_note_ambiguous, mail_note_unreadable or mail_note_invalid, and the exit code stays 0. text is everything below the mail note frontmatter. -m is refused without -t and with -n, -a or -i. flags.gmail, target.mail and mail[] now share one rule (requests/mail.rs): a link counts by path or bare name, anywhere a saved email lives. It errs toward yes for a missing or damaged note in the mail folder, an ambiguous name with a mail candidate, and a linked note that cannot be read; docs/agents.md#email-reads says so. A request tag inside [[…]] is ignored by agent_tags::line_tag_spans, also when the label holds backticks; live_hash_tokens is unchanged. The agent_requests cache moved to v4 so old tagged facts are dropped. Verified: `sase tool run check` in bob-cli passed (run 699898f601872e3deed1f619d21677d0) and `just docs-check` passed; CLI reference regenerated. New tests cover all three link forms, prose/nested/embedded mentions, unreadable emails, label tags, and that --mail only adds a key. The change is additive, so the commit needs no `!`.

## Dependencies

- **Depends on:** [sase-241.1.2](sase-241.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-241.1.4](sase-241.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-241.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.3/README.md) | [sase-241.1.3](sase-241.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-241.1.3][1] | Check for changes before closing | 2 |
| read-by | [agent:sase-241.1.4][2] | What the prerequisite phase delivered | 1 |
| read-by | [agent:sase-241.1.5][3] | See what earlier phases landed and noted | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.5/README.md

<!-- sase:referenced-by:end -->
