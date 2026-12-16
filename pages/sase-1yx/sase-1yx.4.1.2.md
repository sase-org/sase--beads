# Bead: sase-1yx.4.1.2 — bob-cli · refuse #agent family adds from every remaining direct writer (dev-a)

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.2` · **Size:** medium
**Created:** 2026-12-15 16:20:17 EST · **Closed:** 2026-12-15 19:38:12 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

bob-guard: route every remaining vault writer that can add an #agent family tag under an agent signature through the existing refusal, including task restore --reopen; record DEV-CLOSE for dev-a.

## Notes

[2026-12-16T00:37:43Z · sase-1yx.4.1.2] DEV-CLOSE: dev-a · bob-cli commit for sase-1yx.4.1.2 (SASE_BEAD trailer, committed at this turn's finalize) · writers covered: shared vault_rewrite::run (themes rename/split/migrate, relations rename/reverse, prose convert, periods ensure/migrate) and host_catalog::txn::apply_and_commit (task tidy, rename-drawer, albums, notebooks, areas, projects sync, records tidy, bank) at the transaction boundary; gaps note + gaps sync (commit_note); capture-pomodoro-name (day note + retypes); periods update (whole note; fields are frontmatter so defense-in-depth) and periods draft (period Review body, found by re-verify); gcal sync/gcal note (sync_day; titles/descriptions are already escaped, guard is defense-in-depth); gkeep pull (target note, dry run + CAS replan); task restore --reopen via a new open-task count in the shared FamilyTagCounts scan (reopening a closed tagged task now counts as an add at every guarded boundary), with task move/restore surfacing agent_request_refused in dry runs and live runs. Removing a family tag stays allowed everywhere; each writer has both-direction tests.

[2026-12-16T00:37:49Z · sase-1yx.4.1.2] PROPOSED FOLLOW-UP: bob-cli · guard Gmail vault writers against #agent family adds — gmail save/sync/link and compose new/reply/draft/send (src/native/gmail/save.rs, link.rs, compose/mod.rs, compose/finalize.rs) write subject/body text into vault Markdown with no agent-signature refusal; prove escaping or route them through agent_tags::refuse_added_for_agent.

[2026-12-16T00:37:55Z · sase-1yx.4.1.2] PROPOSED FOLLOW-UP: bob-cli · guard refs writers and the queued ref-job fallback — highlights_ref sync/create/meet/overwrite and ref_tasks::insert write external titles/annotations unguarded; ref_jobs/fallback.rs later writes the captured line from the worker, outside capture's batch_text_files check (gkeep's clip pre-pass also reaches these); refuse at capture time for text a queued ref job will write.

[2026-12-16T00:38:01Z · sase-1yx.4.1.2] PROPOSED FOLLOW-UP: bob-cli · surface agent_request_refused from every apply_plan consumer — task merge, task relate, randomize, collect_done and ref reparent report ReasonCode::AgentRequestRefused under generic codes (e.g. guarded_write_failed); map it to agent_request_refused as task move/restore now do.

[2026-12-16T00:38:12Z · sase-1yx.4.1.2] Verified in bob-cli: sase tool run check (fmt, clippy gate, full cargo test --workspace) passed with 0 failures; just docs-check passed. New tests pass in both directions: agent_tags open-count/reopen units; vault_rewrite::run and host_catalog apply_and_commit refuse an added tag before any write/commit and allow move/removal; gaps note (dry+live refuse, Bryan writes, agent clears/writes untagged); task restore -r of a tagged closed task refuses (dry+live) while untagged reopen and closed restore pass; periods draft Review tag refuses (dry+live), untagged lands; periods update frontmatter text passes and body add refuses (unit); capture-pomodoro-name helper refuses adds, real naming passes; gcal escaped titles land inert and the sync helper refuses a reopen; gkeep pull refuses a tagged Keep note (dry+live, no archive) and pulls untagged. Docs: capture.md refusal passage and task-archive.md restore section updated.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.2/README.md) | [sase-1yx.4.1.2](sase-1yx.4.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.1][1] | check sibling phase status to avoid conflicts | 1 |
| read-by | [agent:sase-1yx.4.1.2][2] | Check for prior notes on this phase | 2 |
| read-by | [agent:sase-1yx.4.1.4][3] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.land][4] | Need the child scope and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->
