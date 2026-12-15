# Bead: sase-1xe.1 — Private prompt captures never reach a public sidecar (sase-1wz)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.1` · **Size:** large
**Created:** 2026-12-12 10:09:01 EST · **Closed:** 2026-12-12 12:19:41 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

capture_privacy: gate pooled prompt captures on source provenance and the verified visibility of the destination sidecar, withhold unscannable binaries, cover records pooled before the fix, and tell the user what stayed local (sase-1wz).

## Notes

[2026-12-12T17:19:08Z · sase-1xe.1] TASK RESOLVED: sase-1wz — pooled prompt captures now publish to an agents sidecar only when the sidecar is verified private or the same bytes are already on the remote default branch of a verified-public repo and the source path is not sensitive. The rule is prompt_capture_audience_decision in sase-core; CaptureGate (src/sase/agents_sync/prompt_archive/capture_gate.py) applies it before the copy into the sidecar and again in both commit-barrier forms, for text and binary, including rows pooled by an older sase. End-to-end regression tests/agents_sync/test_capture_privacy_publication.py failed on the unfixed code (an untracked file was present in a fresh clone of a public sidecar) and passes now, while a tracked public file still links. Opening either barrier by hand makes the suite fail. Also fixed on the way: the shared Git check ran clean filters, so git-crypt style plaintext looked public, and the visibility probe read HTTP 403 as private. sase tool run check passes in sase-core (4de160809c71) and sase (59b81d5ee34d).

[2026-12-12T17:19:15Z · sase-1xe.1] FOR THE LANDER: tell the user the result of the new audit (sase doctor -D -C project.published_captures) on athena, 2026-12-12: at most 5 already-published captures are not known to be public elsewhere. Details are only in the owner-only reports under ~/.sase/private/agents-capture-audit/ (one JSON file per project; the sase one is gh_sase-org__sase.json). The count is an upper bound: the public attachments sidecar is a bare clone with no remote-tracking branch, so it could not be scanned. Nothing was deleted; removing a published file needs a sidecar history rewrite, which is the user's call. Other machines stay unprotected until they run the updated sase and sase-core.

[2026-12-12T17:19:21Z · sase-1xe.1] PROPOSED FOLLOW-UP: show the launch outcome for plain path references too — they go through stage_prompt_artifact and are now withheld by the same gate, but only file-kind references print the 'Captured ... references' notice, so a withheld plain path is silent.

[2026-12-12T17:19:26Z · sase-1xe.1] PROPOSED FOLLOW-UP: gate archive objects an older sase already committed locally but never pushed — the commit barriers see only uncommitted objects, so a sidecar clone that is ahead of its upstream would still push such an object on its next sync. Checked on athena: no sidecar clone has one. Other machines were not checked.

[2026-12-12T17:19:41Z · sase-1xe.1] Capture gate, provenance field, launch notice, audit check, docs and tests are in place; sase tool run check passes in sase and sase-core.

## Dependencies

- **Blocks:** [sase-1xe.2](sase-1xe.2.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.1.md) | [sase-1xe.1](sase-1xe.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@eb22ee7`](https://github.com/sase-org/sase-core/commit/eb22ee7b9692816ac9bb0a7b0b7718606502a649) | feat(note-attachment): decide whether prompt captures may be published | [sase-1xe.1](sase-1xe.1.md) | 2026-12-12 12:20:56 EST |
| sase | [`4420f8a`](https://github.com/sase-org/sase/commit/4420f8a9ff298fc9cb480d777de34367174d02bc) | fix(agents-sync): keep private prompt captures out of public sidecars | [sase-1xe.1](sase-1xe.1.md) | 2026-12-12 12:22:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.98.final][1] | Resolve report discrepancy over which bead fixed the @file capture privacy bug | 1 |
| read-by | [agent:research.98.gem][2] | Verify if @file privacy hedge on files_not_tracked_by_a_vcs is now resolved | 1 |
| read-by | [agent:sase-1xe.2][3] | Match the note format the earlier phase used | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.98.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.98.gem/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.2/README.md

<!-- sase:referenced-by:end -->
