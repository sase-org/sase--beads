# Bead: sase-1rb — 53 stale publication-protection blocks on already-acknowledged hoods are never revisited, so doctor WARNs forever

[Bead Pages](../README.md) / sase-1rb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1r8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r8.land/README.md) · **Size:** medium
**Created:** 2026-11-04 19:18:09 EST · **Closed:** 2026-11-19 18:40:27 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1r8][1] | Epic that introduced rules-versioned stale blocks and chose revalidation=automatic; its plan and decisions bound the remedy |
| related | [bead:sase-1u5][2] | Closed parent report that defined remedies a/b/c; only remedy (a) landed (sase-1tz.2.1.7) |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1r8/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u5/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-1r8.6 (note #4, epic sase-1r8, "Stop agent publication false blocks, parked-row floods, and drain starvation"); triaged and re-verified by the sase-1r8 land agent on 2026-11-04.

Epic sase-1r8 made scanner-hit publication-protection blocks rules-versioned (sase-core 542448a0, sase cdfbb82d2b). The reviewer chose `revalidation = automatic`: a block recorded under older scanner rules stops being enforced, and the next publish attempt for the same (repository, path, sha256) rescans it. A clean rescan moves the block to `superseded` with provenance. The reviewer rejected a separate revalidate command.

On athena after the reinstall (rules v2, outbox schema 8), 15 blocks were superseded this way. 53 records remain stale and nothing will ever revisit them:

- bob-cli: 43 `openai-key`
- sase: 4 `openai-key`, 4 `high-entropy-assignment`, 1 `stripe-key`
- tailnet: 1 `openai-key`

Every record sits on an `agents/<agent>/chat.md` path of an older hood, for example `--mon` agents. The `affected_requests` (`run-…` ids) match no outbox row. Their requests were acknowledged long ago with the content withheld, so no drain, retry, or `--retry-quarantined` path reaches them. Two consequences:

1. `sase doctor -C state.agent_publication_protection` stays WARN permanently ("0 enforced blocked, 53 stale awaiting revalidation"). Its next step, "Retry publication to rescan stale scanner-hit blocks under the current rules", has no command that can act on it.
2. The withheld `chat.md` bytes of those hoods are likely still missing from the published sase--agents sidecar, even where v2 rescans them clean. The 15 superseded ones were mostly v1 false positives inside hyphenated `task-…` names.

Decide and implement one remedy within the `revalidation = automatic` decision. Options:

- (a) Have doctor report stale-only state as non-WARN, since stale blocks no longer withhold anything.
- (b) Republish the affected hoods once, bounded, through an existing reconcile path (for example a targeted full-sync of those agents), so the normal rescan supersedes them.
- (c) Both.

Do not print any content. Building a new report-first revalidate command reopens the rejected `revalidation = command` branch, so propose it only through `/sase_gate` with that context.

---

\## Bug

- **Location:** `src/sase/doctor/checks_agent_publication_protection.py (stale group) + ~/.sase/projects/*/agents-publication-protection.json records on agents/*/chat.md`

Run sase doctor -C state.agent_publication_protection -j on athena: status WARN, stale_count 53, superseded_count 15, blocked_count 0. Map each record's affected_requests (run-… ids) against the project's agents-publication-outbox.json items: none match, so no drain or retry path will republish them.

Permanent doctor WARN with an unactionable next step; previously false-blocked transcript files on those hoods stay missing from the published sase--agents sidecar.

## Notes

[2026-11-19T23:40:27Z · sase-1tz.2.1.7] pub_doctor (sase-1tz.2.1.7) landed remedy (a): stale-only protection state now reports OK with the stale count as information (test_doctor_reports_stale_only_protection_as_ok). The permanent unactionable WARN class is gone; enforced or unverified rows still WARN. Live athena still WARNs, correctly, on 6 currently-enforced blocks. Remedy (b) withheld-bytes republish left as PROPOSED FOLLOW-UP on sase-1tz.2.1.7.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rb: 53 stale publication-protection blocks on already-acknowledged hoods are never revisited, so doctor WARNs forever [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.final][1] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.grk][2] | Need full candidate descriptions to rank unowned post-1ra work | 3 |
| read-by | [agent:research.4a.mus][3] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1r8.land][4] | Check whether the related link and ready status landed after the timed-out command | 1 |
| read-by | [agent:sase-1tz.2.1.7][5] | Need remedy a/b for pub_doctor phase | 2 |
| read-by | [agent:sase-1tz.2.1.land][6] | Check sase-1rb close note for remedy (b) disposition | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r8.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.2.1.7/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->
