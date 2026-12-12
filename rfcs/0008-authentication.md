# RFC 0008: Authentication

| Field | Value |
|---|---|
| Status | Draft |
| Spec version | 0.1.0 |
| Date | 2026-11-30 |
| Depends on | [RFC 0003](0003-application.md), [RFC 0004](0004-http-api.md) |
| AI assistance | Drafted and edited with AI tools; human review in progress (see [README](https://github.com/adversitydotdev/ogrl-tooling#ai-assistance)) |

## Changelog

### 0.1.0 (2026-11-30)

- Initial public draft: documents authentication as implemented in Fathom on `main` (OIDC, sessions, API tokens, environment configuration, and how [RFC 0004](0004-http-api.md) requests authenticate).

Fathom ships interactive sign-in and API access without a prior normative spec. [RFC 0003 section 12.1](0003-application.md#121-authentication-and-authorization) deferred that specification here. This RFC describes what the Fathom repository implements today (`adversitydotdev/fathom` on `main`), with file paths into that repository. Gaps and product direction stay in [Section 9](#9-open-questions). Fine-grained scoped tokens remain in [RFC 0004 section 7](0004-http-api.md#7-open-questions).

## 1. Summary

| Caller | Credential | Resolved by |
|---|---|---|
| Browser (Next.js UI) | HttpOnly session cookie `__Host-fathom_session` | `SessionAuthenticator` ([`fathom/auth/authenticator.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/auth/authenticator.py)) |
| CLI, CI, integrations | `Authorization: Bearer` with a `fathom_pat_` token | `ApiTokenAuthenticator` (same module) |

Both paths yield the same [`Principal`](https://github.com/adversitydotdev/fathom/blob/main/fathom/access/principal.py), with roles read from the live membership store on every request, not embedded in the token ([`fathom/auth/authenticator.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/auth/authenticator.py)).

Production operators configure OIDC, bootstrap administrators, and optional token-minting policy through environment variables documented in [`fathom/main.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/main.py) and the [self-hosting guide](/docs/self-hosting/#sign-in-oidc). AWS wiring is in [`deploy/aws/template.yaml`](https://github.com/adversitydotdev/fathom/blob/main/deploy/aws/template.yaml).

## 2. Environment variables

The API process reads the following variables (see the module docstring in [`fathom/main.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/main.py) and assembly in `build_from_env` in the same file).

| Variable | Purpose |
|---|---|
| `FATHOM_OIDC_PROVIDERS` | JSON map of named OIDC providers (keys are the `{provider}` URL segment). Each value needs `issuer`, `client_id`, and `redirect_uri`. Optional `scopes` (default `openid email profile`). Secret either inline as `client_secret` or via `client_secret_env` naming an environment variable (unset or empty fails startup). Parsed by `oidc_providers_from_env`. |
| `FATHOM_BOOTSTRAP_ADMIN_EMAILS` | Comma-separated emails (trimmed, compared case-insensitively) granted `administrator` on **first** OIDC login only. Parsed in `build_from_env`. |
| `FATHOM_DISABLE_API_TOKEN_MINTING` | When `true`, `POST /v1/auth/tokens` refuses principals with `kind` `person` (IdP-only sign-in for people). Default `false`. Agents and services are unaffected. Wired in `build_from_env` as `allow_token_minting`. |
| `FATHOM_API_TOKENS` | Optional JSON map of static bearer tokens for bootstrap or automation: `{"<token>": {"actor_id": "...", "roles": ["..."], "kind": "person"}}`. Only the SHA-256 digest is kept (`authenticator_from`, `_static_auth_parts`). Tokens must use the `fathom_pat_` prefix to be accepted by `ApiTokenAuthenticator`. |
| `FATHOM_LOGIN_NOTICE` | Plain-text notice on the sign-in page. When non-empty, `GET /v1/auth/oidc/{provider}/begin` redirects to `/login` until `notice_acknowledged=true` ([`fathom/operations/auth.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/operations/auth.py)). |
| `FATHOM_ALLOWED_ORIGINS` | Comma-separated extra origins allowed for cookie-authenticated unsafe HTTP methods (CSRF check in [`fathom/api/registrar.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/api/registrar.py)). |

When OIDC is configured but no administrator exists yet, startup logs a warning unless `FATHOM_BOOTSTRAP_ADMIN_EMAILS`, a static admin in `FATHOM_API_TOKENS`, or an existing DB administrator is present (`warn_when_oidc_has_no_admin` in [`fathom/main.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/main.py)).

## 3. HTTP routes

All routes live under the `/v1` prefix ([`fathom/api/app.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/api/app.py)). Catalog definitions are in [`fathom/api/paths/auth.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/api/paths/auth.py); handlers in [`fathom/api/handlers/auth.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/api/handlers/auth.py).

| Method | Path | Auth required | Behavior |
|---|---|---|---|
| `GET` | `/v1/auth/login` | No | Returns configured OIDC provider names and login notice ([`LoginOptions`](https://github.com/adversitydotdev/fathom/blob/main/fathom/operations/auth.py)). |
| `GET` | `/v1/auth/oidc/{provider}/begin` | No | Starts PKCE flow; 302 to IdP or login interstitial. Query: `redirect_to` (same-origin path, default `/`), `notice_acknowledged`. |
| `GET` | `/v1/auth/oidc/{provider}/callback` | No | Exchanges code, upserts identity, sets session cookie, 302 to `redirect_to`. Query: `code`, `state`. |
| `GET` | `/v1/auth/session` | Yes | Returns actor id, organization id, kind, roles, and expanded permissions. |
| `POST` | `/v1/auth/logout` | Yes | Revokes session row and clears cookie (204). |
| `GET` | `/v1/auth/tokens` | Yes | Lists token metadata (never plaintext). Admins see all tokens; others see their own. |
| `POST` | `/v1/auth/tokens` | Yes | Mints a new API token (201). Body: [`CreateTokenRequest`](https://github.com/adversitydotdev/fathom/blob/main/fathom/operations/auth.py). |
| `POST` | `/v1/auth/tokens/{id}/revoke` | Yes | Revokes a token (204). |

Integration OAuth for vendor connections uses separate public routes (`/v1/connections/{id}/oauth/start`, `/v1/oauth/callback`) per [RFC 0005](0005-integrations.md); they are not browser session login.

## 4. OIDC sign-in (PKCE)

Fathom uses Authorization Code with PKCE S256, OIDC `state`, and `nonce` ([`fathom/auth/oidc.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/auth/oidc.py)).

1. **`begin`:** `AuthService.begin_oidc` issues state via the state store, then builds the IdP authorization URL with `code_challenge` / `code_challenge_method=S256` (`OidcProvider.authorization_url`).
2. **`callback`:** `AuthService.finish_oidc` consumes state, exchanges the code with the stored `code_verifier`, verifies the `id_token` against JWKS (issuer, audience, subject, nonce), then provisions the caller.

Identity providers are configured from `FATHOM_OIDC_PROVIDERS`. The `client_secret_env` form reads the secret at startup from the named variable (used by CloudFormation with SSM-injected `FATHOM_OIDC_CLIENT_SECRET`; see [`deploy/aws/template.yaml`](https://github.com/adversitydotdev/fathom/blob/main/deploy/aws/template.yaml)).

### 4.1 OIDC state storage

Pending handshake rows (state, provider, code_verifier, nonce, redirect_to, expiry) are stored either:

- In Postgres table `oidc_pending_auth` via [`PostgresOidcStateStore`](https://github.com/adversitydotdev/fathom/blob/main/fathom/auth/oidc.py) when `FATHOM_DATABASE_URL` (or composed RDS variables) is set (`build_from_env` in [`fathom/main.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/main.py)), so handshakes survive API task restarts and multiple tasks until TTL (default ten minutes).
- In memory via [`OidcStateStore`](https://github.com/adversitydotdev/fathom/blob/main/fathom/auth/oidc.py) when no database is configured (ephemeral local runs).

Expired rows are swept on issue and consume. Invalid or expired state returns `401` with an unauthenticated problem (`consume`).

## 5. Sessions and logout

On successful OIDC callback, the handler sets cookie `__Host-fathom_session` to an opaque session secret, `HttpOnly`, `SameSite=Lax`, `Secure` when the request scheme is https, with `max_age` from session expiry ([`fathom/api/handlers/auth.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/api/handlers/auth.py)).

Sessions are persisted in `auth_sessions` (Postgres) or in-memory (`MemoryAuthStore`). Default TTL is seven days (`DEFAULT_SESSION_TTL` in [`fathom/auth/store.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/auth/store.py)). Only the digest of the cookie value is stored (`digest` in [`fathom/auth/authenticator.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/auth/authenticator.py)).

`POST /v1/auth/logout` revokes the session row and deletes the cookie.

## 6. Roles on first login

When the verified OIDC `(issuer, subject)` is new ([`AuthService.finish_oidc`](https://github.com/adversitydotdev/fathom/blob/main/fathom/operations/auth.py)):

1. Fathom mints a `party` id, inserts a `party` object (kind `person`), and records the OIDC identity in `auth_identities`.
2. Default roles are `(viewer,)` from `default_oidc_roles` in [`fathom/container.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/container.py).
3. If the verified email is in `FATHOM_BOOTSTRAP_ADMIN_EMAILS`, roles are `(administrator,)` instead for that first upsert only.

Returning users match an existing `lookup_oidc` row and keep their existing `actor_id`; roles are **not** recomputed from bootstrap emails on later logins.

The role catalog and permissions are defined in [`fathom/access/roles.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/access/roles.py) and [`fathom/access/permissions.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/access/permissions.py). `GET /v1/auth/session` exposes role names and the permission strings the authorizer grants for that principal.

## 7. API tokens

### 7.1 Token format and storage

Minted tokens are prefixed with `fathom_pat_` (`API_TOKEN_PREFIX`). Plaintext is returned once on create; the store keeps only a SHA-256 digest ([`fathom/auth/store.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/auth/store.py)).

Static tokens from `FATHOM_API_TOKENS` use the same prefix and digest lookup, composed with DB-backed tokens via `CompositeTokenStore` ([`fathom/main.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/main.py) `authenticator_from`).

### 7.2 Minting rules

`POST /v1/auth/tokens` accepts:

- `name` (required, non-empty)
- `expires_in_days` (optional positive integer)
- `actor_id`, `actor_kind`, `roles` (optional; admin-only via `members:manage`)

Behavior ([`AuthService.create_token`](https://github.com/adversitydotdev/fathom/blob/main/fathom/operations/auth.py)):

| Caller intent | Rule |
|---|---|
| Mint for self with only `name` / `expires_in_days` | Uses the caller's existing roles and kind; creates identity row if missing. |
| Mint for another `actor_id` or with explicit `roles` | Requires `members:manage`. Default role for a new managed actor is `agent` when `roles` is omitted. Upserts identity with the given `actor_kind` (default `agent`). |

`FATHOM_DISABLE_API_TOKEN_MINTING=true` raises `403` when the caller's `kind` is `person`; other kinds may still mint (covered by [`tests/test_main.py`](https://github.com/adversitydotdev/fathom/blob/main/tests/test_main.py) `test_token_minting_allowed_by_default_and_disabled_for_people_by_flag`).

List and revoke: administrators (`members:manage`) may list or revoke any token; others only their own tokens.

### 7.3 Actor kinds

[`ActorKind`](https://github.com/adversitydotdev/fathom/blob/main/fathom/access/principal.py): `person`, `agent`, `service` (for example CI or a connector). Minting may set `actor_kind` when creating tokens for non-person principals.

## 8. How RFC 0004 requests authenticate

The registrar guard ([`fathom/api/registrar.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/api/registrar.py)) runs on every catalog endpoint:

1. For `authenticated=True` routes, build `Credentials` from the `Authorization: Bearer` header and/or session cookie (`credentials_from`).
2. `ChainAuthenticator` tries API token auth first, then session auth ([`fathom/main.py`](https://github.com/adversitydotdev/fathom/blob/main/fathom/main.py) `authenticator_from`).
3. Missing or invalid credentials yield `401` (`urn:fathom:problem` unauthenticated).
4. Cookie-authenticated `POST`, `PUT`, `PATCH`, and `DELETE` require an `Origin` or `Referer` matching the request host, or listed in `FATHOM_ALLOWED_ORIGINS`; otherwise `403` with slug `csrf`. Bearer-authenticated clients skip this check (see [`tests/test_auth.py`](https://github.com/adversitydotdev/fathom/blob/main/tests/test_auth.py)).
5. When the route declares a permission, `Authorizer.allows` must pass or the response is `403`.

Roles gate which RFC 0004 operations are permitted; they are not per-route scoped tokens. A valid token or session for one organization can call any allowed route on that server today ([RFC 0004 section 7](0004-http-api.md#7-open-questions)).

## 9. Open questions

1. **Multi-tenant organization selection.** Every principal uses organization id `organization` today. Selecting among multiple organizations per user remains deferred with RFC 0001 user-account work ([RFC 0004 section 7](0004-http-api.md#7-open-questions)).
2. **Fine-grained scoped tokens.** Commercial-style capability-scoped API tokens, including a dedicated permission for authoring executable `test.run` blocks, remain in [RFC 0004 section 7](0004-http-api.md#7-open-questions), not here.
3. **Membership administration.** Bootstrap emails affect only first OIDC login. Changing a person's roles afterward is not exposed as a dedicated HTTP resource; administrators can upsert identities indirectly via `POST /v1/auth/tokens` with `actor_id` / `roles`. Whether Fathom needs first-class membership APIs is unresolved.
4. **Session and token policy.** Session TTL, sliding expiry, and rotation policies are fixed in code (`DEFAULT_SESSION_TTL`); operators cannot tune them via environment variables yet.