# Provider App Self-Hosted Login — Diagnosis & Patches

Read this whenever a Provider app login fails, or when building the Provider app image for a self-hosted Medplum server. The main procedure lives in `SKILL.md` (same directory); this file holds the branch-level diagnosis for the three login failure modes.

The Provider app uses **PKCE OAuth2 flow** — no ClientApplication or client secret needed. The app:
1. Redirects to `/oauth2/authorize` with `response_type=code` and PKCE challenge
2. User logs in at the Medplum auth page
3. Redirected back to Provider app with auth code
4. Exchanges code for access token at `/oauth2/token`

## The Three Login Gotchas

Self-hosted Provider app login fails for **three** distinct reasons that all need to be fixed:

### 1. Project-scoped users need `projectId` in the login request — and it's NOT passed through

Project-scoped users (practitioners, patients) **require** `projectId` in the `/auth/login` request. The Provider app reads `projectId` from `window.location.search` (URL `?project=` param) via `useSearchParams()`, NOT from the MedplumClient constructor config (`MEDPLUM_PROJECT_ID` env var).

**Why the URL redirect script alone doesn't work**: The Provider app's MedplumClient has `onUnauthenticated: () => window.location.href = '/'` which fires when no active session is found, redirecting to `/` and **stripping all query parameters including `?project=`**. Even `window.history.replaceState()` (which updates the URL without navigation) doesn't survive this — by the time the sign-in form reads the URL params, `onUnauthenticated` has already redirected.

**The real fix**: Patch the Provider app's JS bundle to make `startLogin()` include `projectId` from the constructor config as a fallback. This way, even if URL params are lost, the project ID is always in the login request.

In the Provider app's entrypoint script, add this `sed` patch (runs after Vite placeholder substitution):

```bash
# Patch startLogin to include projectId from constructor config as fallback
if [ -n "$MEDPLUM_PROJECT_ID" ]; then
  sed -i 's|clientId:e.clientId??this.clientId,scope:e.scope|clientId:e.clientId??this.clientId,projectId:e.projectId??this.options.projectId,scope:e.scope|' /usr/share/nginx/html/assets/*.js
fi
```

This changes `startLogin` from:
```javascript
startLogin(e,t){return this.post('auth/login',{...await this.ensureCodeChallenge(e),clientId:e.clientId??this.clientId,scope:e.scope},void 0,t)}
```
To:
```javascript
startLogin(e,t){return this.post('auth/login',{...await this.ensureCodeChallenge(e),clientId:e.clientId??this.clientId,projectId:e.projectId??this.options.projectId,scope:e.scope},void 0,t)}
```

Now `projectId` falls back to `this.options.projectId` (the `MEDPLUM_PROJECT_ID` env var baked into the constructor) when not passed from the URL.

**MedplumClient does NOT pass projectId to login by default**: the `MedplumClient` constructor accepts `{baseUrl, clientId, projectId}` but `startLogin` only sends `projectId` if explicitly passed in the login input object. The Provider app reads `projectId` from URL `?project=` params via `useSearchParams()`, but this can be lost due to the `onUnauthenticated` redirect. The patch adds `projectId:e.projectId??this.options.projectId` to `startLogin`, ensuring the constructor config's `projectId` (from `MEDPLUM_PROJECT_ID` env var) is always included as a fallback.

**Optional URL redirect script (UX only)**: You can also inject a `<script>` as the **first element in `<head>`** of `index.html` to add `?project=<projectId>` to the URL for bookmarkability:

```html
<script>
if (!new URLSearchParams(window.location.search).get('project')) {
  var u = new URL(window.location);
  u.searchParams.set('project', 'YOUR_PROJECT_ID');
  window.location.replace(u.toString()); // use location.replace, NOT replaceState
}
</script>
```

⚠️ Use `window.location.replace()` (full page reload), NOT `window.history.replaceState()` — `replaceState` updates the URL bar but the `onUnauthenticated` redirect strips query params before React can read them.

⚠️ The redirect script alone is NOT sufficient — you also need the JS bundle patch. The redirect helps with UX (bookmarkable URL), but the `startLogin` patch ensures `projectId` is always included in the login request regardless of URL state.

### 2. MEDPLUM_CLIENT_ID should be EMPTY

If `MEDPLUM_CLIENT_ID` is set, the Provider app uses **OAuth2 authorization-code flow**, which requires:
- A ClientApplication resource with matching `redirectUri`
- The `redirectUri` registered on the ClientApplication must match what the app sends

The Provider app sends `window.location.origin` as `redirect_uri` (e.g., `http://<your-server-ip>:3001`), but if the ClientApplication has `redirectUri` set to `http://<your-server-ip>:3001/oauth2/callback`, they **don't match** → "Invalid client" error on token exchange.

**Fix**: Set `MEDPLUM_CLIENT_ID=` (empty) in the Provider app's environment. Without it, the app uses **direct email/password login with PKCE** — simpler and works without client validation.

If you must use a ClientApplication (e.g., for `pkceOptional: true`), ensure its `redirectUri` matches what the Provider app sends.

### 3. Nginx must proxy `/oauth2/` to the Medplum server

The Provider app's `MEDPLUM_BASE_URL` points to the nginx reverse proxy (e.g., `http://<your-server-ip>/`). When the app exchanges the PKCE auth code for a token, it calls `POST /oauth2/token` against this URL.

If nginx doesn't have a `/oauth2/` location block, the request falls through to the catch-all `/` → proxied to the Medplum App (port 3000) → **405 Not Allowed**.

**Fix**: Add `/oauth2/` to your nginx config:

```nginx
location /oauth2/ {
    proxy_pass http://localhost:8103;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## How startLogin works (context for the patch)

**Before patch** (original):
```javascript
// Simplified from the Provider app JS bundle:
startLogin(input) {
  return this.post('auth/login', {
    ...await this.ensureCodeChallenge(input),  // adds PKCE params
    clientId: input.clientId ?? this.clientId,  // uses instance clientId if not provided
    scope: input.scope                           // always 'openid'
  });
}
```

**After patch** (with projectId fallback):
```javascript
startLogin(input) {
  return this.post('auth/login', {
    ...await this.ensureCodeChallenge(input),  // adds PKCE params
    clientId: input.clientId ?? this.clientId,  // uses instance clientId if not provided
    projectId: input.projectId ?? this.options.projectId,  // FALLBACK to constructor config
    scope: input.scope                           // always 'openid'
  });
}
```

When `clientId` is empty, the login proceeds as email/password + PKCE without OAuth2 client validation.

## Completion check

- [ ] Each of the three gotchas checked (projectId passthrough, `MEDPLUM_CLIENT_ID`, `/oauth2/` proxy)
- [ ] `startLogin` patched in the built JS bundle
- [ ] `window.location.replace()` used if a redirect script is injected (never `replaceState`)
- [ ] Login tested for both super-admin and project-scoped users