# Bead: sase-241.1.5 — Replace the ban with a private-only rule

[Bead Pages](../README.md) / [sase-241.1](sase-241.1.md) / sase-241.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-241.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-241.plan.md) · **Assignee:** `sase-241.1.5` · **Size:** medium
**Created:** 2026-12-23 12:56:19 EST · **Closed:** 2026-12-23 17:41:59 EST
**Plan:** [202612/gmail\_tasks\_for\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/gmail_tasks_for_agents.md)

## Description

allow: In sase-bob, replace the blanket Gmail refusals with a private-output rule that fails closed, and prove the full loop in the test sandboxes.

## Notes

[2026-12-23T22:41:38Z · sase-241.1.5] PROPOSED FOLLOW-UP: sase-bob can launch an email task up to a day after its project turns public — Exposure checks read store visibility from a cache of gh answers that is fresh for 24 hours (visibility.py CACHE_TTL), and `sase repo list --json` carries no visibility field, so every store uses it. The recheck before a launch therefore sees the change only once the cached answer expires. This was already true for private_sources; it matters more now that email tasks rely on it. A fix could ask gh again (for_store already takes fresh=True) at the launch recheck of an email or private-source task. docs/dispatch.md#email-tasks states the limit.

[2026-12-23T22:41:44Z · sase-241.1.5] FOR THE LAND AGENT: the sase-20u follow-up in sase-241.1.4 note #1 looks out of date. With sase-research-artifacts 0.3.1 installed from its checkout (that phase had 0.2.0), the research-swarm unit tests and both real-SASE e2e cases it names pass on clean a895922. Only 14 unit failures remain there, all tracked: 7 in sase-22t, 6 in sase-22u, 1 in sase-22k.

[2026-12-23T22:41:59Z · sase-241.1.5] sase-bob: a Gmail Task is refused with gmail_private_required unless every output store of its mode or sase block is private. Public and unknown both refuse, and allow_public does not lift it. The rule is in qualify_exposure, so scan, preview, intake, claims, drafts, redos and the launch recheck share it. The blanket refusals are gone. On a bob without `requests --mail` the old gmail refusal stays and now says to update bob: BobClient reads the help at most once and sets AgentRequest.mail_readable, which defaults to false and so refuses. An unknown store keeps store_unknown as its first reason. New refusal rows, hold reasons and docs are in place. Verified against a debug bob built from bob-cli 07f813051: test_mail.py takes a task with each link form from tag to draft, claim, `sase bob mail`, return and Accept; the task stays open, no new run starts, and #agent again starts generation 2. A project that is public, or turns public before launch, runs nothing. The privacy scan now looks for the made-up email text on every output. Unit tests cover public and unknown stores in direct, plan and research modes and with +project, through intake and claims, with allow_public on. Five planted regressions each made tests fail. All e2e files pass, including real SASE, except test_real_sase_gateway.py, which was not run because it needs a gateway binary. The guarded check (run 0f701c5dd16a51fbda1483cd5fff3962) exits 1 with 16 failures: 14 fail on clean a895922 too (sase-22t, sase-22u, sase-22k); the other 2 were test_cli.py expectations of the bob calls, fixed since, and that file now passes. The whole check was not rerun after that test-only fix. ruff and mypy are clean.

## Dependencies

- **Depends on:** [sase-241.1.4](sase-241.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-241.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.5/README.md) | [sase-241.1.5](sase-241.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@654edd4`](https://github.com/bobs-org/sase-bob/commit/654edd4e733f37b93cf0f7d11218accc7153618c) | feat(dispatch): let agents work email tasks in private projects | [sase-241.1.5](sase-241.1.5.md) | 2026-12-23 17:42:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-241.1.4][1] | Boundary between my phase and the next one, which is also in progress | 1 |
| read-by | [agent:sase-241.1.5][2] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.5/README.md

<!-- sase:referenced-by:end -->
