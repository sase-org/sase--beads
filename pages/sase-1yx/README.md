# Bead: sase-1yx — Bob → SASE agent loop · epics 2–5

[Bead Pages](../README.md) / sase-1yx

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.land`
**Created:** 2026-12-15 15:40:19 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_loop_umbrella.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md

<!-- sase:links:end -->

## Description

#agent on an open Bob task yields one named SASE worker and a truthful 20-second review; each loop epic is built unattended and goes live only through its own rollout gate

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1yx.1](sase-1yx.1.md) | Prep · supersede the dev hop-3 planner and give this epic one Bob chip | ✓ closed | small | 2026-12-15 | 1 | 0 |
| [sase-1yx.10](sase-1yx.10.md) | Epic 5 · delight, answer from the card, status counts, goals | ◐ in_progress | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.11](sase-1yx.11.md) | Go live · epic 5 delight | ◐ in_progress | small | 2026-12-15 | 1 | 0 |
| [sase-1yx.2](sase-1yx.2.md) | Rails · survive reboots and failed gates for a multi-week run | ◐ in_progress | large | 2026-12-15 | 1 | 0 |
| [sase-1yx.3](sase-1yx.3.md) | Pilot · identity live on every host, stuck agent notes settled | ✓ closed | medium | 2026-12-15 | 1 | 0 |
| [sase-1yx.4](sase-1yx.4.md) | Epic 2 · #agent dispatch: one tag becomes one named, gated worker | ◐ in_progress | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.5](sase-1yx.5.md) | Go live · epic 2 dispatch on athena | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [sase-1yx.6](sase-1yx.6.md) | Epic 3 · enforcement, approved launch, honest review, Agent Card actions | ◐ in_progress | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.7](sase-1yx.7.md) | Go live · epic 3 approved launch and the Agent Card | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [sase-1yx.8](sase-1yx.8.md) | Epic 4 · real mix, plan and research delegation, Delegate, Agents dash | ◐ in_progress | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.9](sase-1yx.9.md) | Go live · epic 4 plan and research modes | ◐ in_progress | small | 2026-12-15 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1yx: Bob → SASE agent loop · epics 2–5 [in_progress]"]
    n1["sase-1yx.1: Prep · supersede the dev hop-3 planner and give this epic one Bob chip [closed]"]
    n2["sase-1yx.10: Epic 5 · delight, answer from the card, status counts, goals [in_progress]"]
    n3["sase-1yx.11: Go live · epic 5 delight [in_progress]"]
    n4["sase-1yx.2: Rails · survive reboots and failed gates for a multi-week run [in_progress]"]
    n5["sase-1yx.2.1: Rails · survive reboots and failed gates for a multi-week run [in_progress]"]
    n6["sase-1yx.2.1.1: Re-arm dead epic waiters after a reboot [in_progress]"]
    n7["sase-1yx.2.1.1.1: Rearm · relaunch epic waiters a reboot killed [in_progress]"]
    n8["sase-1yx.2.1.1.1.1: sase-core epic re-arm reducer and its Python facade [in_progress]"]
    n9["sase-1yx.2.1.1.1.2: Re-arm fact collection, durable submission, and launch guard [in_progress]"]
    n10["sase-1yx.2.1.1.1.3: The epic_rearm scheduler job, notices, report mode, and docs [in_progress]"]
    n11["sase-1yx.2.1.1.1.4: Same-boot crash notices and the land-agent jump [in_progress]"]
    n12["sase-1yx.2.1.2: Reboot-lost monitors notify, and pure sleep monitors re-arm [in_progress]"]
    n13["sase-1yx.2.1.3: An accepted_failed gate takes its declared failed branch [closed]"]
    n14["sase-1yx.2.1.4: Killing an agent row never kills a live gate turn [in_progress]"]
    n15["sase-1yx.2.1.5: Agent-opened sase checkouts build a current sase_core_rs [in_progress]"]
    n16["sase-1yx.2.1.6: install-dev keeps git, URL, and path plugin sources [closed]"]
    n17["sase-1yx.2.1.7: Bead-wait docs describe cross-project routing [closed]"]
    n18["sase-1yx.2.1.8: Rollout manifest and the install gate [in_progress]"]
    n19["sase-1yx.3: Pilot · identity live on every host, stuck agent notes settled [closed]"]
    n20["sase-1yx.4: Epic 2 · #agent dispatch: one tag becomes one named, gated worker [in_progress]"]
    n21["sase-1yx.4.1: Bob loop epic 2 · #agent dispatch: one tag becomes one named, gated worker [in_progress]"]
    n22["sase-1yx.4.1.1: bob-cli · agents.writer pin, intent digest, twin-safe anchor verb, fault points [in_progress]"]
    n23["sase-1yx.4.1.10: sase-bob · one \"Launch &lt;bead&gt;?\" gate per request, drift re-check, Drop, revoke [in_progress]"]
    n24["sase-1yx.4.1.11: sase-bob · harvest, closed-task reconciliation, notifications, auto intake trip [in_progress]"]
    n25["sase-1yx.4.1.12: sase-bob · crash-boundary, privacy-sentinel and timing suite against a real bob [in_progress]"]
    n26["sase-1yx.4.1.2: bob-cli · refuse #agent family adds from every remaining direct writer (dev-a) [in_progress]"]
    n27["sase-1yx.4.1.3: sase-bob · dispatch config, athena ledger, bob task type, strict routing and exposure [closed]"]
    n28["sase-1yx.4.1.4: bob-cli · claim mode, request adoption, reserved states, true run facts (dev-c) [in_progress]"]
    n29["sase-1yx.4.1.5: bob-cli · bob agents refuse and the marker-parameterized warning row [in_progress]"]
    n30["sase-1yx.4.1.6: bob-plugins · reserved-state chip words, Checking, reasons; dev-d and dev-g [in_progress]"]
    n31["sase-1yx.4.1.7: sase-bob · default-off routine tick: observe, settle, qualify, anchor, reserve, refuse [in_progress]"]
    n32["sase-1yx.4.1.8: sase-bob · draft the bob bead and claim the task [in_progress]"]
    n33["sase-1yx.4.1.9: bob-plugins · the view-only Agent Card [in_progress]"]
    n34["sase-1yx.5: Go live · epic 2 dispatch on athena [in_progress]"]
    n35["sase-1yx.6: Epic 3 · enforcement, approved launch, honest review, Agent Card actions [in_progress]"]
    n36["sase-1yx.7: Go live · epic 3 approved launch and the Agent Card [in_progress]"]
    n37["sase-1yx.8: Epic 4 · real mix, plan and research delegation, Delegate, Agents dash [in_progress]"]
    n38["sase-1yx.9: Go live · epic 4 plan and research modes [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n7 --> n11
    n5 --> n12
    n5 --> n13
    n5 --> n14
    n5 --> n15
    n5 --> n16
    n5 --> n17
    n5 --> n18
    n0 --> n19
    n0 --> n20
    n20 --> n21
    n21 --> n22
    n21 --> n23
    n21 --> n24
    n21 --> n25
    n21 --> n26
    n21 --> n27
    n21 --> n28
    n21 --> n29
    n21 --> n30
    n21 --> n31
    n21 --> n32
    n21 --> n33
    n0 --> n34
    n0 --> n35
    n0 --> n36
    n0 --> n37
    n0 --> n38
    n1 -.-> n20
    n2 -.-> n3
    n4 -.-> n35
    n6 -.-> n12
    n6 -.-> n18
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n11
    n12 -.-> n18
    n13 -.-> n14
    n13 -.-> n18
    n14 -.-> n18
    n15 -.-> n18
    n16 -.-> n18
    n17 -.-> n18
    n19 -.-> n34
    n20 -.-> n34
    n20 -.-> n35
    n22 -.-> n28
    n22 -.-> n29
    n22 -.-> n31
    n23 -.-> n24
    n24 -.-> n25
    n27 -.-> n31
    n28 -.-> n30
    n28 -.-> n32
    n29 -.-> n31
    n30 -.-> n33
    n31 -.-> n32
    n32 -.-> n23
    n34 -.-> n36
    n35 -.-> n36
    n35 -.-> n37
    n36 -.-> n38
    n37 -.-> n2
    n37 -.-> n38
    n38 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.1/README.md) | [sase-1yx.1](sase-1yx.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10/README.md) | [sase-1yx.10](sase-1yx.10.md) | 0 |
| [bbugyi200.athena.sase-1yx.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.11/README.md) | [sase-1yx.11](sase-1yx.11.md) | 0 |
| [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) | [sase-1yx.2](sase-1yx.2.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) | [sase-1yx.2.1.1](sase-1yx.2.1.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.1/README.md) | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.2/README.md) | [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md) | [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.4/README.md) | [sase-1yx.2.1.1.1.4](sase-1yx.2.1.1.1.4.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md) | [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.2/README.md) | [sase-1yx.2.1.2](sase-1yx.2.1.2.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.3/README.md) | [sase-1yx.2.1.3](sase-1yx.2.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4/README.md) | [sase-1yx.2.1.4](sase-1yx.2.1.4.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md) | [sase-1yx.2.1.5](sase-1yx.2.1.5.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.6/README.md) | [sase-1yx.2.1.6](sase-1yx.2.1.6.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.7/README.md) | [sase-1yx.2.1.7](sase-1yx.2.1.7.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.8/README.md) | [sase-1yx.2.1.8](sase-1yx.2.1.8.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) | [sase-1yx.2.1](sase-1yx.2.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.3.md) | [sase-1yx.3](sase-1yx.3.md) | 0 |
| [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) | [sase-1yx.4](sase-1yx.4.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.1/README.md) | [sase-1yx.4.1.1](sase-1yx.4.1.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md) | [sase-1yx.4.1.10](sase-1yx.4.1.10.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.11/README.md) | [sase-1yx.4.1.11](sase-1yx.4.1.11.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.12](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.12/README.md) | [sase-1yx.4.1.12](sase-1yx.4.1.12.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.2/README.md) | [sase-1yx.4.1.2](sase-1yx.4.1.2.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.3/README.md) | [sase-1yx.4.1.3](sase-1yx.4.1.3.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md) | [sase-1yx.4.1.4](sase-1yx.4.1.4.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.5/README.md) | [sase-1yx.4.1.5](sase-1yx.4.1.5.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.6/README.md) | [sase-1yx.4.1.6](sase-1yx.4.1.6.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.7/README.md) | [sase-1yx.4.1.7](sase-1yx.4.1.7.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md) | [sase-1yx.4.1.8](sase-1yx.4.1.8.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.9/README.md) | [sase-1yx.4.1.9](sase-1yx.4.1.9.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md) | [sase-1yx.4.1](sase-1yx.4.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.5/README.md) | [sase-1yx.5](sase-1yx.5.md) | 0 |
| [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6/README.md) | [sase-1yx.6](sase-1yx.6.md) | 0 |
| [bbugyi200.athena.sase-1yx.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.7/README.md) | [sase-1yx.7](sase-1yx.7.md) | 0 |
| [bbugyi200.athena.sase-1yx.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8/README.md) | [sase-1yx.8](sase-1yx.8.md) | 0 |
| [bbugyi200.athena.sase-1yx.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.9/README.md) | [sase-1yx.9](sase-1yx.9.md) | 0 |
| [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) | [sase-1yx](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5d35c39`](https://github.com/sase-org/sase/commit/5d35c390322f2984fa7b00c50c17362d01457c0a) | fix(gate-turn): take a declared failed branch when an accepted gate command fails | [sase-1yx.2.1.3](sase-1yx.2.1.3.md) | 2026-12-15 19:24:46 EST |
| sase | [`04155e7`](https://github.com/sase-org/sase/commit/04155e757dd2ede61f68caa4616bb5adfca3d4fb) | fix(install): keep git, URL, and path plugin sources in install-dev planning | [sase-1yx.2.1.6](sase-1yx.2.1.6.md) | 2026-12-15 19:31:29 EST |
| sase | [`d579004`](https://github.com/sase-org/sase/commit/d579004b2c7f5ac5d2c91a8078773d9311c215cd) | docs(wait): describe cross-project routing for bead= waits | [sase-1yx.2.1.7](sase-1yx.2.1.7.md) | 2026-12-15 19:38:44 EST |
