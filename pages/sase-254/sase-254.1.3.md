# Bead: sase-254.1.3 — Update SASE on the Mac when it is safe

[Bead Pages](../README.md) / [sase-254.1](sase-254.1.md) / sase-254.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-254.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-254.plan.md) · **Assignee:** `sase-254.1.3` · **Size:** medium
**Created:** 2026-12-26 15:08:01 EST · **Closed:** 2026-12-26 15:28:54 EST
**Plan:** [202612/mac\_bob\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md)

## Description

nightly: add a guarded script and an hourly Mac cron job in chezmoi that updates SASE at most once a day.

## Notes

[2026-12-26T20:28:54Z · sase-254.1.3] Added home/bin/executable_sase_update_when_idle (macOS only through .chezmoiignore), the hourly 'sase-update' Mac job in the cron: data, tests/bash/sase_update_when_idle_test.sh and a README paragraph, all in chezmoi. Verified: the 31 new tests pass on athena (bash 5.2) and on the Mac (/bin/bash 3.2, throwaway directory, all commands faked); the repo's test-bash (932), fmt-check, lint, test-python, test-nvim and test-hammerspoon pass; 'cronctl check --source' is ok and 'cronctl diff mac' shows only the new job. On the Mac, the script's --dry-run (streamed, cron-like env) read the real power, idle time and agent list and decided to skip; it wrote no state. 'cronrun --dry-run' resolves everything except the script itself, which is not deployed there yet. No real update has run. ADDED BEYOND THE PLAN'S TABLE: 'sase update' exits 0 when it leaves a checkout behind (local changes, failed fetch, pin gate); the script records that as a failed attempt, so the Mac cannot go stale silently. skipped_core_bindings also counts as a failed restart. FOR THE PILOT: nothing was applied on the Mac; run 'chezmoi update -a --force' there and 'cronctl apply mac'. With no history the first update is due at once: the first hourly run at night, or in the day after 30 idle minutes, on AC power with no agent listed. State is in ~/.local/state/sase_update_when_idle/. The script reads gateway_restart from the JSON when it is present, so it works before and after phase gateway.

## Dependencies

- **Blocks:** [sase-254.1.5](sase-254.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-254.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.3/README.md) | [sase-254.1.3](sase-254.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@b0bb354`](https://github.com/bbugyi200/dotfiles/commit/b0bb354450a929e638539b9b8509729a77cde8a3) | feat(cron): update SASE on the Mac when it is safe | [sase-254.1.3](sase-254.1.3.md) | 2026-12-26 15:31:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-254.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-254.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.land.md

<!-- sase:referenced-by:end -->
