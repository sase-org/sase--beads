# Bead: sase-1wv.8 — Fold agent\_archive with an accurate restore disclaimer

[Bead Pages](../README.md) / [sase-1wv](README.md) / sase-1wv.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8p.plan` · **Assignee:** `sase-1wv.8` · **Size:** small
**Created:** 2026-12-08 18:45:03 EST · **Closed:** 2026-12-08 20:11:43 EST
**Plan:** [202612/sase\_blog\_anchor\_fold\_cut.md](https://github.com/sase-org/sase--plans/blob/main/202612/sase_blog_anchor_fold_cut.md)

## Description

agent-archive: fold agent_archive into agents_are_single_turn with a sharpened publish-only claim and a restore disclaimer limited to documented failures.

## Notes

[2026-12-09T01:11:13Z · sase-1wv.8] PROPOSED FOLLOW-UP: (docs) fix the stale "revive purges its dismissed bundle" claim in docs/reference/tui/agents-tab.md — agents-tab.md (dismissed-projection paragraph after the feature-flags link) says "Reviving an agent now purges its dismissed bundle", but docs/reference/tui/agent-statuses.md (Agent Revival) and docs/reference/agent-revive-log.md say revive preserves the bundle as historical recovery data, and the code agrees with them: _do_revive_agent(s) in src/sase/ace/tui/actions/agents/_revive_execution.py calls mark_bundles_revived_by_suffixes, which "marks dismissed bundles locally visible without mutating archive bytes" (src/sase/ace/dismissed_agents_bundles.py). Rewrite that paragraph (and re-check whether its plain-gc re-hiding warning still applies once bundles are marked visible in the summary index). No existing bead tracks it (bead search 2026-12-08).

[2026-12-09T01:11:27Z · sase-1wv.8] PROPOSED FOLLOW-UP: (bug) the revive audit log misses refused restores — in src/sase/ace/tui/actions/agents/_revive_execution.py, a row that fails the durably_revivable capability check returns before log_revive_started (single path) or is dropped from the logged batch (_do_revive_agents), so "This archive record is not revivable: missing …" refusals never reach events.jsonl; apollo shows 0 revive events since 2026-09-01 although Bryan reports restore breaking often. Log capability_check refusals as agent_revive_failed so sase revive-log can measure restore failures.

[2026-12-09T01:11:43Z · sase-1wv.8] Folded agent_archive → agents_are_single_turn (status fold, section future → turn) in bob vault commit 204eedead, via bob records update after a dry run. Added 4 dated notes: the fold verdict citing Bryan's 2026-12-08 annotation and the accepted Rec (Rec Alt cut not taken); claim facts checked against docs/code (per-machine Archive, import leg deleted per decisions:agents-sync-publish-only, Restore starts no run while Fork F continues, restorability is durably_revivable not 'made commits'); a PROPOSED CLAIM that drops the cross-user clause and keeps Bryan's disclaimer as his experience; and a disclaimer note listing only documented failure modes (unreadable bundle → Record only; 'not revivable: missing …' refusal; Fork needs a chat path or retained reply; plain gc re-hiding with -r repair; saved-group skips missing bundles), plus frequency attributed to Bryan (apollo revive log has 0 events 2026-09-01→2026-12-08, re-measured; refusals are not logged) tagged [VERIFY on publish]. the_fork_macro already carried a PROPOSED CLAIM dropping its cross-user tail from easy-notes, so no duplicate was added. Recorded two PROPOSED FOLLOW-UPs: the agents-tab.md vs agent-statuses.md revive-purge contradiction (code preserves bundles) and refused restores missing from the revive log. No sase repo changes; no epic symbols.

## Dependencies

- **Depends on:** [sase-1wv.7](sase-1wv.7.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [sase-1wv.9](sase-1wv.9.md) ✓ · ⧖ 2026-12-08

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wv.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
