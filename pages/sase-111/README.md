# Bead: sase-111 — Retire agent\_sudo\_requests

[Bead Pages](../README.md) / sase-111

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agent_sudo_requests`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-110.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-110.2.md) · **Size:** small
**Created:** 2026-09-14 11:46:06 EDT · **Closed:** 2026-10-10 16:38:59 EDT

## Flag

- **Key:** `agent_sudo_requests`
- **Remove by date:** `2026-12-13`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Gate the typed sudo request workflow while the runner, ACE modal, skill guard, and SSH relay phases land.

---

\## Feature flag `agent_sudo_requests` · beta

- **On:** SASE exposes the typed sudo notification gate and terminal sudo request/answer/list/show workflow.
- **Off:** SASE refuses new sudo requests and the sudo CLI with a concise opt-in hint while leaving already persisted gate data inspectable through generic gate surfaces.

**Remove when:** Remove after the sudo runner, ACE review modal, provider guard, and SSH relay support have landed and the terminal workflow has soaked without rollback.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T20:38:59Z · sase-1jc.11] Retired agent_sudo_requests per epic sase-1jc user authorization (clean slate, all-enabled behavior). Removed src/sase/sudo/feature.py and all require_sudo_requests_enabled gates in sudo/cli.py and notification_gates/kind_validation/sudo.py; typed payload validation, reviewed approval, runner policy, single-use authority, cancellation, SSH relay, and persisted gate inspection preserved. Sudo acceptance/gate-answer/notification suites reworked to unconditional workflow and passing.

## Lineage

```mermaid
flowchart TD
    n0["sase-111: Retire agent_sudo_requests [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jc.11][1] | Need dossiers for runtime-controls retirement | 1 |
| read-by | [agent:sase-1jc.12][2] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.11/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
