# Contributing to OpenBelfry

Core repos: `open-belfry/server` (onboarding API, signer, relay config, proxy, contracts) and `open-belfry/chat` (TypeScript/React PWA served at `chat.<domain>`). Requirements in `docs/requirements/*.md` outrank older docs; code is the last word when they disagree.

## Prerequisites

- Docker with Compose v2, `make`, `curl`, `jq`, `python3`, `openssl`, about 6 GB RAM for the full local stack.
- Python 3.12+ for `services/onboarding` (repo docs use `python3.12 -m venv` + `pip`; `uv` is fine if you use it).
- Node 20+ and npm for chat.
- Rust/Cargo for `services/signer`.
- `pytest`/`ruff` come from the onboarding `dev` extra (`pip install -e '.[dev]'`).

## Clone and run locally

```bash
git clone https://github.com/open-belfry/server.git
git clone https://github.com/open-belfry/chat.git
```

Onboarding directly (no external services; tests use in-process fakes):

```bash
cd server/services/onboarding
python3.12 -m venv .venv
. .venv/bin/activate
pip install -e '.[dev]'
uvicorn belfry_onboarding.app:app --port 8100 --http h11
```

`--http h11` is required for the walt.id Java client. Full Compose stack from `server/`:

```bash
make up          # postgres, odoo, authentik, keycast, relay (not onboarding)
make bootstrap   # databases/users/tokens/secrets
make up-app      # build + start onboarding and apps
make smoke       # end-to-end check
make down        # keep volumes; make logs follows logs
```

`README.md` warns that the local stack/smoke test has not been re-verified against the production default (`SIGNER=belfry`, `REGISTER=belfry`); read `make` output before assuming it passes.

Chat:

```bash
cd chat
npm install
npm run dev      # vite --host
```

## Add a backend endpoint (`services/onboarding`)

1. **Contract first.** Read the relevant `docs/requirements/*.md` and `docs/*.md`. Never invent a kind, tag, or endpoint in one platform: write the contract and shared vectors before shipping; prefer an existing NIP.
2. **Create a module** `services/onboarding/belfry_onboarding/<name>.py` exposing `register(app: FastAPI) -> None`. Define routes at `/api/<name>`; `belfry.<domain>/api/v1/<name>` is rewritten to `/api/<name>` by `console.map_host` (`console.py`). Use `run_in_threadpool` for blocking I/O.
3. **Authenticate.** For signed calls, read the raw body and call `holder_invites.authenticate(svc, request.app.state.api_seen, request.headers.get("authorization"), method, "/api/<name>", body)`; it returns the signing pubkey. It checks NIP-98 kind `27235`, id/signature, `created_at` within 60 s, `method`, `u` (including `belfry.<domain>/api/v1/...`), payload SHA-256, and single-use event ids. Check active membership/pass with register helpers when the call requires a member.
4. **Make writes idempotent.** Annotate the handler with `@retries.repeatable`; after signature and JSON parsing call `await retries.begin(request, who, data)` (`retries.py`). Optional `client_id` is 8–64 chars of `A-Za-z0-9-`; first 2xx JSON answer is kept 24 h and replayed with `X-Belfry-Replayed: 1`; concurrent repeat is 409 `in_progress`. Never retain answers carrying a session (`bunker_url`). See `docs/retries.md`.
5. **Errors and CORS.** Parse JSON strictly (`400 invalid_json` for non-objects) and raise `ApiError(status, "fixed_code", "message")` (`holder_invites.py`). Its handler returns `{"error", "message"}` with `Cache-Control: no-store`; the `/api/*` CORS middleware in `discovery.py` keeps CORS headers on API errors. A relay failure must be `503 relay` with `Retry-After`, never an empty 200 (`retries.strictly`/`run`). Log no secrets, tokens, full e-mails, or member PII.
6. **Register it** in `create_app()` in `belfry_onboarding/app.py` beside existing calls such as `places.register(app)`. `holder_invites.register(app)` must remain (it installs `api_seen` and the `ApiError` handler); `discovery.register(app)` installs `/api/*` CORS.
7. **Test** in `services/onboarding/tests/test_<name>.py`. Use the `TestClient(create_app(services))` fixture pattern and in-memory fakes (`tests/fakes.py`); for the own-register path use SQLite `Register` as in `tests/test_places.py` (`rsvc`). Sign NIP-98 requests with the helper pattern in `tests/test_holder_invites.py` (`nip98`, `post`). Cover auth rejection, replay/`client_id`, fixed error codes, CORS on errors, and use reserved domains (`*.test`, `*.invalid`) with no real PII.
8. Run targeted tests, then the checks below.

