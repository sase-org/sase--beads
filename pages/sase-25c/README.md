# Bead: sase-25c — Warn before a fleet machine credential expires

[Bead Pages](../README.md) / sase-25c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.research.sase-25a.final/README.md) · **Size:** large
**Created:** 2026-12-26 19:36:25 EST

## Description

Warn before a fleet credential expires. Fleet credentials last 90 days (`FLEET_CREDENTIAL_TTL_SECONDS` in sase-core `crates/sase_gateway/src/fleet_auth.rs`), and the controller already stores `expires_at_unix` in `src/sase/dispatch/credentials.py`, but nothing reads it to warn. `sase machine list`, `sase doctor` and a notification could say "apollo's credential expires in 7 days; run `sase machine repair apollo`".

Evidence: on 2026-12-27 `sase machine status apollo` on athena returned `hello failed: credential_expired`. The sase-25a cld report dates the expiry to 2026-12-08, so the link was down for about 19 days with nothing filed or announced.

---

\## Feature proposal

Warn before a fleet credential expires. Fleet credentials last 90 days (`FLEET_CREDENTIAL_TTL_SECONDS` in sase-core `crates/sase_gateway/src/fleet_auth.rs`), and the controller already stores `expires_at_unix` in `src/sase/dispatch/credentials.py`, but nothing reads it to warn. `sase machine list`, `sase doctor` and a notification could say "apollo's credential expires in 7 days; run `sase machine repair apollo`".

Evidence: on 2026-12-27 `sase machine status apollo` on athena returned `hello failed: credential_expired`. The sase-25a cld report dates the expiry to 2026-12-08, so the link was down for about 19 days with nothing filed or announced.


The sase-25a research recommends a Telegram design that does not use the fleet link, so this is independent of that task.

## References

- file:explicit:5d45a696b621e7632a7216b8

## Lineage

```mermaid
flowchart TD
    n0["sase-25c: Warn before a fleet machine credential expires [open]"]
```
