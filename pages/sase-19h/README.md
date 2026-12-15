# Bead: sase-19h — Recover missing bob-cli prompt-archive object for kellys\_mbp.8

[Bead Pages](../README.md) / sase-19h

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-196.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-196.6.land.md) · **Size:** large
**Created:** 2026-09-25 12:45:08 EDT · **Closed:** 2026-10-26 13:48:39 EDT

## Description

Proposed by phase sase-196.6.2 note #1 while publishing the two pending bob-cli objects. On 2026-09-25 the current checkout command .venv/bin/sase agent prompts validate -p gh_bobs-org__bob-cli --json reports artifact-missing for prompts/202609/bbugyi200.kellys_mbp.8.md targeting files/objects/sha256/8a/8adbb12dd7ecc1b7382177f85ac437b79038a2a559e306144c49a8bf1445592e. The bob-cli agents sidecar is clean and tracks origin/main; commit 47ac0f47 published the two other hash-valid pending objects. The target object remains absent. Locate the exact digest-matching original bytes on Kelly or another authorized archive, publish them through the current sync path, and verify bob-cli prompt validation is error-free. Do not invent bytes or alter the archived prompt.

---

\## Bug

- **Location:** `gh_bobs-org__bob-cli agents sidecar prompts/202609/bbugyi200.kellys_mbp.8.md and files/objects/sha256/8a/8adbb12dd7ecc1b7382177f85ac437b79038a2a559e306144c49a8bf1445592e`

Run .venv/bin/sase agent prompts validate -p gh_bobs-org__bob-cli --json from current sase checkout; artifact-missing persists after sidecar commit 47ac0f47.

bob-cli prompt archive validation remains red despite publication of its two pending objects.

## Notes

[2026-10-26T17:48:39Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The missing object files/objects/sha256/8a/8adbb12dd7ecc1b7382177f85ac437b79038a2a559e306144c49a8bf1445592e was published by bob-cli agents sidecar commit a740b2dee (2026-10-10, "publish pending prompt-archive objects"). `sase agent prompts validate -p gh_bobs-org__bob-cli --json` today returns ok=true with errors=[].

## +1 Evidence

> **+1** by `sase-1fs.land` · 2026-10-05 10:22:38 EDT
> **Observed since:** 2026-10-05 10:02:21 EDT
>
> Independent check on 2026-10-05 while landing sase-1fs (proposed by sase-1fs.3): bob-cli agents origin/main 68c0b39df9806def5e959f68f9feaa8b8d94a5b5 still has prompts/202609/bbugyi200.kellys_mbp.8.md pointing at files/objects/sha256/8a/8adbb12dd7ecc1b7382177f85ac437b79038a2a559e306144c49a8bf1445592e, and that object is absent. The agent README, session page, and family redirect for bbugyi200.kellys_mbp.8 are present. This missing prompt object is not what blocked agent-page publication.

## Lineage

```mermaid
flowchart TD
    n0["sase-19h: Recover missing bob-cli prompt-archive object for kellys_mbp.8 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-196.6.land--1][1] | Need duplicate bob-cli missing object report and status | 1 |
| read-by | [agent:sase-198.land][2] | Need candidate report for prompt archive follow-up | 1 |
| read-by | [agent:sase-1fs.land][3] | Need whether follow-ups are already tracked and still open | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-196.6.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-198.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.land/README.md

<!-- sase:referenced-by:end -->
