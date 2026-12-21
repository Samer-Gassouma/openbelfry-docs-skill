---
name: openbelfry-contributor
description: "OpenBelfry contributor workflow for server and chat: repo map, invariant rules, verified build/test commands, and recipes for onboarding API endpoints, chat routes, and external Sign in with Belfry."
---

# OpenBelfry Contributor Skill

Use when editing `open-belfry/server` or `open-belfry/chat`. Requirements in `docs/requirements/*.md` win over older docs; code wins over both. Do not invent paths, env vars, endpoints, kinds, or commands.

## Repo map (anchors)

**server/**
- `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, `Makefile`
- `docs/requirements/*.md` (product rules with IDs), `docs/*.md` (feature contracts), `docs/encrypted.md`, `docs/retries.md`, `docs/pass-sign-in.md`, `docs/remote-apps.md`
- `services/onboarding/pyproject.toml`, `services/onboarding/belfry_onboarding/`
  - `app.py` (`create_app`, registers every route module), `console.py` (`map_host`: `belfry.<domain>/api/v1/*` → `/api/*`), `discovery.py` (`/.well-known/belfry.json`, `/api/me`, `/api/*` CORS), `holder_invites.py` (`ApiError`, `authenticate`, `api_seen`), `retries.py` (`repeatable`, `begin`, `client_id`, `RelayDown`), `wallet_tokens.py` (`check_nip98`), `places.py` (clean endpoint example), `applyverified.py` (`/api/login/*`, `/api/apply/*`), `sessions.py` (`/api/session*`), `connect.py` (`/connect/*` sign-in for apps), `passlogin.py` (`/me/login/*`), `register.py`, `settings.py`
  - `services/onboarding/tests/` (`conftest.py`, `fakes.py`, `test_places.py`, `test_holder_invites.py`, `test_connect.py`)
- `services/signer/` (`Cargo.toml`, `README.md`, `src/*.rs`, `vectors/limits.json`)
- `infra/docker-compose.yml`, `infra/docker-compose.signer.yml`, `infra/proxy/Caddyfile`, `infra/README.md`, `infra/DEPLOY.md`
- `chat/` source is the separate repo `open-belfry/chat`; server ships its build in `infra/shipped-apps/chat`.

**chat/**
- `package.json`, `README.md`, `BELFRY-API.md`, `CONTRIBUTING.md`, `tsconfig.json`, `vite.config.ts`
- `src/config.ts` (hosts, API, relays, sign-in endpoints)
- `src/core/`: `auth.ts`, `conn.ts`, `net.ts`, `signedfetch.ts`, `sync.ts`, `store.ts`, `model.ts`, `actions.ts`, `db.ts`, `direct.ts`, `enc/`
- `src/ui/`: `App.tsx` (hash-route dispatch + lazy views), `common.tsx` (`useRoute`, `go`), `Login.tsx`, components
- `vectors/` (shared contracts), `tools/vectors/check.mjs`

## Commands

```bash
# server: onboarding (from services/onboarding)
python3.12 -m venv .venv && . .venv/bin/activate && pip install -e '.[dev]'
pytest
BELFRY_TEST_SIGNER=belfry pytest
ruff check . && ruff format --check .

# server: signer (from services/signer)
cargo test
cargo clippy --all-targets -- -D warnings

# chat (from chat/)
npm install
npm run dev
npm run typecheck && npm run build
VITE_THEME=belfry npx vite build
node tools/vectors/check.mjs
```

Chat has no `test`/`lint` npm script. Full stack in `server/`: `make up`, `make bootstrap`, `make up-app`, `make smoke`, `make down`, `make logs`, `make test-onboarding` (README notes local smoke may lag production defaults).

## Non-negotiable invariants

- **Auth/API (SRV-40…42):** fixed JSON `error` codes; CORS on `/api/*` errors; `503 relay` with `Retry-After` instead of empty 200; NIP-98 on every signed call; idempotent creates (`client_id`); session endpoints only for chat/approved apps.
- **NIP-98:** `Authorization: Nostr <base64 kind-27235 JSON>`; tags `u`, `method`, `payload` (body SHA-256 when present); timestamp within 60 s; single-use event id; JSON APIs use no cookies.
- **Keys (PRIV-30):** private keys never leave the device that made them or the signer. No key export/import, no "move to my own key", no secrets in logs/URLs/code (`PRIV-31`).
- **Privacy/UI (UI-30…35):** never show npub, hex keys, group/event ids, or tokens as text; use names/slugs, "Somebody", neutral placeholders; in-app links are preview boxes; never render text from a URL; no member PII in code, tests, fixtures, or logs; use `*.test`/`*.invalid` fixtures.
- **Wire contracts:** never invent a kind, tag, or endpoint in one platform; add/update contract + shared vectors (`chat/vectors/`, `services/signer/vectors/limits.json`) before shipping. Prefer existing NIPs.
- **Encryption:** format 3 E2EE has one conversation keypair per conversation, device lists kind `8570`, envelopes `8571`, messages `8572`, key packs `8573`, asks/answers `8574`/`8575`; identity keys do not decrypt conversations.
- **Idempotency:** `client_id` is 8–64 `[A-Za-z0-9-]`; 24 h replay with `X-Belfry-Replayed: 1`; no retention for session answers.

## Recipe A — add an onboarding API endpoint

1. Read the contract/requirements; prefer changing an existing endpoint if no new wire shape is needed.
2. Add `services/onboarding/belfry_onboarding/<name>.py` with `register(app: FastAPI)`. Define `/api/<name>` (public URL `belfry.<domain>/api/v1/<name>`); use `run_in_threadpool` for blocking work.
3. For signed calls: read raw body, call `holder_invites.authenticate(svc, request.app.state.api_seen, request.headers.get("authorization"), method, "/api/<name>", body)`, then check the member/pass in the register.
4. For writes: `@retries.repeatable` on the handler; parse JSON object (`400 invalid_json` otherwise); after authenticating call `await retries.begin(request, who, data)`.
5. Raise `ApiError(status, "fixed_code", "message")` for every refusal; return `JSONResponse` with `Cache-Control: no-store`. Do not swallow relay failures.
6. Register `<name>.register(app)` in `create_app()` in `app.py`; keep `holder_invites.register(app)` and `discovery.register(app)`.
7. Add `services/onboarding/tests/test_<name>.py` using `TestClient(create_app(services))`, fakes, NIP-98 helper from `tests/test_holder_invites.py`; test 401/403, replay, fixed errors, CORS on errors, no PII.
8. Run `pytest tests/test_<name>.py`, then `pytest` and `ruff check . && ruff format --check .`.

## Recipe B — add a chat view/route

1. Put reusable logic in `chat/src/core/` (no UI). Use `belfryFetch` from `src/core/net.ts` for public/time-bounded reads; use `signedFetch` from `src/core/sync.ts` for NIP-98 API calls.
2. Add `src/ui/<Name>.tsx`; routes are hash segments read by `useRoute()` and changed with `go('...')` (`src/ui/common.tsx`).
3. In `src/ui/App.tsx`, lazy-load: `const <Name> = lazyOf(() => import('./<Name>'), '<Export>')`; add `else if (section === '<route>') view = <<Name> />` in `<Village>` dispatch. Only special-case pre-login routes in `App()`.
4. No npub/hex ids/tokens/URL text in UI; use names, slugs, preview boxes; no PII.
5. Run `npm run typecheck && npm run build`; add `VITE_THEME=belfry npx vite build` if config/theme/index changed; run `node tools/vectors/check.mjs` if model/vector behavior changed.

## Recipe C — "Sign in with Belfry" in an external web app

1. Register/approve the app's redirect URI with the belfry admins (`https`, or `http` on `localhost` for development). Unapproved apps create a signed admin request when a member signs in; approval happens in the flow.
2. Browser redirect to `https://belfry.<domain>/connect/authorize?client_id=…&redirect_uri=…&state=…&code_challenge=…&code_challenge_method=S256` (`prompt=none` only for silent attempts). PKCE S256 required.
3. On callback, verify `state`; exchange at `POST https://belfry.<domain>/connect/token` (JSON or form) with `grant_type=authorization_code`, `code`, `client_id`, `redirect_uri`, `code_verifier`. Code is single-use, 5 minutes.
4. Response has `bunker_url`, `token_type: "bunker"`, `pubkey`, `npub`. Connect a NIP-46 client using the app's fresh client key and `bunker_url` on `wss://bunker.<domain>`; optionally pass `client_pubkey` at token exchange to bind the key up front. Never expect or store a private key.
5. Handle `error=access_denied` / `login_required` without rendering URL text; logout with `/connect/logout` and revoke with `/connect/revoke`. This is separate from `/api/v1/remote-apps*` (`docs/remote-apps.md`) for `nostrconnect://`/`bunker://` remote signer apps.
