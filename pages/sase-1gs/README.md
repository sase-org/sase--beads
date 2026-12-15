# Bead: sase-1gs — sase artifact link add (and sase bead read with links) fails for valid bead refs: 'bead id segment must contain only letters, digits, - and \_'

[Bead Pages](../README.md) / sase-1gs

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.land.md) · **Size:** large
**Created:** 2026-10-05 10:14:53 EDT · **Closed:** 2026-10-26 13:49:05 EDT

## Description

\## Bug

- **Location:** `sase-core crates/sase_core/src/artifact_ref/mod.rs validate_bead_id (reached from sase artifact link add and the sase bead read link renderer)`

\## Bug

On 2026-10-05, in sase workspace sase_10 at sase 17c2907d3b with the pinned core fe2ef0e6 (sase_core_rs 0.36.5), every `sase artifact link add` fails before writing, for any pair of valid bead refs:

    $ sase artifact link add bead:sase-1gq related bead:sase-1fj "why"
    Error: validation: bead id segment must contain only letters, digits, '-' and '_'

`sase bead read <id>` fails the same way unless run with `--no-links`, for example `sase bead read sase-1eq -r ...`. Its hint says to rerun with --no-links, so the failure is in artifact-link resolution. Read-only `sase artifact link list bead:sase-1eq -j` and `sase bead ref list` still work.

The message comes from `validate_bead_id` in sase-core crates/sase_core/src/artifact_ref/mod.rs (~line 1332). That lexical validator rejects any '.'-separated segment containing a character other than [A-Za-z0-9_-]. So some ref that link add and the bead-read link renderer both parse carries a bead id with an illegal segment. Candidates: a stored link row, a note-attachment ref, or the creating-agent ref (names like `sase-1eq.land` and `bbugyi200.athena.sase-1eq.11.w0` show up in the link rows). The offending row or value has not been identified.

Impact: agents cannot record typed `related` links, which /sase_new_task requires. On 2026-10-05 alone, the authors of sase-1gj, sase-1gl, and the sase-1eq landing hit this and fell back to prose notes. Bead reads also lose their link sections.

Repro: run either command above from any sase workspace on that date. To find the culprit, wrap the binding's ref parse to log the rejected bead id, or scan the artifact-link event store and note-attachment refs for bead ids that fail the validator.

Related, possibly causal (typed links could not be added because of this bug): epics sase-yy / sase-yy.8.6 (immutable artifact-link events and publication recovery) and sase-w3 (artifact link-follow reliability).


Every agent following /sase_new_task loses typed related links; sase bead read needs --no-links to show any bead.

## Notes

[2026-10-26T17:49:05Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. bead read with links now works for the beads that failed on 2026-10-05 (sase-1g7, sase-1eq, sase-1gl all render LINKS sections); c604426d1f (2026-10-06 'tolerate malformed projected link rows in bead show') fixed the renderer, and 'artifact link add' works again (manual related links were added 2026-10-07 on sase-1ha and 2026-10-09 on sase-1db/sase-1j7).

## +1 Evidence

> **+1** by `sase-1fs.land` · 2026-10-05 10:22:51 EDT
> **Observed since:** 2026-10-05 10:02:21 EDT
>
> Independent reproduction while landing sase-1fs on 2026-10-05: `sase bead read sase-1fs -r "Need the epic scope, children, and linked plan file"` exited 1 with `validation: bead id segment must contain only letters, digits, '-' and '_'`. The hint said to rerun with --no-links, and `sase bead read sase-1fs --no-links` then succeeded. Same failure class as this bead.

> **+1** by `sase-1gt.land` · 2026-10-05 13:44:39 EDT
> **Observed since:** 2026-10-05 13:33:52 EDT
>
> Independent reproduction by sase-1gt.land at master 1c9a2cd5df on 2026-10-05: the required sase bead read sase-1gt and all four phase reads exit 1 with validation: bead id segment must contain only letters, digits, hyphen and underscore; --no-links succeeds and preserves all phase notes. This is the same artifact-link renderer defect, predates this CI-repair epic, and requires no duplicate task. Artifact reads of the plan succeed.

> **+1** by `0x4` · 2026-10-05 17:17:57 EDT
> **Observed since:** 2026-10-05 16:58:47 EDT
>
> Independent reproduction while implementing sase-1g4.3 finish_enum_tui_phase on 2026-10-05 in workspace sase_13: sase bead read sase-1g4 -r 'Implement finish_enum_tui_phase plan' exits 1 with validation: bead id segment must contain only letters, digits, '-' and '_', while sase bead read sase-1g4 --no-links succeeds. Same link-renderer failure class as this bead.

> **+1** by `sase-1g4.land` · 2026-10-05 20:20:58 EDT
> **Observed since:** 2026-10-05 19:59:23 EDT
>
> sase-1g4.land on sase master abcfedc31d (2026-10-05): 'sase bead read sase-1g4 -r ...' failed with 'bead id segment must contain only letters, digits, - and _' until rerun with --no-links, and 'sase artifact link add bead:sase-1gz related bead:sase-15h ...' failed with the same validation error.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gs: sase artifact link add (and sase bead read with links) fails for valid bead refs: 'bead id segment must contain only letters, digits, - and _' [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.final][3] | Lead researcher verifying fixed-or-live disagreements for 48h task bead impact audit | 1 |
| read-by | [agent:research.3y.grk][4] | Check whether bead-id segment validation still fails on linked bead reads | 2 |
| read-by | [agent:sase-1fs.land][5] | Need whether bead-read link failure matches the error seen while reading sase-1fs | 1 |
| read-by | [agent:sase-1gt.land][6] | Need existing artifact-link validation defect report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1gt.land/README.md

<!-- sase:referenced-by:end -->
