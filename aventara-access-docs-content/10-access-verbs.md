---
title: "The $access verbs"
description: "signIn, signUp, signOut, resetPassword and me, declared by Access: their routes, results, server calls, confirmPassword and rate limits."
order: 10
section: guides
---

# The $access verbs

The framework's generated client has an `$access` member that signs users in and out and says who is signed in. Its
verbs are served by Access. The framework names only `can` (its own) and `me`; every other verb is declared by Access,
as data, in `access.client`: where Access is mounted, and the verbs this instance serves. This needs
`@aventara/core` 1.0.0-rc.22 or later (the open verb table): upgrade the framework and Access together.

`url` is Better Auth's base path (`/api/auth`): Access is on the API's own origin, and the client resolves the path
against the API it calls, so the client contract names no address. With `crossOrigin: true` it is Better Auth's
absolute URL (`https://auth.example.com/api/auth`), and with a base path of `/` (which is no path to name) Better
Auth's base URL ([Access on the API's own origin](/docs/hosts#access-on-the-apis-own-origin)). Each verb has a method,
a path under `url`, the JSON Schema of its arguments (when it takes some) and of its result (when it answers), and
`call`.

| Verb | Route | Arguments | Result |
|---|---|---|---|
| `signIn` | `POST /sign-in/email` | `email`, `password`, optional `callbackURL`, `rememberMe` | `redirect`, `url`, `user: { id }`; or, with Better Auth's `twoFactor()`, `twoFactorRedirect: true` and `twoFactorMethods` (`"totp"`, `"otp"`) |
| `signUp` | `POST /sign-up/email` | `name`, `email`, `password`, optional `image`, `callbackURL`, `rememberMe` | `user: { id }` |
| `signOut` | `POST /sign-out` | none | none: it resolves nothing |
| `resetPassword` | `POST /reset-password` | `newPassword`, `token` | none: it resolves nothing |
| `me` | `GET /me` | none | `{ sub, claims }`, or `null` when no one is signed in |

`$access.can` is the framework's own verb: it asks `POST {api}/_access/can`, answered by the same engine that decides
the real requests.

- The arguments are the ones Better Auth's client sends on each route. They are closed: a key the verb does not take
  is refused before anything is sent.
- A result names the user's id and Better Auth's own flags, never the session token or a field of the user. An answer
  that does not match its result is refused, never passed on.
- `signIn`'s result is one of two shapes. With `twoFactor()`, a user with a second factor gets
  `{ twoFactorRedirect: true, twoFactorMethods }` and no session: ask for the code and send it to two-factor's own
  route (`/two-factor/verify-totp` or `/two-factor/verify-otp`). `twoFactorMethods` may be empty (a user with no
  authenticator app, on a server with no OTP sender). Tell the two apart with `"twoFactorRedirect" in answer`.
- `signOut` and `resetPassword` act and answer nothing: their promise resolves `undefined`.
- `me` is the token identity: `sub` and the claims `policies.claims` declares, whatever `principal` maps the request to.
  `GET /api/auth/me` is Access's own route. A plugin of yours with an endpoint at `/me` is refused with
  `ACCESS_PLUGIN_DUPLICATE`.
- An OAuth login page signs in through Better Auth's own client with the OAuth provider's client plugin, not through
  `$access.signIn`: the OAuth continuation (`oauth_query`) is no argument of `signIn`.

## Which verbs an instance serves

A verb the instance does not serve is left out:

- `signIn`, `signUp` and `resetPassword` need `emailAndPassword`.
- `signUp` is left out with `disableSignUp`.
- A path in `disabledPaths` takes its verb out.
- The `service` profile has no `signIn` or `signUp`.
- The kiosk plugin in `betterAuth.plugins` adds the verbs it declares in its facts: `switchUser` and its other verbs
  ([Kiosk mode](/docs/kiosk)). A plugin verb named like one of Access's own (or `can`), or on one of their routes, is
  refused with `ACCESS_PLUGIN_DUPLICATE`; a declaration Access cannot check, or a result naming a credential, with
  `ACCESS_KIOSK_UNSUPPORTED`.

## Calling a verb on the server

`call({ args, headers })` runs the verb in the same process, through Better Auth's API, with the request's headers.
That is how a Server Action signs a user in. Put Better Auth's `nextCookies()` plugin in `betterAuth.plugins`, and it
sets the browser's cookie from the answer. Access runs it after every other plugin, `jwt()` and its own included, wherever
you list it, so Better Auth does not warn that it should be last.

```ts
// src/app/sign-in.action.ts
"use server";
import { headers } from "next/headers";
import { access } from "@/access";

/** Signs the user in from a form, in the same process as the page. */
export async function signInAction(email: string, password: string) {
	const signIn = access.client.verbs.signIn;
	if (signIn === undefined) {
		throw new Error("this Access instance serves no email sign-in");
	}
	return signIn.call({ args: { email, password }, headers: await headers() });
}
```

The call is checked as the route would be:

- the arguments against the verb's schema (`400` naming the key, never the value);
- Better Auth's origin check (a cookie from a site Better Auth does not trust, or a `callbackURL` outside
  `trustedOrigins`, is refused `403`);
