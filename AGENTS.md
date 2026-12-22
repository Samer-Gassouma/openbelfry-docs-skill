# OpenBelfry Agent Instructions

Drop-in repo-root instructions for Codex, Cursor, Claude Code, and OpenCode. Read the kit docs before editing: `.openbelfry/ARCHITECTURE.md`, `.openbelfry/CONTRIBUTING.md`, and `.openbelfry/SKILL.md` (fall back to the kit root if not installed).

**Scope:** core OpenBelfry in `open-belfry/server` and `open-belfry/chat`. Requirements in `server/docs/requirements/*.md` beat older docs; code beats docs. Never invent paths, ports, env vars, endpoints, kinds, or commands.

## Hard invariants

- **Keys (PRIV-30):** private keys never leave the device that made them or `services/signer`. No export/import or "move to my own key". No secrets in code, URLs, logs, or commits (PRIV-31).
- **API (SRV-40…42):** every endpoint returns fixed JSON `{"error", "message"}` codes; `/api/*` CORS stays on errors; relay failure is `503 relay` with `Retry-After`, never an empty 200; NIP-98 on signed calls; idempotent creates (`client_id`); session endpoints only for chat/approved apps.
- **NIP-98:** `Authorization: Nostr <base64 kind-27235 event>`; `u`, `method`, `payload` (body SHA-256) tags; timestamp within 60 s; single-use event id; no cookies for JSON APIs.
- **Privacy/UI (UI-30…35):** never show npub, hex keys, group/event ids, or tokens as text; use names, slugs, "Somebody", neutral placeholders; in-app links are preview boxes; never render text from the URL; no member PII in code, tests, fixtures, or logs (fixtures use `*.test`/`*.invalid`).
- **Wire contracts:** do not invent a format in one platform. Update `server/docs/*.md` and shared vectors (`chat/vectors/`, `services/signer/vectors/limits.json`) before code; prefer existing NIPs.
- **E2EE format 3:** one conversation key per conversation; device lists kind 8570; envelopes 8571; messages 8572; key packs 8573; asks/answers 8574/8575. Identity keys do not decrypt conversations.
- **No community look in code** (SRV-3): base theme only; looks are theme folders.
- **Idempotency:** `client_id` is 8–64 `[A-Za-z0-9-]`; first 2xx JSON answer kept 24 h and replayed with `X-Belfry-Replayed: 1`; never retain answers with `bunker_url`.

## Verify before claiming done

```bash
# server repo, from services/onboarding
pytest
BELFRY_TEST_SIGNER=belfry pytest
ruff check . && ruff format --check .

# server repo, from services/signer
cargo test
cargo clippy --all-targets -- -D warnings

# chat repo root (no test/lint npm scripts)
npm run typecheck && npm run build
VITE_THEME=belfry npx vite build
node tools/vectors/check.mjs
```

Run targeted tests for changed files, then the relevant full commands. Report failures with output; do not say a step passed if it was skipped.

## Workflow

- Branch from updated `main` (`feat/...`, `fix/...`); stage files by path, never `git add -A`.
- Keep commits atomic with tests; imperative subject; no AI/tool co-author trailers.
- Do not commit `infra/.env`, `infra/secrets/`, keys, custody seeds, `*.sqlite*`, `dist/`, `node_modules/`, `tsconfig.tsbuildinfo`, or generated vector/test bundles.
- PRs state requirement/contract served, commands run with results, and deploy-time actions.
- For recipes (onboarding endpoint, chat route, external "Sign in with Belfry" via `belfry.<domain>/connect`), follow `.openbelfry/SKILL.md`.
