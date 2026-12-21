# OpenBelfry Architecture

OpenBelfry is a community-run server: one Docker Compose project (`belfry`) plus browser/phone apps. Caddy is the only public entry point. A default install runs Belfry's own signer (`SIGNER=belfry`), own SQLite register (`REGISTER=belfry`), community relay (rnostr), groups relay (zooid, NIP-29), Blossom, mail, console, chat, and git.

## System map

```mermaid
flowchart LR
  U["Browsers / phone apps"] --> C["Caddy proxy"]
  C --> OB["onboarding :8100"]
  C --> CH["chat :3300 / shipped static"]
  C --> RL["relay (rnostr)"]
  C --> GR["groups-relay (zooid)"]
  C --> BG["blossom-gate :3100"] --> BS["blossom :3000"]
  C --> BK["bunker relay"]
  C --> GT["git :3170"]
  C --> MI["mail-in :2525"]
  C --> VA["vote / village (optional)"]
  OB --> SG["signer :8200 internal"]
  OB --> RL
  OB --> GR
  OB --> BS
  OB --> MI
  OB --> PG["push-gateway (optional)"]
  SG <--> BK
  RL --> RD[("community-relay volumes")]
  GR --> DB[("Postgres")]
  BS --> BD[("blossom-data")]
  OB --> REG[("register-data SQLite / optional Odoo")]
  SG --> SD[("signer-data")]
```

- **Onboarding** (`services/onboarding`, FastAPI, Python 3.12+): API at `belfry.<domain>/api/v1`, console, sign-in, `/connect`, register, mail, push watcher, Blossom auth, background loops.
- **Signer** (`services/signer`, Rust): holds member keys sealed at rest; internal HTTP API on `signer-api:8200`; NIP-46 over the bunker relay; no host port.
- **Chat**: `chat.<domain>` serves shipped static files from `infra/shipped-apps/chat`; source is `open-belfry/chat`. Optional `chat` container (`OSV_APPS=1`) is Coracle.
- **Relays/storage**: `relay` (rnostr), `groups-relay` (zooid), bunker relay service `keycast-relay`, `blossom-gate` → `blossom`, `git` (ngit-grasp), `mail-in` (`belfry_onboarding.mailfront`).
- **Optional/legacy**: Odoo + Postgres, Keycast + Authentik, issuer/verifier/mint/wallet, vote/village/calendar/groups (`OSV_APPS=1`, `EXTRA_APPS`, or migration).

## Hosts, backends, local ports

Ports are Compose host mappings in `infra/docker-compose.yml`; production stops publishing them and routes through Caddy.

| Caddy host/subdomain | Backend | Host port |
|---|---|---|
| `belfry.<domain>` | onboarding: API `/api/v1` → `/api`, console, `/connect`, `/me/login` | `8100:8100` |
| `<domain>` (apex; `www` redirects) | onboarding: site/start, `/events`, `/.well-known/*`, app shortcuts, homepage/nsite | `8100` |
| `chat.<domain>` | shipped chat static; optional `chat` container | `3300:80` |
| `relay.<domain>`, `relay.members.<domain>` | `relay` (rnostr) | `3090:8080` |
| `bunker.<domain>` | `keycast-relay` | `3080:8080` |
| `groups-relay.<domain>` | `groups-relay` (zooid) | `3190:3334` |
| `blossom.<domain>` | `blossom-gate` → `blossom` | `3100:80` |
| `git.<domain>` | `git` (ngit-grasp) | `3170:7334` |
| `pass.<domain>`, `dropbox.<domain>` | onboarding pass/steward/drop-box pages | `8100` |
| `preview.<domain>`, `*.preview.<domain>` | onboarding website previews | `8100` |
| `push.<domain>` | `push-gateway` (`/v1/send`, `/health`; only `PUSH_GATEWAY=1`) | none |
| `vote.<domain>` | `vote` (optional) | `3500:8080` |
| `people.`, `market.`, `photos.`, `programme.<domain>` | `village` four listeners (optional) | `3600/3700/3800/3900` → `8080..8083` |
| `mint.<domain>` | `mint` (optional wallet service) | `3338:8085` |
| `calendar.`, `wallet.`, `groups.<domain>` | static apps (optional) | `3200`, `3400`, `3150` → `80` |
| `login.`, `apps.`, `shop.<domain>` | Authentik (`9000`), Keycast (`3000`), Odoo (`8069`); legacy/Odoo | `9000`, `3000`, `8069` |
| `issuer.`, `verifier.<domain>` | walt.id issuer/verifier (optional) | `7005`, `7004` |

