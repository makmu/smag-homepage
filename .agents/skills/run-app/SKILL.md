---
name: run-app
description: Use when the user wants to run, start, or test the SMAG homepage application locally. Starts the PHP backend and Angular dev server, verifies the API proxy end-to-end, and avoids the port-forwarding and CORS pitfalls of this environment.
---

# Run the application locally

The app consists of two servers. The user's browser can only reach the
frontend port through the environment's port forwarding, so **all API traffic
must go through the frontend dev server's proxy** — never make the browser call
the backend port directly.

| Server | Command | Port |
|---|---|---|
| Backend (PHP Slim API) | `php -S localhost:8080 -t public` (in `backend/`) | 8080 (server-to-server only) |
| Frontend (Angular) | `ng serve --configuration dev` (in `frontend/`) | 4200 (user-facing) |

## 1. Prerequisites

Toolchain is installed user-space (no system-wide node/php/composer):

```sh
export PATH="$HOME/.local/node/bin:$HOME/.local/php:$PATH"   # node, npm, php
# composer: php "$HOME/.local/php/composer" <args>
```

- Dependencies: `npm ci` in `frontend/`, `php "$HOME/.local/php/composer" install`
  in `backend/` (if `node_modules/` / `vendor/` are missing).
- Backend config: `cp backend/config.php.template backend/config.php` if absent.
  Defaults are fine locally (SQLite DB, Turnstile off, CORS allows
  `http://localhost:4200`).

## 2. Start the servers

Run each in the background from the repository root:

```sh
# Backend (run from backend/)
cd backend && "$HOME/.local/php/php" -S localhost:8080 -t public

# Frontend — the `dev` configuration is REQUIRED (see pitfalls)
cd frontend && npx ng serve --configuration dev --host 0.0.0.0 --port 4200
```

**Never use the default (`development`) serve configuration.** It compiles
`environment.ts` with the absolute URL `http://localhost:8080/api/v1`, which
makes the browser call port 8080 directly. That port is not forwarded to the
user's machine, so requests die before CORS headers are exchanged and the user
sees a misleading "CORS error" on login. The `dev` configuration compiles
`environment.dev.ts` with the relative URL `/api/v1`, which is routed through
the dev server proxy (`frontend/proxy.conf.json` → `localhost:8080`) on the
server side — same origin, no CORS at all.

If port 4200 is already occupied, find and kill the real process — killing the
`npm start` wrapper leaves the `ng serve` child alive:

```sh
ss -tlnp | grep 4200        # find the PID
kill <pid>
```

## 3. Verify end-to-end before telling the user it works

A `GET` returning 200 is NOT enough — unmatched paths fall through to the SPA
and return `index.html` with 200. Check the body:

```sh
# Wait for the dev server to finish building first.
curl -s http://localhost:4200/api/v1/events
# Must return JSON: {"data":{"items":[...]},"error":null}

curl -s -X POST http://localhost:4200/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"<email>","password":"<password>"}'
# Must return {"data":{"access_token":...}}
```

If the login request returns HTML like `Cannot POST ...` or `index.html`, the
proxy is not matching the path — check `frontend/proxy.conf.json`.

## 4. Admin account

The SQLite DB (`data/database.sqlite`) starts empty; login fails until a user
is seeded. Seeding is only allowed on an empty database:

```sh
"$HOME/.local/php/php" backend/seed.php \
  --email admin@example.com --name "Admin" --password "<password-min-8-chars>"
```

## Pitfalls (all hit in practice)

1. **Browser must never call port 8080.** Only the frontend port is forwarded;
   connection failures there surface as fake CORS errors in the browser.
2. **Proxy glob needs `**`:** `"/api/*"` does not match multi-segment paths
   like `/api/v1/auth/login` (`*` stops at `/`). The pattern must be
   `"/api/**"`. After changing `proxy.conf.json`, restart `ng serve`.
3. **`GET` 200 may be the SPA fallback**, not a proxied API response — always
   verify the response body is JSON.
4. **Killing `npm start` doesn't free the port** — the `ng serve` child keeps
   listening; kill the PID from `ss -tlnp`.
5. **Do not report success on curl alone** — after fixing, confirm with both a
   JSON `GET` and a token-returning `POST` through port 4200.