## Add a UI view/route (`chat`)

1. **Logic lives in `chat/src/core/`** (no UI): models, store, IndexedDB, outbox, actions, encryption, auth. Put reusable logic there; the UI calls it. Use `belfryFetch` (`src/core/net.ts`) for public/time-bounded calls and `signedFetch` (`src/core/sync.ts`) for NIP-98 JSON APIs; keep offline-first outbox behavior.
2. **Create the screen** in `chat/src/ui/<Name>.tsx` (React + TypeScript). Read routes with `useRoute()` and navigate with `go('...')` from `src/ui/common.tsx`; routes are hash paths (`#/...`).
3. **Wire the route** in `chat/src/ui/App.tsx`: lazy-load with the existing `lazyOf(() => import('./<Name>'), '<Export>')` helper, then add an `else if (section === '<route>') view = <... />` branch in the `<Village>` route dispatch. Add direct `useRoute()` checks only for routes that must work before login.
4. **Follow UI rules.** No npub, hex key, group/event id, or token as text (UI-30…35): use names, "Somebody", neutral placeholders; event links use slugs; the belfry's service keys never show as people; in-app links render as preview boxes. Never render text from the URL. No member PII.
5. **Verify:** `npm run typecheck`, `npm run build`, and `VITE_THEME=belfry npx vite build` when touching config/theme/index. If model or wire behavior changed, run `node tools/vectors/check.mjs`. Try the screen with `npm run dev` (`?backend=demo` keeps data local).

## Verification commands

```bash
# Onboarding (from services/onboarding; or `make test-onboarding` from repo root)
pytest
BELFRY_TEST_SIGNER=belfry pytest
ruff check . && ruff format --check .

# Signer (from services/signer)
cargo test
cargo clippy --all-targets -- -D warnings
BUNKER_TEST_RELAY=ws://127.0.0.1:7791 cargo test -- --ignored

# Chat (from chat root)
npm run typecheck && npm run build
VITE_THEME=belfry npx vite build
node tools/vectors/check.mjs
```

`package.json` has no `test` or `lint` script; typecheck, builds, and vector/Node scripts are the gates.

## Git, PRs, pitfalls

- `main` is protected. Branch from updated `main` (`feat/...`, `fix/...`); keep commits small and atomic with tests included; imperative subject, short why; do not add AI/tool co-author trailers. Stage files by path, never `git add -A`.
- Never commit `infra/.env`, `infra/secrets/`, keys, custody seeds, `*.sqlite*`, `dist/`, `node_modules/`, `tsconfig.tsbuildinfo`, or generated test/vector bundles.
- A PR states which requirement/contract it serves, commands run and results, and any deploy-time action (env vars, CLI steps, migrations).
- **SRV-40…42:** fixed JSON `error` codes, CORS also on errors, `503 relay` instead of empty 200, NIP-98 on every signed call, idempotent creates; session endpoints serve only the chat and approved apps.
- **PRIV-30:** a private key never leaves the machine that made it. No key export/import or "move to my own key"; keys live only in the signer (or on the device that made them). Never print secrets (`PRIV-31`).
- **No PII** in code, fixtures, tests, logs, or pages; never log full e-mail addresses or tokens. Never render text from a URL.
- **Wire formats are shared contracts** with vectors (`chat/vectors/`, `services/signer/vectors/limits.json`, onboarding vector tests); do not change a kind, tag, or endpoint without the contract and all-platform vectors.
- Keep community-specific look out of code (SRV-3: one base theme, looks are theme folders).
