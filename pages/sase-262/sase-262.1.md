# Bead: sase-262.1 — Usage pacing: let weekly allowance pick the model behind a size alias

[Bead Pages](../README.md) / [sase-262](README.md) / sase-262.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-262.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-262.plan.md) · **Assignee:** `sase-262.1.land`
**Created:** 2026-12-27 17:27:31 EST · **Closed:** 2026-12-28 05:18:06 EST
**Plan:** [202612/usage\_pacing.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_pacing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/usage_pacing.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/usage_pacing.md

<!-- sase:links:end -->

## Description

With one config block, SASE picks the model behind each size alias from the providers' weekly usage at the moment an agent starts, protects the preferred provider for large work, always yields to a person's own choice, and explains every pick where people look.

## Notes

[2026-12-28T09:32:00Z · sase-262.1.land] LANDING CHECK (steps 1-2). I read the sase and sase-core changes of this epic and checked them against the plan's rule table, its "who wins" and poor-reading tables, and the five reviewer decisions. All nine phases are done, except for the two gaps below. No child has a NO COMMIT note, and no epic symbols are left.

Checked on sase b8077c8fa2 and 9498bdf2da with real config and usage files in a scratch home:
- Pacing on: sase usage pace, the alias view, model completion, the admitted agent and its first prompt name the same model for all five sizes, and the picks match the plan's table. The Launch Control snapshot shows the matching provider rows.
- An override on @medium wins for the next launch, and clearing it returns @medium to pacing.
- Pacing off: 18 launches (six prompts, three rounds) write the same model metadata and move the pools the same way as the tree before the epic (5e109df865).
- 141 focused tests pass. A full visual check of 1,252 goldens found one stale image.
- Live on athena: the chezmoi settings are applied, and doctor warns only about the temporary overrides on @large, @medium and @small, which were left for Hand over.

Changes that landed meanwhile need no integration. The reboot, doctor and release commits do not read or copy model reservations or pacing records.

GAPS LEFT, both caused by this epic. A tale plan fixes them and then closes the epic.
1. Phase 6 added queued_model_alias, which reads agent_meta.json, without adding it to the reviewed list in tests/test_agent_artifact_marker_path_passing_audit.py. This has failed the Master Gate on every finished run since 8f5ff0232a. Phase 6 could not see it, because its check stopped before the tests.
2. Phase 5 added the ",m P" help row without updating agents_archive_help_120x40.png. This fails Full CI on 763fc926e3.

FOLLOW-UP TRIAGE
- .2 note 1, .3 note 1, .5 note 2, .7 note 1 (Symvision and sase-bob): duplicate, +1 on sase-20b.
- .5 note 1 (disable timestamps): new task sase-26j. sase-core parses JSON floats without float_roundtrip.
- .5 note 3, .6 note 1, .8 note 2 (stale whitelist rows): declined, already fixed upstream. The freshness check and Symvision pass on 9498bdf2da.
- .8 note 1 (misleading test name): new task sase-26l.
- .9 note 1 (doctor errors): three causes. New task sase-26k (bare attachments stores called missing), new task sase-26m (publication digest check), and +1 on sase-ua (stale artifact-link aggregate).
- Found in CI, not caused by this epic: a DISCOVERED ISSUE note on sase-252.1 for one failure of test_everybody_comes_back_in_their_place[shutdown]. The hijack canaries that failed on 670db69ab5 are already in sase-26g.

[2026-12-28T10:18:06Z · sase-262.1.land--code] Note 1 holds the landing check and follow-up triage. This tale closed both gaps it identified. I confirmed that queued_model_alias only reads agent_meta.json and added it to the path-passing audit. All five tests in the two marker audits passed. I refreshed only the Archive help golden, verified the one-line shift in its right column, and confirmed exact matches locally and in UTC. The repository check passed, including the expanded nonvisual suite (run d7bca7837fb5f2d9113a6d08214a91f4). No epic symbols remained. I recorded the return for sase-262 before closing.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-262.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-262.1.land.md) | [sase-262.1](sase-262.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`25266b3`](https://github.com/sase-org/sase/commit/25266b39a806bb750105bd5e285a61141d34ac5b) | test(usage): cover queued model metadata reads and refresh Archive help | [sase-262.1](sase-262.1.md) | 2026-12-28 05:21:36 EST |
| sase--plans | [`sase--plans@83891c5`](https://github.com/sase-org/sase--plans/commit/83891c54042616be02e2528b3bf5e173330596e6) | docs(plans): mark the usage pacing epic done | [sase-262.1](sase-262.1.md) | 2026-12-28 05:22:55 EST |
