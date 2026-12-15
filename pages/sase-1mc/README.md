# Bead: sase-1mc — Mobile gateway pairing is unauthenticated on loopback, so any local account can mint a bearer token and run agents as the owner

[Bead Pages](../README.md) / sase-1mc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.8l.f1` · **Assignee:** `sase-1mc` · **Size:** large
**Created:** 2026-10-17 09:54:49 EDT · **Closed:** 2026-10-17 13:06:38 EDT

## Description

\## Bug

- **Location:** `sase-core mobile gateway POST /api/v1/session/pair/start + pair/finish; src/sase/integrations/mobile_gateway.py:_request_pairing`

Unverified by execution: derived from the documented contract and the CLI client, not from a live probe.

1. Run the gateway on a multi-user host (`sase mobile gateway start`, bound to `127.0.0.1:7629`).
2. As any *other* local account (for example `sudo -u nobody`), `POST /api/v1/session/pair/start` with `{"schema_version": 1}`. The docs say the response carries the one-time `code` and `pairing_id`.
3. As the same account, `POST /api/v1/session/pair/finish` with that code. The response returns a bearer token.
4. Use the token on authenticated routes (agent launch/kill/upload) to act as the gateway owner.

Evidence:
- `docs/reference/integrations/mobile-gateway.md` ("Only `GET /api/v1/health`, `POST /api/v1/session/pair/start`, and `POST /api/v1/session/pair/finish` are unauthenticated").
- `src/sase/integrations/mobile_gateway.py` `_request_pairing()` sends no credential, so the gateway can't tell its owner's CLI apart from any other local process on loopback TCP.


Loopback is not an auth boundary on a shared host. Any local uid can mint a gateway bearer token and launch SASE agents (unrestricted shells) as the gateway owner. If the owner is in the `docker` group or uses sudo, that is a path to root. It was found while researching a real compromise where an attacker had code execution as a service account. In that incident the gateway was running during the window but no device was paired, so it was not used. The next attacker who knows SASE could use it.

Fix direction (needs a design call): gate `pair/start` on a credential only the owner can read, such as a 0600 host secret file or a Unix socket with SO_PEERCRED uid check. Or deliver the code only through the owner's CLI channel, never in the HTTP response.

## Notes

[2026-10-17T17:06:38Z · sase-1mc--code] Implemented owner-local mobile pairing (plan 202610/owner_only_mobile_pairing.md).

sase-core: pairing challenges are issued only through the protected local store and `mobile_pairing_issue` binding. HTTP POST /api/v1/session/pair/start is gone (404 even with Bearer). Health advertises pairing.issuance=owner_local_v1. Consume is one-attempt, burns matching IDs, and mints at most one token under concurrent finish. Store persists SHA-256 hashes only; Unix 0700/0600, O_NOFOLLOW/openat, fail-closed off Unix.

Verified:
- sase-core `just test -p sase_core mobile_pairing` (28 passed), `just test -p sase_core_py mobile_pairing` (2 passed), gateway pair/session/listener tests, regenerated mobile_api_v1.json
- sase-core `sase tool run check` 179031d4bfcb3b477fb0ab9dfade0b3c succeeded
- sase `just rust-install` then `sase tool run check` 2417cd2fe8ffc7cd6c8cefb5c4072d6d succeeded
- Android `./gradlew testDebugUnitTest lintDebug assembleDebug` BUILD SUCCESSFUL
- Did not edit sase-core-revision.txt (host pin after sase-core lands)

## Lineage

```mermaid
flowchart TD
    n0["sase-1mc: Mobile gateway pairing is unauthenticated on loopback, so any local account can mint a bearer token and run agents as the owner [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1mc](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1mc.md) | [sase-1mc](README.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1mc--code][1] | Need current task bead status and scope before implementing owner-only mobile pairing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1mc.md

<!-- sase:referenced-by:end -->
