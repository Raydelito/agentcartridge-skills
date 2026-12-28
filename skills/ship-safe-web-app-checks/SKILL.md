---
name: ship-safe-web-app-checks
description: Reviews a web app for the common launch problems coding agents leave behind, including secrets in client code or git, missing security headers, http URLs and weak cookies, broken asset paths, oversized client bundles, leaked secrets in AI prompts or logs, missing Supabase Data API grants, and Firebase AI Logic without App Check. Use before deploying or launching a web app, when reviewing an agent's changes, or when asked to make an app safe to ship.
license: MIT
metadata:
  source: https://agentcartridge.com/rules/ship-safe
---

# Ship-safe web app checks

Source: the free ship-safe rules at https://agentcartridge.com/rules/ship-safe

Use this as a review checklist before a deploy, or as a set of rules while writing code. Work through each section, report what you find with file paths and line numbers, and fix only what the user asked you to fix. Do not claim a check passed unless you actually ran it or read the code.

## 1. Secrets in the client or in the repo

- Never put API keys, tokens, database URLs or service-role keys in client-side code, or in any env var with a public prefix (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `EXPO_PUBLIC_`, `REACT_APP_`). Those values are inlined into the browser bundle.
- Only publishable values get a public prefix (analytics IDs, Stripe publishable key, Supabase anon key with row level security on).
- Never commit `.env` files. Make sure `.gitignore` lists `.env`, `.env.local` and `.env*.local`. Keep a `.env.example` with placeholder values only.
- Calls that need a secret go through a server route, server action or edge function. The browser only talks to that route.
- If you find a secret in client code or git history, stop and tell the user so they can rotate it. Deleting the line is not enough, because the value stays in git history.

## 2. Security headers

- Every web app should send these response headers in production:
  - `Content-Security-Policy`: start strict (`default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'`) and allow only the extra origins the app really uses.
  - `Strict-Transport-Security: max-age=63072000; includeSubDomains`. Many hosts, for example Vercel, already send HSTS, so check before adding a second one.
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `X-Frame-Options: DENY` for older browsers, unless the app must be embedded.
- Set them in one place in the framework or host config (`next.config` `headers()`, `vercel.json` `"headers"`, Netlify `_headers`, Cloudflare Pages `_headers`), not per page. `frame-ancestors` only works as a real header, not in a `<meta>` tag.
- When adding a third-party script, widget or API, add that exact origin to the CSP. Never fix a CSP error by removing the CSP or adding `*`.
- After changing headers, check the deployed response headers and the browser console for CSP violations.

## 3. HTTPS

- Never hard-code `http://` URLs for the site, its APIs or its assets. Use `https://` or relative URLs, and read the base URL from config.
- Session and auth cookies are `Secure`, `HttpOnly` and `SameSite=Lax` (or `Strict`).
- Redirect HTTP to HTTPS at the host, and never load scripts, styles or API calls over plain HTTP (mixed content).
- Webhook and OAuth callback URLs are `https://` in production.

## 4. Asset and link paths

- Reference public assets one consistent way. On a site served from the domain root, use root-relative paths (`/images/logo.png`). If the app is served from a subfolder (GitHub Pages project sites, itch.io), set the framework's base path (for example Vite `base: "./"`) instead of hand-editing URLs.
- Never reference local file system paths (`C:\...`, `/Users/...`) or files outside the public folder.
- File names are case-sensitive on most hosts, so match the exact case.
- After adding, renaming or removing a route, update every internal link, redirect and the sitemap. No links to routes that don't exist.
- Images have width and height (or an aspect ratio) and meaningful alt text.

## 5. Client bundle size

- Don't import a whole library for one function (lodash, moment, full icon packs). Import the specific module or use the platform (`Intl`, array methods, `fetch`).
- Keep data fetching and heavy logic on the server when the framework supports it (server components, loaders, API routes).
- Lazy-load below-the-fold components, charts, editors and maps.
- Ask before adding a dependency, and say what it adds.
- Before finishing a feature, check the build output for any client chunk that grew a lot and explain why.

## 6. Secret scanning

- The repo should run a secret scanner before every commit. A common default is gitleaks through pre-commit. Use the latest gitleaks release tag as `rev` (check the gitleaks README or releases page, don't guess), then run `pre-commit install`.
- Before the first push and before each deploy, scan the whole history (`gitleaks git -v`) and the build output (`gitleaks dir -v <build folder>`).
- Never skip the scanner (`SKIP=gitleaks`, `git commit --no-verify`) or mark a finding as a false positive on your own. Show the finding and let the user decide.
- On GitHub, keep push protection on. Never bypass a push protection block without asking.
- If a scanner finds a real secret: stop, tell the user, and rotate the key first. Removing it from the latest commit doesn't remove it from git history or from anyone who already pulled.
- After deploying, search the served JavaScript for key-shaped strings (for example `sk_live_`, `sk-`, `AKIA`, `service_role`) and report what you find.

## 7. Secrets and user data in AI prompts and logs

- Never put API keys, tokens, env values or passwords into a prompt, a tool result or a system message sent to a model API.
- Send the model only the user data the feature needs. Leave out emails, names, addresses, payment details and IDs unless the feature truly needs them.
- Don't log full prompts and model responses in production by default. If logs are needed for debugging, redact personal data and secrets first and set an expiry on them.
- Before wiring up a model API, look up that provider's data retention and training policy for the plan in use, in its own docs, and report what it says with the link. If the docs don't say, say that. Don't guess.
- If the app sends user input to an AI provider, the privacy policy should say so and name the provider.
- Keep model API keys server-side only. The browser calls the app's own route, never the model API directly.

## 8. New Supabase tables and the Data API

Supabase changed its defaults on October 30, 2026: new tables in the `public` schema are no longer exposed to the Data API automatically. Existing tables keep their current grants.

- After creating a table in `public` that should be reachable through the Data API (PostgREST, GraphQL, supabase-js or other client libraries), do three things in the same migration: grant the privileges each role needs to `anon`, `authenticated` and/or `service_role`; enable row level security; add the policies.
- Without an explicit grant, PostgREST returns permission denied (code `42501`) with a hint that names the grant to add.
- Grants control whether a role can access the table at all. RLS controls which rows. Both are needed.
- Direct Postgres connections (psql, an ORM, a connection string) are unaffected.
- Grant only the minimum each role needs, following the examples in Supabase's securing-your-api docs.

## 9. Firebase AI Logic and App Check

Starting November 2, 2026, Firebase automatically enforces App Check for Firebase AI Logic if it isn't already enforced. Requests without a valid App Check token are blocked.

- Before shipping a feature that calls Gemini through Firebase AI Logic, turn on App Check with a production attestation provider. Web: reCAPTCHA Enterprise. Apple platforms: DeviceCheck, App Attest or reCAPTCHA Enterprise. Android: Play Integrity or reCAPTCHA Enterprise.
- Don't put a Gemini API key in client code. Firebase AI Logic uses managed authorization.
- Enforcement can be delayed temporarily in the Firebase console under Security > App Check > APIs, but not past January 21, 2027. Treat a delay as a short bridge, not a permanent setting.
- For released apps without App Check: delay enforcement, add a production provider, monitor verified traffic, then enforce. Use the App Check debug provider for local development.

## Reporting

End with a short list grouped by section: what passed, what failed (file and line), what you could not check, and anything that needs the user to act, such as rotating a key.
