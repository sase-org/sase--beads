# Bead: sase-1gw — Retire claude\_helper\_channel

[Bead Pages](../README.md) / sase-1gw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `claude_helper_channel`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1gu.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1gu.4/README.md) · **Size:** small
**Created:** 2026-10-05 15:58:29 EDT · **Closed:** 2026-10-10 15:17:59 EDT

## Flag

- **Key:** `claude_helper_channel`
- **Remove by date:** `2027-01-03`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

every Claude invocation cycle passes the packaged helper template via --append-subagent-system-prompt-file (when the CLI supports it) and a PreToolUse guard via inline --settings JSON

---

\## Feature flag `claude_helper_channel` · sunset

- **On:** every Claude invocation cycle passes the packaged helper template via --append-subagent-system-prompt-file (when the CLI supports it) and a PreToolUse guard via inline --settings JSON
- **Off:** Claude argv is exactly as before: no --settings and no subagent flag

**Remove when:** the E1 watch readout (at least 3 days) shows no regression attributable to the channel, or E3 delivery cutover supersedes the channel

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T19:17:59Z · sase-1jc.10] Retired by epic sase-1jc phase sase-1jc.10 (approved plan plan:202610/retire_all_feature_flags.md): claude_helper_channel definition removed; every Claude cycle always carries the PreToolUse guard --settings plus the helper template when the CLI capability probe reports support. Verified: tests/llm_provider/test_claude_helper_channel.py passes (first/resume-cycle argv, unsupported-probe guard retention, doctor OK/ERROR).

## Lineage

```mermaid
flowchart TD
    n0["sase-1gw: Retire claude_helper_channel [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6h--1][1] | Diagnose closed flag beads that failed check_feature_flags rule 7 after live-handoff just check | 1 |
| read-by | [agent:research.13.cld][2] | Check whether E1/E2 flag retirement recorded a soak readout before E3 | 1 |
| read-by | [agent:research.3y.cdx][3] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][4] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][5] | Audit recently created task beads for 48h impact ranking | 1 |
| read-by | [agent:sase-1jc.10][6] | need dossier scope for claude_helper_channel | 1 |
| read-by | [agent:sase-1jc.12][7] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.6h.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.10/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
