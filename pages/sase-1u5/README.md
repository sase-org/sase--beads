# Bead: sase-1u5 — Republish hoods whose chat.md bytes stale publication-protection blocks withheld (sase-1rb remedy b)

[Bead Pages](../README.md) / sase-1u5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.2.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md) · **Size:** medium
**Created:** 2026-11-20 07:13:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1rb][1] | Closed parent report that defined remedies a/b/c; only remedy (a) landed (sase-1tz.2.1.7) |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1rb/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1tz.2.1.7 note #4. The sase-1tz.2.1 land agent triaged it on 2026-11-20.

\## Background

Closed task sase-1rb listed three remedies for publication-protection blocks that went stale after epic sase-1r8 made scanner-hit blocks rules-versioned (`revalidation = automatic`). The affected rows are on `agents/<agent>/chat.md` paths whose `run-...` requests were acknowledged long ago with the content withheld, so no drain, retry, or `--retry-quarantined` path ever revisits them:

- (a) Doctor reports stale-only state as non-WARN.
- (b) Republish the affected hoods once, bounded, through an existing reconcile path, so the normal rescan supersedes them.
- (c) Both.

Phase sase-1tz.2.1.7 (pub_doctor, commit 77c0f23375) landed only remedy (a): stale-only protection state now reports OK, and enforced or unverified rows still WARN. Remedy (b) was not done.

\## What is still wrong

The withheld `chat.md` bytes on the stale rows (52 stale, 16 superseded, 6 enforced on athena per sase-1tz.2.1.7 note #2) are probably still missing from the published sase--agents sidecar, including rows that rules v2 would rescan clean. The phase could not check this from its workspace.

\## Scope

1. On athena, list the stale protection records (`sase doctor -C state.agent_publication_protection -j` plus the project `agents-publication-protection.json` records). For each `(repository, path, sha256)`, check whether the published sidecar is missing those bytes. Do not print any content.
2. For the hoods that are missing bytes, republish each one once, bounded, through an existing reconcile or repair path (for example a targeted publication-state repair or full-sync of those agents), so the automatic rescan either supersedes the block or keeps it enforced.
3. Leave the 6 currently enforced blocks alone. Do not add a new report-first revalidate command, because that reopens the rejected `revalidation = command` branch. Propose that only through `/sase_gate` with this context.
4. Verify: the stale count drops to the rows that still fail the rescan, the superseded count rises, and the sidecar contains the republished `chat.md` files.

If step 1 shows that nothing is missing, close this task with that evidence.

---

\## Bug

- **Location:** `agents-publication-protection.json stale scanner-hit records on agents/*/chat.md; src/sase/agents_sync/publication_protection.py + existing publication repair/reconcile paths`

On athena run 'sase doctor -C state.agent_publication_protection -j' (stale_count ~52 after sase-1tz.2.1.7), map each stale record's affected_requests run ids against agents-publication-outbox.json (no match, so no drain revisits them), then check whether the published sase--agents sidecar contains those chat.md paths at the recorded sha256.

Transcripts that rules v1 falsely blocked, and that rules v2 would now publish, stay missing from the published agents sidecar indefinitely.

## Lineage

```mermaid
flowchart TD
    n0["sase-1u5: Republish hoods whose chat.md bytes stale publication-protection blocks withheld (sase-1rb remedy b) [ready]"]
```