- every plugin's `onRequest`, in the order Better Auth's router runs them. A plugin's refusal is thrown as Better Auth's
  `APIError` with the plugin's status and body;
- the profile's refusals;
- the audit log, which records the sign-in with origin `client`.

After a Server Action sets cookies (a sign-in, a sign-out, a two-factor step), the page Next.js renders in the same
response still sees the request's old `Cookie` header in `headers()`: only `cookies()` holds the new one. Reading the
session there with `headers: await headers()` (`access.state`, `access.api.getSession`) answers the session the action
replaced, or none. Use the action's own answer (`signIn`'s call resolves the user's id), or end the action with
`redirect()`, so the next request carries the new cookie. To read the new session in the same render, rebuild the
`Cookie` header from `cookies()`:

```text
import { cookies, headers } from "next/headers";

const current = new Headers(await headers());
current.set("cookie", (await cookies()).toString());
const session = await access.api.getSession({ headers: current });
```

`signIn` is no password check. Do not call it to confirm a signed-in user's password before a sensitive action: it
opens a real session for the user and records a sign-in in the audit log, and a success clears the failed `signIn`
calls counted for that email (and, with the kiosk plugin, also the user's failed PINs, once the sign-in's session
stands: a two-factor password step clears none). Ending that session afterwards by its start time also ends any session the user opened meanwhile, such as a
PIN switch on a till. Use `access.confirmPassword` instead.

## Confirming a password on the server

`access.confirmPassword({ password, headers })` checks the signed-in user's password before a sensitive action. It runs
Better Auth's `verifyPassword` for the session the request's headers bring, and resolves nothing when the password is
right:

```ts
// src/app/delete-account.action.ts
"use server";
import { headers } from "next/headers";
import { access } from "@/access";

/** Deletes the signed-in user's account once they have typed their password again. */
export async function deleteAccountAction(password: string) {
	await access.confirmPassword({ password, headers: await headers() });
	// The password is right: go on with the sensitive action.
}
```

- It rejects with Better Auth's refusal: `401` without a session, `400 INVALID_PASSWORD` for a wrong password, and
  Better Auth's `429` when the rate limit refuses it.
