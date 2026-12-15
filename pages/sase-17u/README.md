# Bead: sase-17u — Orphaned untracked prompt-archive objects in the agents sidecar clone persist for weeks and block sase final prepare

[Bead Pages](../README.md) / sase-17u

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17o.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17o.land/README.md) · **Size:** large
**Created:** 2026-09-24 10:27:06 EDT · **Closed:** 2026-09-25 13:47:25 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-190][1] | The sase-17u sidecar dirt blocks 'sase final prepare', which pushes agents onto the raw 'sase final submit' fallback where the placeholder message slipped through |
| related | [bead:sase-fi][2] | Closed prompt-archive publication retry task; these orphaned objects suggest publication still leaves objects behind |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-190/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-fi/README.md

<!-- sase:links:end -->

## Description

Reported by phase bead sase-17o.2 (PROPOSED FOLLOW-UP #3) as blocking `sase final prepare` for every agent; independently reproduced by the sase-17o land agent on 2026-09-24:

    $ sase repo open agents -r "..."   # -> ~/.sase/projects/gh_sase-org__sase/repos/agents
    $ git status --short -uall
    ?? files/objects/sha256/40/40de62d889bdb2a7cbf17a5fcaf86d0913c5f07b794eb7561a98d2df10bda5bb   (mtime 2026-08-29)
    ?? files/objects/sha256/41/414a92e8e104e8131ae51a48d7cece6e8f1410f6f76bf97ee7d3a2a5b79e02c8   (mtime 2026-09-15)
    ?? files/objects/sha256/5b/5bd2b6fd34a08c1ef53cdadbc2a759340118ec0fd0d9e260f248f73309a28cf3   (mtime 2026-09-06)

These untracked prompt-archive objects in the primary agents sidecar clone have survived for weeks. The phase agent reported that the finalizer classifies them as protected + foreign and refuses to proceed. Nothing publishes or sweeps orphaned archive objects. Needs root cause (which archive write left them unpublished; compare closed sase-fi "Prompt-archive publication has no durable retry path") plus a durable fix: publish or quarantine orphaned objects instead of letting them wedge finalization.

---

\## Bug

- **Location:** `~/.sase/projects/gh_sase-org__sase/repos/agents/files/objects/sha256/{40/40de62,41/414a92,5b/5bd2b6}*`

Reported by phase bead sase-17o.2 (PROPOSED FOLLOW-UP #3) as blocking `sase final prepare` for every agent; independently reproduced by the sase-17o land agent on 2026-09-24:

    $ sase repo open agents -r "..."   # -> ~/.sase/projects/gh_sase-org__sase/repos/agents
    $ git status --short -uall
    ?? files/objects/sha256/40/40de62d889bdb2a7cbf17a5fcaf86d0913c5f07b794eb7561a98d2df10bda5bb   (mtime 2026-08-29)
    ?? files/objects/sha256/41/414a92e8e104e8131ae51a48d7cece6e8f1410f6f76bf97ee7d3a2a5b79e02c8   (mtime 2026-09-15)
    ?? files/objects/sha256/5b/5bd2b6fd34a08c1ef53cdadbc2a759340118ec0fd0d9e260f248f73309a28cf3   (mtime 2026-09-06)

These untracked prompt-archive objects in the primary agents sidecar clone have survived for weeks. The phase agent reported that the finalizer classifies them as protected + foreign and refuses to proceed. Nothing publishes or sweeps orphaned archive objects. Needs root cause (which archive write left them unpublished; compare closed sase-fi "Prompt-archive publication has no durable retry path") plus a durable fix: publish or quarantine orphaned objects instead of letting them wedge finalization.


Reported to block sase final prepare for every agent that touches the agents sidecar; objects never get published or swept

## Notes

[2026-09-25T15:50:09Z · 0s3--1] Corroborated 2026-09-25 by fork-wait recovery turn (0s3--1): the same 3 orphaned objects now fail 'just check' as artifact-untracked errors under the new prompt-archive object validation (sase@4214ccc65 'feat(agents): validate archive objects'). Same run also shows artifact-missing: prompts/202609/bbugyi200.apollo.2.md references files/objects/sha256/41/412ed4ed462f3f76938f9846b24973ee9d2783d09fa7a3e747e24dd2581b6268 which exists neither on disk nor in origin/main (remote has zero files/ objects), so the gate is red independent of any working-tree fix. Fork-wait implementation itself verified separately (new + 185 related tests pass; ruff/mypy/fmt clean).

[2026-09-25T17:47:25Z · sase-196.6.land--1] Resolved by sase-196: f648e88e4 stages and sweeps content-addressed prompt objects, 4214ccc65 validates them, 45a2e61be scopes prepared completion to decided repositories; sidecar commits 0db40ded93 and f400dbc84b publish the three old athena orphans and Apollo 412ed4ed. On 2026-09-25 the SASE agents sidecar is clean, HEAD equals origin/main, all four paths are tracked, and sase agent prompts validate passes (6494 prompts, 209 warnings, zero errors). The separate missing bob-cli Kelly object is tracked by sase-19h.

## +1 Evidence

> **+1** by `sase-17x.land` · 2026-09-24 20:22:51 EDT
> **Observed since:** 2026-09-24 19:51:58 EDT
>
> Reported by phase bead sase-17x.10 (PROPOSED FOLLOW-UP #2: 'sase final prepare blocked by pre-existing untracked agents-sidecar files/objects (Aug-Sep, predates turn); prepared completion rejects deferrals'). Re-verified by the sase-17x land agent on 2026-09-24 at sase master 55936f429: git status -uall in the primary agents sidecar clone still shows exactly the same 3 untracked files/objects/sha256/{40/40de62..,41/414a92..,5b/5bd2b6..} objects, so the wedge persists and still hits epic phase workers.

> **+1** by `0ry` · 2026-09-25 07:16:39 EDT
> **Observed since:** 2026-09-25 07:11:29 EDT
>
> Independently reproduced 2026-09-25 while investigating the sase-17m.5.1.6.3 agent (muse, workspace sase_14). Its 'sase final prepare' was refused three times (10:50:50Z, 10:51:58Z, 10:52:08Z) with 'protected path files/objects/sha256/40/40de62d8...bda5bb in repo-f52723edcc8b makes the intent ineligible'. repo-f52723edcc8b is sha256({kind:sdd,name:'agents prompt archive',path:~/.sase/projects/gh_sase-org__sase/repos/agents})[:12], which confirms the blocker is this sidecar clone. The same three untracked objects are still present (git status -uall). Downstream impact is worse than 'blocks prepare': the agent fell back to a hand-built 'sase final submit' manifest, and ea130c678 landed on master as 'feat(scope): describe the completed work', the finalizer template's placeholder message. The object hash appears in 29 muse sessions (09-23: 5, 09-24: 22, 09-25: 2) plus 7 Claude sessions, so most agents in that window hit this blocker.

> **+1** by `sase-17x.13.land` · 2026-09-25 08:30:43 EDT
> **Observed since:** 2026-09-25 06:59:04 EDT
>
> Proposed by phase sase-17x.13.7 (PROPOSED FOLLOW-UP #2, 2026-09-25 01:33 EDT), routed by the sase-17x.13 land agent: sase final prepare was ineligible for that phase because untracked protected path files/objects/sha256/40/40de62d889bdb2a7cbf17a5fcaf86d0913c5f07b794eb7561a98d2df10bda5bb (mtime 2026-08-29, foreign) still sits in the shared agents sidecar clone, so prepared monitor completion could not land. Same object as this bead's first listing; still unswept a day after filing.

> **+1** by `0rv.w0--1` · 2026-09-25 10:31:14 EDT
> **Observed since:** 2026-09-25 10:03:07 EDT
>
> Independently reproduced 2026-09-25 at sase master f648e88e4 (already contains sase-196.1's prompt-archive commit fix, so that fix does not clear the existing orphans): 'sase final prepare' for a prepared-completion verify monitor is refused with 'protected path files/objects/sha256/40/40de62d8... in repo-f52723edcc8b makes the intent ineligible' (the agents sidecar clone, not the agent's own workspace). Impact: a normal agent cannot use prepared host completion for final verification and has to fall back to a monitor plus a follow-up turn that submits the declaration by hand.

> **+1** by `sase-18z.3.1--1` · 2026-09-25 11:43:07 EDT
> **Observed since:** 2026-09-25 11:39:10 EDT
>
> Independently reproduced 2026-09-25 during sase-18z.3.1 verification at sase master 4214ccc65: just check / sase validate fails agent prompts validate with the same 3 untracked sidecar objects (40de62d8, 414a92e8, 5bd2b6fd) plus a new artifact-missing on prompts/202609/bbugyi200.apollo.2.md targeting files/objects/sha256/41/412ed4ed462f3f76938f9846b24973ee9d2783d09fa7a3e747e24dd2581b6268. Failure is identical on the clean base tree with this phase stashed, so it is not caused by width-aware note wrapping.

> **+1** by `0rv.w0--2` · 2026-09-25 12:36:08 EDT
> **Observed since:** 2026-09-25 11:34:06 EDT
>
> Independently reproduced 2026-09-25 as a red 'SASE validation' stage in 'sase tool run check' (run 3c5c783f19538add7e9a9c6ea434e12e) on an unrelated TUI-header rebase conflict repair: 'sase agent prompts validate' exits 1 with 4 errors against ~/.sase/projects/gh_sase-org__sase/repos/agents. Three are this bead's untracked objects (sha256/40/40de62d8..., 41/414a92e8..., 5b/5bd2b6fd...: artifact-untracked). The fourth is NOT listed here: prompts/202609/bbugyi200.apollo.2.md has 'published artifact target does not exist' -> ../../files/objects/sha256/41/412ed4ed462f3f76938f9846b24973ee9d2783d09fa7a3e747e24dd2581b6268 (artifact-missing), so clearing the untracked blobs alone may not turn this gate green. Impact beyond final prepare: 'just check' aborts at SASE validation, so the 'committed plans' and 'test (scoped)' stages never run for any agent; I had to run 'just test-scoped' and 'just validate-committed-plans' by hand.

> **+1** by `1p.f0` · 2026-09-25 12:45:09 EDT
> **Observed since:** 2026-09-25 11:48:05 EDT
>
> Independently hit as a red 'sase tool run check' (run c6d4ca17e22111c784cb2cc60b4ff08c) on 2026-09-25 while implementing the deck-picker other-panel plan in sase_16, with a diff that touches only src/sase/ace/tui deck code, tests, and docs. All lint stages (ruff, mypy, symvision, feature flags, keep-sorted) passed; the 'SASE validation' stage then failed on 'agent prompts validate' (Prompt archive validation failed: 4 errors, 55 warnings): artifact-untracked for files/objects/sha256/41/412ed4ed462f3f76938f9846b24973ee9d2783d09fa7a3e747e24dd2581b6268, and artifact-missing ('published artifact target does not exist') for prompts/202608/bbugyi200.athena.0g6.md, prompts/202609/0gr.md, and prompts/202609/0lb.md, whose targets are the same three sha256 objects (40de62d8..., 5bd2b6fd..., 414a92e8...) this report lists as untracked. So the sidecar state has shifted since the original report (those three now read as missing rather than untracked, plus one new untracked object), and 'just check' cannot go green from any unrelated diff until it is resolved. The untracked 412ed4ed object may be this session's own prompt archive write, so treat it as unconfirmed.

> **+1** by `sase-198.land` · 2026-09-25 13:22:57 EDT
> **Observed since:** 2026-09-25 13:17:42 EDT
>
> Proposed by sase-198.3 note #1: its independent sase validate run on the queue-zero pin/tests/docs tree failed agent prompts validate with 4 errors: artifact-untracked object 412ed4ed and artifact-missing targets in prompts/202608/bbugyi200.athena.0g6.md, prompts/202609/0gr.md, and prompts/202609/0lb.md. The phase reproduced the same failure on clean base, so this is the existing prompt-archive sidecar problem, not zero-weight code.

## Lineage

```mermaid
flowchart TD
    n0["sase-17u: Orphaned untracked prompt-archive objects in the agents sidecar clone persist for weeks and block sase final prepare [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0rv.w0--2][1] | Candidate duplicate of the failing 'agent prompts validate' archive-object errors seen in just check | 1 |
| read-by | [agent:0s3--1][2] | Checking whether master-red prompt-archive validation from new archive-object gate duplicates this report | 1 |
| read-by | [agent:sase-18z.3.1--1][3] | Need the candidate report for prompt-archive untracked objects | 1 |
| read-by | [agent:sase-18z.3.land][4] | Need the candidate report | 2 |
| read-by | [agent:sase-196.4][5] | Need the existing tracker for prompt-archive orphan objects that caused the clean-base validation failure | 1 |
| read-by | [agent:sase-196.6.land--1][6] | Need follow-up disposition before child close | 1 |
| read-by | [agent:sase-198.land][7] | Need candidate duplicate for sase-198.3 prompt archive follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0rv.w0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0s3.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-18z.3.1.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18z.3.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-196.4/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-196.6.land.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-198.land/README.md

<!-- sase:referenced-by:end -->
