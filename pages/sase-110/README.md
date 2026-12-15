# Bead: sase-110 — Agent sudo requests with terminal-handoff authentication

[Bead Pages](../README.md) / sase-110

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0kl](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0kl.md) · **Assignee:** `sase-110.land`
**Created:** 2026-09-14 11:33:13 EDT
**Plan:** [202609/agent\_sudo\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202609/agent_sudo_requests.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/agent_sudo_requests.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/agent_sudo_requests.md

<!-- sase:links:end -->

## Description

An agent on any machine can request that Bryan authenticate an exact, reviewed batch of sudo commands; authentication happens only on a real TTY handed to sudo/PAM (never through SASE), execution flows through an unprivileged hash-verified runner locally or over ssh -t remotely, a follow-up agent receives a structured ledger, and athena's NOPASSWD sudo policy is tightened so the reviewed approval becomes a real privilege boundary.

## Notes

[2026-09-15T16:18:22Z · 0la.f0] DISCOVERED ISSUE: athena's sudo tightening went live before the chezmoi-side guards owned by sase-110.7 landed, so any headless 'chezmoi update -a --force' run by a SASE commit finalizer fails as soon as a weekly/monthly run_onchange content hash rolls. First casualty: agent 0l3.f0 (2026-09-15 ~10:34 EDT) — the WEEK# stamp in home/.chezmoiscripts/run_onchange_install_lazygit.tmpl rolled and 'sudo install lazygit -D -t /usr/local/bin/' died with 'sudo: a terminal is required to read the password'; the automatic --resume retry failed identically. run_onchange_install_luarocks.tmpl (monthly stamp; sudo apt-get + sudo make install) is the same failure armed for the next month roll.

[2026-09-15T16:18:55Z · 0la.f0] COORDINATION: at Bryan's request the chezmoi-side guard half of sase-110.7 is being implemented via a separate tale plan, chezmoi_headless_sudo_guards (proposed 2026-09-15). Design: lazygit + luarocks installs go sudo-free into ~/.local (athena PATH puts ~/.local/bin ahead of /usr/local/bin, matching the nvim script convention); the only genuinely-root step left (apt-get lua5.1 bootstrap on fresh machines) is guarded by a new chez::can_sudo helper in lib/chezmoi_utils.sh; and install-script failures soft-fail (loud warning + exit 0) in non-interactive runs so a headless apply can never be blocked, while interactive runs still fail loudly. Once that lands, sase-110.7's remaining scope is the athena policy half only; the stale /usr/local/bin/{lazygit,luarocks} copies stay harmlessly shadowed and can be removed later through a reviewed /sase_sudo request. Also note sase-110.7's worker is currently stopped (its sudo gate shell timed out on 2026-09-15) while the bead is still in_progress — 'sase bead work sase-110' would recover/reassign the non-closed beads when ready.

[2026-09-15T19:56:49Z · sase-xe.16.11.7.16.5.land] DISCOVERED ISSUE from proposing bead sase-xe.16.11.7.16.5.4: just check's governed full-suite lane failed once at tests/test_sudo_acceptance.py::test_sudo_local_flow_never_persists_canary_credentials, then the immediate isolated rerun passed on the unchanged tree. No existing flake task matched. Routed here instead of creating a task because active phase sase-110.8 explicitly owns the canary-credential absence suite and commit 67cce7d82a introduced this test while the sudo epic remains in progress; its landing audit should assess/stabilize the intermittent failure.

[2026-09-16T21:35:27Z · sase-11r.land] DISCOVERED ISSUE (from PROPOSED FOLLOW-UP on sase-11r.2 note #1, triaged by the sase-11r land agent, 2026-09-16): tests/test_sudo_acceptance.py::test_sudo_local_flow_never_persists_canary_credentials, added by 67cce7d82a as part of this epic's canary-absence suite (phase sase-110.8), can false-positive. _sensitive_tokens() includes 'credential length' = str(len(_CANARY)).encode() = b'8119', and _assert_sensitive_tokens_absent does a raw substring check of that 4-digit token against every file under gate_home and SASE_HOME. Any unrelated timestamp, epoch float, pid or size containing '8119' (sase-11r.2 saw it in pending-action timestamps) fails the test. sase-11r.2's direct rerun passed, and sase-xe.16.11.7.16.5.4 independently recorded one full-suite failure of this node followed by a passing isolated rerun. Fix it inside sase-110.8's suite: drop the bare length token or bound it (for example a delimited JSON field like '"length": 8119'), or pick a canary length whose decimal form cannot occur in timestamps. No separate task was filed because the defect is in this active epic's own acceptance test.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-110.1](sase-110.1.md) | Sudo manifest contracts and the TTY-attached runner in sase-core | ✓ closed | large | 2026-09-14 | 1 | 1 |
| [sase-110.2](sase-110.2.md) | Typed sudo gate kind with the sase sudo front doors | ✓ closed | large | 2026-09-14 | 1 | 1 |
| [sase-110.3](sase-110.3.md) | Ratchet the core pin and dependency floor past the runner surface | ✓ closed | small | 2026-09-14 | 1 | 1 |
| [sase-110.4](sase-110.4.md) | ACE review modal and the Authenticate terminal handoff | ✓ closed | large | 2026-09-14 | 1 | 1 |
| [sase-110.5](sase-110.5.md) | The /sase\_sudo generated skill and the raw-sudo PreToolUse guard | ✓ closed | medium | 2026-09-14 | 1 | 1 |
| [sase-110.6](sase-110.6.md) | Machine-targeted and remote-raised sudo over ssh -t | ✓ closed | large | 2026-09-14 | 1 | 1 |
| [sase-110.7](sase-110.7.md) | Chezmoi sudo guards and the athena policy tightening | ◐ in_progress | medium | 2026-09-14 | 1 | 0 |
| [sase-110.8](sase-110.8.md) | Canary absence proof, live remote proof, and flag removal | ◐ in_progress | large | 2026-09-14 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-110: Agent sudo requests with terminal-handoff authentication [in_progress]"]
    n1["sase-110.1: Sudo manifest contracts and the TTY-attached runner in sase-core [closed]"]
    n2["sase-110.2: Typed sudo gate kind with the sase sudo front doors [closed]"]
    n3["sase-110.3: Ratchet the core pin and dependency floor past the runner surface [closed]"]
    n4["sase-110.4: ACE review modal and the Authenticate terminal handoff [closed]"]
    n5["sase-110.5: The /sase_sudo generated skill and the raw-sudo PreToolUse guard [closed]"]
    n6["sase-110.6: Machine-targeted and remote-raised sudo over ssh -t [closed]"]
    n7["sase-110.7: Chezmoi sudo guards and the athena policy tightening [in_progress]"]
    n8["sase-110.8: Canary absence proof, live remote proof, and flag removal [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n4
    n4 -.-> n6
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-110.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-110.1.md) | [sase-110.1](sase-110.1.md) | 1 |
| [bbugyi200.athena.sase-110.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-110.2.md) | [sase-110.2](sase-110.2.md) | 1 |
| [bbugyi200.athena.sase-110.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-110.3/README.md) | [sase-110.3](sase-110.3.md) | 1 |
| [bbugyi200.athena.sase-110.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-110.4.md) | [sase-110.4](sase-110.4.md) | 1 |
| [bbugyi200.athena.sase-110.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-110.5/README.md) | [sase-110.5](sase-110.5.md) | 1 |
| [bbugyi200.athena.sase-110.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-110.6.md) | [sase-110.6](sase-110.6.md) | 1 |
| [bbugyi200.athena.sase-110.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-110.7.md) | [sase-110.7](sase-110.7.md) | 0 |
| [bbugyi200.athena.sase-110.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-110.8/README.md) | [sase-110.8](sase-110.8.md) | 0 |
| [bbugyi200.athena.sase-110.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-110.land/README.md) | [sase-110](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7b85eb6`](https://github.com/sase-org/sase/commit/7b85eb6c11ed1b098c06f372d62609ca55fae3e4) | feat(sudo): add typed sudo gate workflow | [sase-110.2](sase-110.2.md) | 2026-09-14 12:40:05 EDT |
| sase-core | [`sase-core@ab68522`](https://github.com/sase-org/sase-core/commit/ab68522ac465d11544d48d6881ad1ea0c9f372d3) | feat(sudo): add reviewed sudo runner contracts | [sase-110.1](sase-110.1.md) | 2026-09-14 12:47:27 EDT |
| sase | [`378f18b`](https://github.com/sase-org/sase/commit/378f18b2ef0ccb6b12a91408ddf9adb80fa8511e) | feat(skills): add reviewed sudo request guidance | [sase-110.5](sase-110.5.md) | 2026-09-14 13:28:46 EDT |
| sase | [`dd672fd`](https://github.com/sase-org/sase/commit/dd672fd6cbd3e5bcf89ae51ea12e77ce62f1228d) | chore(core): ratchet sudo runner core floor | [sase-110.3](sase-110.3.md) | 2026-09-14 13:59:50 EDT |
| sase | [`bfd22d8`](https://github.com/sase-org/sase/commit/bfd22d8df3f168ac232ec428ca83944d5d650b5a) | feat(sudo): add ACE review terminal handoff | [sase-110.4](sase-110.4.md) | 2026-09-14 15:25:24 EDT |
| sase | [`7a1a1ca`](https://github.com/sase-org/sase/commit/7a1a1ca3e46554fd99035617484773af8b57cf6e) | feat(sudo): support remote sudo handoff over ssh | [sase-110.6](sase-110.6.md) | 2026-09-15 09:33:47 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:134--code][1] | Need in-progress sudo epic scope before filing settlement follow-up beads | 1 |
| read-by | [agent:research.3z.cld][2] | Map approval-binding (Loopjacking) paper to the sudo gate epic for a reading-list report | 1 |
| read-by | [agent:research.3z.final][3] | Verify bead title/status before citing it in consolidated reading-list report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.134.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3z.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3z.final/README.md

<!-- sase:referenced-by:end -->