Not Caddy hosts: `mail-in` `2525:2525`; local `mailpit` `8025:8025`; `dovecot`/`mail-submit` are `imap`-profile (production publishes 993/465/587). Postgres/Redis are internal.

## Data stores

- **Register**: default `REGISTER=belfry` keeps SQLite `register.sqlite` in `register-data` (`/data/register`; `REGISTER_PATH=/data/register/register.sqlite`). `REGISTER=odoo` adds Odoo 19 + Postgres 16; Postgres also holds the groups relay database on default installs.
- **Signer**: `signer-data` at `/data` holds `/data/signer.sqlite3`; keys are sealed with `signer_master_key`; custody seed is read-only from `CUSTODY_SEED_DIR` (default `./secrets/custody`). Back up both.
- **Relays/Blossom**: volumes `community-relay-config`, `community-relay-data`, `relay-data`, `blossom-data`; optional `mint-data`, `git-data`, `vote-data`, `imap-mail`. Secrets are files in `infra/secrets/`, not container env vars.

## Auth, API, and E2EE

**Console sign-in (`PASS_SIGNIN=belfry`).** `belfry.<domain>/login?to=…` leads to `/me/login` (`passlogin.py`): e-mail, then a 6-digit mailed code or a passkey. Steps are `/me/login/send`, `/me/login/verify`, `/me/login/passkey/options`, `/me/login/passkey/verify`; they accept only their host's origin and set the host-only `belfry_console` session.

**Chat/phone API.** `belfry.<domain>/api/v1/*` maps to `/api/*` in `console.map_host` (`console.py`). Passwordless login: `POST /api/v1/login/start {"email"}` → 202, then `POST /api/v1/login/verify {"email","code"}` → `signed_in`, `pending`, or `unknown` (`applyverified.py`). Phone apps without a browser use `POST /api/v1/session {"nip05","app","client"}` then `/session/verify {"code"}`, returning `bunker_url`, `pubkey`, `npub`, `nip05` (`sessions.py`). Every call is NIP-98 signed by the device/session key.

**NIP-98.** JSON APIs use no cookies: callers send `Authorization: Nostr <base64 JSON>` with a kind `27235` event whose `u`, `method`, and body-SHA-256 `payload` tags match; `created_at` must be within 60 s; event ids are single-use (`wallet_tokens.check_nip98`, `holder_invites.authenticate`). `discovery.py` installs `/api/*` CORS for `API_CORS_ORIGINS`, the belfry's own hosts, previews, and approved apps; errors keep CORS headers.

**"Sign in with Belfry" for external web apps.** OAuth 2.0 code + PKCE (`connect.py`) on `belfry.<domain>`:

1. Redirect to `/connect/authorize` with `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method=S256` (optional `prompt=none`).
2. The member signs in; an admin must approve the app's redirect URI (scheme/host/path; https, or localhost http for development). Unapproved apps file a signed admin request, approved in the flow.
3. Callback carries `code` and `state`. Exchange at `POST /connect/token` (JSON or form): `grant_type=authorization_code`, `code`, `client_id`, `redirect_uri`, `code_verifier`. Answer: `bunker_url`, `token_type` (`bunker`), `pubkey`, `npub`.
4. Connect to `bunker_url` over NIP-46 on `wss://bunker.<domain>` with the app's own client key; `client_pubkey` may bind it at exchange. Codes are single-use, 5 minutes. `/connect/revoke` and `/connect/logout` complete the flow.

Third-party Nostr remote-signer apps (`nostrconnect://`/`bunker://`) use `/api/v1/remote-apps*` (`docs/remote-apps.md`), with the same key boundary.

**E2EE (format 3).** One key pair per conversation: the sending device makes `K/k`, encrypts `k` to every device of every participant, and every message names `K`. Each session is a device key that never leaves the device; the belfry publishes device lists kind `8570` (public keys only), key envelopes `8571`, messages `8572`, key packs `8573`, asks `8574`, answers `8575`. A new device gets earlier keys only when an older device shares them; removed devices are revoked. Limits: 20 devices/person, 100 devices/people conversation, private groups up to 1000. Private-group files are AES-256-GCM encrypted on the device before Blossom upload. Signer identity keys do not decrypt conversations.
