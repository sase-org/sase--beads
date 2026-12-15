# Bead: sase-1ot — Rotate and purge the 27 historical secret-scanner hits in public sase--agents history (owner-approved remediation)

[Bead Pages](../README.md) / sase-1ot

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1oh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.land.md) · **Size:** large
**Created:** 2026-10-27 07:27:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1dp][1] | Source task whose build epic produced the private audit and the owner-approved remediation request |
| related | [bead:sase-1or][2] | Adjacent GH013 recovery gap in the same agents publisher; a history rewrite must not trigger re-push storms |

_Plus 14 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1dp/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1or/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-1oh.5 (notes #4-#6) and child lander sase-1oh.5.1.land--3; triaged by the sase-1oh land agent.

The private audit of the published `sase-org/sase--agents` sidecar ran at tip 5066d26a with core scanner rules v1. It scanned 138525 tracked files: 138497 clean, 27 hits, 1 skipped, 0 errors. The full per-finding report (paths and rule ids only, never values) is the private attachment `audit-report.md` (sha256:53a690592ee5dd1488af5287bc4be8af05a491b20f15e9be8ceb9e9259a766a6) on bead sase-1oh.5. Rollout material for the same audit is the private `rollout-gate-material.md` (sha256:e20f23a3cd69be332b03da0cf767281c81edd8207f0be29e0e891e7cb7ff978f) on sase-1oh.5.

On 2026-10-27 the owner answered historical-remediation gate custom-57bc7a62-1331-4a3b-900d-a1b2d4612e5d with `approve` and scope `both`: credential rotation and a history purge. That gate only recorded the request; nothing was rotated, rewritten or force-pushed.

Since sase-1oh.5.1 landed, new publications are scanned and withheld, and push protection is enabled on sase--agents only. The 27 historical hits remain in public git history.

Remaining work:
1. **Triage each finding** from the private report without printing values: known-value vs credential-pattern vs env-dump, and whether the matched value is a live credential, a test or placeholder, or a false positive.
2. **Prepare a human rotation checklist** for every live credential: which service, and who rotates it. Rotation is human work; agents never handle the values.
3. **Design a reviewed history-purge procedure for sase--agents.** Cover:
   - the tool (for example git filter-repo with a path or blob list derived from the report);
   - the coordinated force-push;
   - re-cloning or resetting every hidden and primary sidecar clone on athena, apollo and mac;
   - publication outbox and ledger consistency afterwards;
   - GitHub cache and fork caveats.

   Propose execution only through `/sase_gate`. Never rewrite history without that approval.
4. **Re-run the private audit** on the purged tip and record aggregates only.

---

\## Bug

- **Location:** `sase-org/sase--agents published history (tip 5066d26a); private report audit-report.md on sase-1oh.5`

Re-run the sase-1oh.5.1.5 private audit: core attachment scanner rules v1 over a local checkout of the published sase--agents tip, counting outcomes only. It reported 27 hits in 138525 files.

Possible live credentials in a public repo's history. New publications are protected, but the historical exposure persists until rotation and purge.

## Notes

[2026-11-05T00:16:52Z · sase-1r8.land] RELATED (handoff from epic sase-1r8, proposed by phase sase-1r8.6 note #1; recorded by sase-1r8.land 2026-11-04): the 27 historical hits were counted under attachment scanner rules v1. sase-core 542448a0 (sase-1r8.1) bumped ATTACHMENT_SCANNER_RULES_VERSION to 2: every prefix-literal credential rule (github, openai, anthropic, google, aws, slack, telegram, stripe, pem, jwt) now requires a left token boundary (line start or a char outside [A-Za-z0-9_-]), and openai-key/anthropic-key also require a digit or uppercase letter in the key body. On athena this alone superseded 15 v1 false-positive publication blocks (mostly openai-key matches inside hyphenated task-... names). Before any rotation checklist or history purge, re-run the private audit of the published sase--agents tip under the installed rules v2 (sase_core_rs.attachment_scanner_rules_version() == 2) and triage only the hits that survive; record aggregates only.

## +1 Evidence

> **+1** by `sase-1ou.5.1.land` · 2026-10-28 14:53:04 EDT
> **Observed since:** 2026-10-28 14:40:36 EDT
>
> OWNER DECLINE / LANDING EVIDENCE (sase-1ou.5.1.land, 2026-10-28): proposed by sase-1ou.5.1.4 note 7. Verified the durable result of gate custom-b52a9f2c-76c5-4d6c-af5b-a700faf05d10: source=tui, selected=[reject], outcome=owner_reject, production_changed=false, rewrite_attempted=false, purge_pending=true. The reject command is a no-op JSON recorder. The prior gate timed out; that timeout was not treated as consent or deferral. Fresh advertised agents main db5a6c9515104553fb95e5c414a5ca8e54e50f20 is 2 ordinary commits after rejection snapshot a7a40e22624ad1dcc3578fba04c81b199487ed6f; audit tip 5066d26a4b234769f48be023e92038d9d9727c0f remains an ancestor. Historical remediation is NOT complete; leave this task open. No new owner attestations or live-history clean claim exists.
>
> Future work only if the owner requests renewed remediation: carry phase sase-1ou.5.1.2 note 2 (refresh Mac versions and verify protection before trusting it); phase .3 note 2 (fresh refs and owner classification of 15 additional history hits, reconcile removal manifest, pin filter tool, complete before/after rehearsal); phase .3 note 4 (check repository and organization protection and use explicit expected-old leases). These are prerequisites of this existing task, not new independent tasks. All 27 original findings still lacked owner attestations in the reviewed packet.
>
> Phase .3 note 3: fleet bundle SHA256 70cd3ea90a7f3f9109b2a2ace9db79400a3118048fe4422e95270e742ff13c28 is cached locally and 20/20 fixture tests pass. Shared upload still fails with no attachment shared store. Independent raw-marker/canonical-key mismatch reproduces sase-1j7, corroborated there; do not assume another host can fetch the bundle. Existing sase-1db is a separate visibility-hardening issue, not the same root cause.
>
> Integration review at sase d1a576ab4e plus newly fetched base dee47ef979: the epic added private scripts/evidence, no production source commits. Later verified workspace snapshots and reset/replay recovery (42512dc116, 55ebb614f2, 2bb3e813d3, dcb7d2a6e7, c175d66667, d12d712e79; subsequent module splits) must be inventoried as recovery/replay sources in any future purge. Published-base snapshot packs may require old remote objects, so preserve local-only work privately and prove recovery without fetching/republishing contaminated history. Do not restore those snapshots into a purged publisher unchecked. Current agents publication/scanner entry points are unchanged since planning. No rewrite, service stop, clone reset, settings change, or global update was attempted by this lander.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ot: Rotate and purge the 27 historical secret-scanner hits in public sase--agents history (owner-approved remediation) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Check dependencies, active epic coverage, and alternatives to the leading task candidates | 2 |
| read-by | [agent:research.3a.final][2] | Resolve researcher disagreement on security-bead priority (1ot vs 1db) | 1 |
| read-by | [agent:research.3a.gem][3] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.mus][4] | top-10 prioritization research | 1 |
| read-by | [agent:research.4a.cdx][5] | Evaluate high-impact security, data preservation, capacity, and interaction candidates for independent top-seven report | 1 |
| read-by | [agent:research.4a.final][6] | Adjudicate conflicting researcher claims about owner approval for historical secret purge | 1 |
| read-by | [agent:research.4a.gem][7] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.5p.cld][8] | Check whether historical scanner hits were classified as false positives (openai-key task- pattern) | 1 |
| read-by | [agent:research.5p.final][9] | Read description of secret purge bead to see rule breakdown of historical hits | 3 |
| read-by | [agent:research.6j.cdx][10] | Compare other high-impact failures and distinguish bugs from design proposals | 1 |
| read-by | [agent:research.6j.grk][11] | Need full evidence for highest-impact candidate real-bug task beads | 1 |
| read-by | [agent:sase-1ou.5.1.land][12] | Need existing historical exposure task and owner-rejection tracking | 1 |
| read-by | [agent:sase-1ou.6.land--3][13] | Final descendant, resolution, and new-note readiness audit before parent close | 2 |
| read-by | [agent:sase-1r8.land][14] | Triage sase-1r8.6 PROPOSED FOLLOW-UP that names this bead | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5p.cld/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5p.final/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.5.1.land/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[14]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r8.land/README.md

<!-- sase:referenced-by:end -->
