# OpenBelfry Contributor Walkthrough — Video Script (6 min)

**Target:** Fedora Linux (Katana laptop). Terminal, editor, browser with GitHub open. Fork the repos first, clone your forks into one workspace, and use a large font with notifications off.
**Demo feature:** a tiny end-to-end `ping` endpoint plus a chat screen, using the same patterns as production code.

## 0:00–0:30 — Hook

**Screen:** `server/` repo root and the architecture diagram from this kit.
**Narration:** "This is OpenBelfry: an onboarding API, own signer, Nostr relays, Blossom storage, and a web chat. In six minutes we will clone it on Fedora, run the real test suites, add a small working feature, and open a clean PR. Every command and path here is from the repo."

## 0:30–1:15 — Fresh clone and branch

```bash
git clone https://github.com/open-belfry/server.git
git clone https://github.com/open-belfry/chat.git
cd server
git checkout -b feat/ping
```

**Narration:** "Start from `main`, branch first. The server holds the FastAPI onboarding service, the Rust signer, relay config, and the Caddyfile. The chat is a separate TypeScript repo. We never commit on `main`."

## 1:15–2:20 — Local setup and baseline tests

**Screen:** `services/onboarding` terminal.

```bash
cd services/onboarding
python3.12 -m venv .venv
. .venv/bin/activate
pip install -e '.[dev]'
pytest tests/test_places.py
ruff check . && ruff format --check .
```

**Narration:** "The onboarding suite needs no services: tests use in-memory fakes. Run a targeted test first, then the full `pytest` when you are ready. `BELFRY_TEST_SIGNER=belfry pytest` exercises Belfry's own signer path. The signer is Rust: `cd services/signer && cargo test`. If you want the full stack, `make up`, `make bootstrap`, `make up-app`, `make smoke`; the README notes that local stack may lag production defaults."

**Cut to a second terminal at the workspace root:**

```bash
cd chat
npm install
npm run typecheck
```

**Narration:** "Chat has no test script. Typecheck and the Vite build are the gates."

## 2:20–3:40 — Backend feature: `GET /api/ping`

**Screen:** create `services/onboarding/belfry_onboarding/ping.py`.

```python
from fastapi import FastAPI
from fastapi.responses import JSONResponse


def register(app: FastAPI) -> None:
    @app.get("/api/ping")
    async def ping() -> JSONResponse:
        return JSONResponse({"ok": True}, headers={"Cache-Control": "no-store"})
```

**Narration:** "Routes live in modules with `register(app)`. On `belfry.<domain>`, `/api/v1/*` maps to `/api/*`; locally this is `/api/ping`."

**Screen:** `belfry_onboarding/app.py`. Add `ping` to the `from . import (...)` list, and in `create_app()` add:

```python
ping.register(app)
```

beside `places.register(app)`.

**Screen:** create `tests/test_ping.py`.

```python
from fastapi.testclient import TestClient
from belfry_onboarding.app import create_app


def test_ping(services):
    with TestClient(create_app(services)) as c:
        r = c.get("/api/ping")
        assert r.status_code == 200
        assert r.json() == {"ok": True}
```

**Narration:** "For a real write endpoint, use NIP-98 authentication, `ApiError` fixed codes, and `client_id` retries—the skill file has the exact recipe. For this read-only demo, run `pytest tests/test_ping.py`."

## 3:40–4:45 — Chat route: `#/ping`

**Screen:** create `chat/src/ui/Ping.tsx`.

```tsx
import { useEffect, useState } from 'react'
import { BELFRY } from '../config'
import { belfryFetch } from '../core/net'

export function PingView() {
  const [ok, setOk] = useState(false)
  useEffect(() => {
    void belfryFetch(`${BELFRY.api}/ping`).then((r) => r.json())
      .then((b) => setOk(b.ok === true)).catch(() => setOk(false))
  }, [])
  return <div className="screen"><h2>Belfry</h2><p>{ok ? 'Reachable' : 'Not reachable'}</p></div>
}
```

**Screen:** `chat/src/ui/App.tsx`. Add the lazy import and dispatch branch:

```tsx
const PingView = lazyOf(() => import('./Ping'), 'PingView')
// in <Village> route dispatch:
else if (section === 'ping') view = <PingView />
```

**Narration:** "Routes are hash paths read by `useRoute()`. No IDs, keys, or URL text in the UI; only names and fixed words. Run `npm run typecheck`, then `npm run build`, and for the Belfry look `VITE_THEME=belfry npx vite build`."

## 4:45–5:30 — Final verification

Back at the workspace root:

```bash
cd server/services/onboarding
pytest tests/test_ping.py
ruff check . && ruff format --check .
cd ../../../chat
npm run typecheck
npm run build
```

**Narration:** "Tests prove the endpoint; `tsc` and Vite prove the chat still compiles. If the change touched shared encryption or model formats, also run `node tools/vectors/check.mjs`."

## 5:30–6:15 — Clean PR

**Screen:** a new terminal at the workspace root.

```bash
cd server
git status
git add services/onboarding/belfry_onboarding/ping.py \
        services/onboarding/belfry_onboarding/app.py \
        services/onboarding/tests/test_ping.py
git commit -m "Add public ping endpoint"
git push -u origin feat/ping
```

**Narration:** "Stage by path, never `git add -A`. Leave out `.venv`, caches, `dist`, `tsconfig.tsbuildinfo`, and env or secret files. Do the same in chat for `src/ui/Ping.tsx` and `src/ui/App.tsx`. Open the PR from your branch: state what changed, the requirements or contract it serves, the exact test commands and results, and any deploy step. Then stop recording."