- It is under Access's rate limit on server calls, like `signIn`, when the limit is on (`rateLimit.enabled`,
  production by default): by client address, and by the user, whose 10 wrong passwords refuse the next try, the right
  one too, for 5 minutes (see [below](#rate-limits-on-server-calls)). No built-in rule of Better Auth's covers
  `/verify-password`, so its address rule is `rateLimit.window` and `max` (100 tries in 10 seconds by default, as on
  `/reset-password`), unless a `customRules` entry names it; an entry that is `false`, or a function that answers
  `false`, turns the address count off and leaves the count by user on. The count by user is
  `confirmPassword`'s own: wrong passwords here never lock the user's sign-in, and failed sign-ins never lock
  `confirmPassword`.
- A wrong password is a `sign-in-failed` on `/verify-password` in the audit log, by the HMAC of the user's id, never the
  id or the password. A right one records nothing.
- It opens no session, issues no token, does not extend the session it reads, and confirms the password only, never a
  second factor: a user with `twoFactor()` on is not asked for the code.
- It counts only Better Auth's own answer, `{ status: true }`: any other answer is refused. A plugin of yours with an
  endpoint named `verifyPassword`, which would replace Better Auth's, is refused with `ACCESS_PLUGIN_DUPLICATE`.
- It is a server call, not a verb, and Access adds no route for it. Better Auth's own `POST /verify-password` route is
  off, under `createAccess` and under `aventaraAccess()` alike: Access adds `/verify-password` to `disabledPaths`
  beside the paths you list, since that route takes password guesses for any session with no per-user limit and no
  audit log. Check passwords on the server: `access.confirmPassword` under `createAccess`; under `aventaraAccess()`,
  which has no `confirmPassword`, Better Auth's own server call `auth.api.verifyPassword({ body: { password }, headers })`
  (under neither Access's limit nor its audit log). Install no plugin whose `onRequest` rewrites a request onto
  `/verify-password`: Better Auth checks `disabledPaths` before the plugins' `onRequest`, so such a rewrite reaches
  the route. (`/change-password` and two-factor's enable and disable routes also check a password;
  Better Auth's router limits the first to 3 tries in 10 seconds.)

## Rate limits on server calls

Better Auth's rate limit runs in its router, which a call to its API skips. So Access limits the calls of `signIn`,
`signUp`, `resetPassword` and `confirmPassword` itself, and every plugin verb that takes arguments, with Better Auth's
own `rateLimit` options: on when they turn it on (`enabled`, production by default), with the rule Better Auth's router
applies to the route, in the storage they name (`rateLimit.customStorage` when set, else `rateLimit.storage`). A
plugin can mark only a verb without arguments `rateLimitExempt` (the
kiosk's `lock`): its call is sent no body and only the headers it needs (`cookie`, `authorization`, `kiosk-device`,
`origin`, `referer`, the `sec-fetch-*` headers, and `x-forwarded-host` and `x-forwarded-proto` when Better Auth's
`advanced.trustedProxyHeaders` is on).

Each call is counted in two buckets, and refused when either is full. A `customRules` entry that is `false` for the
route, or a function that answers `false`, turns the address bucket off for that call, and only that one: the count by
target stays on whenever the limit is on, so a route whose addresses a proxy limits can take `false` and keep its
per-account lockout. Only turning the limit off (`rateLimit.enabled: false`) turns the count by target off; no
`customRules` entry does.

- **By client address**, read from the request's headers as Better Auth reads it (`advanced.ipAddress`), under the key
  Better Auth's router uses for the route, with its rule for the route: by default 3 tries in 10 seconds on
  `/sign-in/*` and `/sign-up/*`, and `rateLimit.window` and `max` (100 tries in 10 seconds by default) on
  `/reset-password` and `/verify-password`, which have no built-in rule; a `customRules` entry changes either. With the
  database, a secondary or a custom storage, a client's calls and its requests to the route share one budget; in memory
  they do not, since Better Auth's memory store is its own. With `disableIpTracking` there is no address bucket.
- **By target and route**: the email the call names, a password reset's token, or (`confirmPassword`) the signed-in
  user, as its HMAC, counted apart for each route (`/sign-in/email`, `/sign-up/email`, `/reset-password`,
  `/verify-password`). It counts failures: 10, each within 5 minutes of the one before, refuse that route's next try for
  that target, the right password too, until 5 minutes have passed since the 10th. With `secondaryStorage` the 10
  failures must fall within 5 minutes of the first (its counter's time to live is set once), and the 10th sets a lock
  of its own that refuses the route for that target for 5 minutes from then. The rate is the same: 10 failures per
  5-minute window, though across the end of one window a burst of up to 18 fits in a few seconds. A success clears that
  route's count only. So wrong `confirmPassword` passwords never lock the user's sign-in, and failed sign-ins never
  lock `confirmPassword`. A plugin verb names no target: only its address is counted (the kiosk counts wrong PINs
  itself, per user and per device, in the database). Where the target's count is kept:
  - `secondaryStorage`: shared by every server process. Use it for the per-account lockout on several instances. It
    must implement `increment`: without it every limited call throws, as Better Auth's router does.
  - `rateLimit: { storage: "database" }`: Better Auth's `rateLimit` table, shared by every server process. Whenever one
    of its buckets resets, Better Auth's router deletes the table's rows older than the longest window it is
    configured with (60 seconds by default). Access's plugin declares its 5 minutes to the router, as a rule that
    matches no route and limits nothing, so the router keeps every row of the table, its own too, for at least 5
    minutes. Access deletes its own rows once their 5 minutes have passed.
  - Memory (`rateLimit.storage`'s default when there is no `secondaryStorage`, even with a database), and
    `customStorage`, which can count but not clear: each server process's memory, so on several instances each counts
    alone. It holds at most 100,000 targets, apart from the addresses; past that a lock that has ended goes first, then
    the oldest target without a lock, and a live lock never goes. While every target held is locked, a new target's
    try is refused until the nearest lock ends. Addresses are held apart, up to 100,000 too; past that an ended limit
    goes first, then the oldest address under its limit, then the limit nearest its end, so a flood of addresses never
    refuses a new one.

Only server calls are counted by target. A browser's sign-in through Better Auth's own route has Better Auth's
per-address limit only (3 tries in 10 seconds on `/sign-in/*` by default), with no per-account count. Guard that route
with Better Auth's own means, such as its `captcha()` plugin. Adding `/sign-in/email` to `disabledPaths` is no fix: it
takes the `signIn` verb out too.

A refused call throws Better Auth's own `429` (`TOO_MANY_REQUESTS`, with `X-Retry-After`), and the audit log records a
`sign-in-failed` with reason `rate-limited`. Give the server the client's address, as the
[NestJS mount](/docs/hosts#nestjs) does, and behind a proxy set `trustedProxies`, or calls whose address cannot be read
share one bucket per route.

## Over MCP

The framework's MCP `me` tool calls `access.client.verbs.me.call` in-process with the agent's headers. It answers who
the agent acts for ([Agents over MCP](/docs/agents-mcp)). With `@aventara/mcp` 1.0.0-rc.16 the tool answers a throw from the verb the way `state` is answered: a numeric `status` or `statusCode` of 401, 403 or 409 becomes a tool error `A4000`, `A4001` or `A2013` (Better Auth's `409 KIOSK_DEVICE_BUSY` is `A2013`), a deliberate `AvError` is its own outcome, and anything else is `A3000`, reported to the diagnostics sink; `@aventara/mcp` 1.0.0-rc.15 and earlier answer every throw `A3000`. An agent's request normally carries an OAuth access token, which Access's agent verifier reads, so a kiosk credential refusal does not normally reach the tool. In process, `serverClient.$access.me()` rejects the same way: with an `AvConflictError` `A2013` on a 409, where earlier versions rejected with Better Auth's own error.
