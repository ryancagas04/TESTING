# Orbit API

FastAPI backend for the Orbit social demo: accounts, JWT authentication, role-based
authorization, a post feed with likes, and admin moderation. Interactive docs are generated
automatically.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

export ORBIT_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(48))')"
export ORBIT_ADMIN_EMAIL=admin@example.com        # optional: creates the first admin
export ORBIT_ADMIN_PASSWORD=change-this-password

uvicorn app.main:app --reload
```

| URL | What |
|-----|------|
| http://127.0.0.1:8000/docs | Swagger UI (click **Authorize** to log in) |
| http://127.0.0.1:8000/redoc | ReDoc reference |
| http://127.0.0.1:8000/openapi.json | OpenAPI schema (import into Postman, generate clients) |

See `.env.example` for every setting.

## Authentication

1. `POST /api/auth/signup` with `{name, email, password}` (password at least 6 characters, matching your sign-up form).
2. `POST /api/auth/login` with `{email, password}` returns an **access token** (JWT, 15 min) and a **refresh token** (7 days).
3. Send `Authorization: Bearer <access_token>` on protected routes.
4. `POST /api/auth/refresh` swaps a refresh token for a new pair. Refresh tokens are single use; replaying an old one revokes all of that user's sessions.
5. `POST /api/auth/logout` revokes the refresh token.

Security details: scrypt password hashing, constant-time checks (unknown emails cost the same as wrong passwords), refresh tokens stored only as SHA-256 hashes, five failed logins per email and IP locks that pair for 15 minutes, and roles are read from the database on every request, never trusted from the token.

## Authorization

| Role | Permissions |
|------|-------------|
| anonymous | Read posts and public profiles |
| `user` | Post, like, edit and delete own posts, edit own profile, change password |
| `admin` | All of the above, plus delete any post, list users, change roles, disable accounts |

Admins can't change their own role or disable themselves. Disabling an account blocks its access token immediately.

## Endpoints

| Method | Path | Auth |
|--------|------|------|
| POST | `/api/auth/signup` | none |
| POST | `/api/auth/login` | none |
| POST | `/api/auth/token` | none (OAuth2 form, used by Swagger) |
| POST | `/api/auth/refresh` | refresh token |
| POST | `/api/auth/logout` | refresh token |
| GET / PATCH | `/api/users/me` | user |
| POST | `/api/users/me/password` | user |
| GET | `/api/users/{id}` | none |
| GET | `/api/posts?limit&offset&author_id` | optional (fills `liked_by_me`) |
| POST | `/api/posts` | user |
| GET | `/api/posts/{id}` | optional |
| PATCH | `/api/posts/{id}` | author |
| DELETE | `/api/posts/{id}` | author or admin |
| POST / DELETE | `/api/posts/{id}/like` | user |
| GET | `/api/admin/users` | admin |
| PATCH | `/api/admin/users/{id}/role` | admin |
| PATCH | `/api/admin/users/{id}/status` | admin |
| GET | `/api/health` | none |

## Connecting the Orbit front end

Serve the HTML from a port listed in `ORBIT_CORS_ORIGINS` (e.g. `python -m http.server 5500`), then replace the localStorage logic in `main.js` with calls like:

```js
const API = "http://127.0.0.1:8000/api";

async function login(email, password) {
  const res = await fetch(`${API}/auth/login`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ email, password }),
  });
  if (!res.ok) throw new Error((await res.json()).detail);
  const tokens = await res.json();
  localStorage.setItem("orbit_tokens", JSON.stringify(tokens));
}

async function api(path, options = {}) {
  const { access_token } = JSON.parse(localStorage.getItem("orbit_tokens") || "{}");
  return fetch(`${API}${path}`, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      ...(access_token && { Authorization: `Bearer ${access_token}` }),
      ...options.headers,
    },
  });
}

// Share a post (composer, 280 chars max)
await api("/posts", { method: "POST", body: JSON.stringify({ body: text }) });
```

On a 401, call `/auth/refresh` once and retry; if that fails, send the user to `login.html`.

## Tests

```bash
pytest
```

`tests/test_core.py` covers hashing, tokens (expired, tampered, `alg: none`, wrong type), validation, throttling and the database. `tests/test_api.py` exercises every route end to end, including ownership checks, admin rules and refresh-token reuse.

## Before going to production

- Set a permanent `ORBIT_SECRET_KEY` and restrict `ORBIT_CORS_ORIGINS` to your real domain.
- Serve over HTTPS.
- SQLite is fine for a demo. For multiple workers or servers, move to Postgres. The login throttle is in-memory and per process, so use Redis or a gateway rate limit when you scale out.
- Consider email verification and password reset, which this demo doesn't include.
