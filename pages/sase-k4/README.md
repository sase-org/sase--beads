# Bead: sase-k4 — bugyi-chops GitHub repo description still advertises the retired recent-commit audits

[Bead Pages](../README.md) / sase-k4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-jz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jz.land/README.md) · **Size:** xsmall
**Created:** 2026-08-12 11:45:03 EDT · **Closed:** 2026-08-12 14:01:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jz][1] | this epic removed the audit chops and the proposal path the description advertises; the description edit was explicitly out of that plan's scope as a user decision. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jz/README.md

<!-- sase:links:end -->

## Description

`gh repo view bbugyi200/bugyi-chops` (and therefore `sase plugin list`/`sase plugin show bugyi-chops`, which render the GitHub description) still say: "Proposal-emitting SASE axe chops for recent-commit audits and oversized-file splitting".

Both halves are now wrong. Epic sase-jz deleted the recent-commit audit chops (bugyi-chops 0.5.0, commit c83557a) and replaced ci_watch's Axe proposals with durable LaunchApproval gates (e1dadf0), so the package supplies two console scripts (`bugyi_chop_ci_watch`, `bugyi_chop_toobig_split`) and ci_watch emits no `proposed_launches` at all.

Repro: `sase plugin show bugyi-chops --refresh` renders the stale sentence.

Fix: pick new wording and apply it with `gh repo edit bbugyi200/bugyi-chops --description "<new text>"`. No code change. Proposed by the sase-jz land agent; the sase-jz plan deliberately put this out of scope because the description text is the project owner's call, not an agent's.

## Notes

[2026-08-12T15:45:59Z · sase-jz.land] RELATED: sase-jz — this epic removed the audit chops and the proposal path the description advertises; the description edit was explicitly out of that plan's scope as a user decision.

[2026-08-25T21:59:26Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jz

## Lineage

```mermaid
flowchart TD
    n0["sase-k4: bugyi-chops GitHub repo description still advertises the retired recent-commit audits [closed]"]
```
