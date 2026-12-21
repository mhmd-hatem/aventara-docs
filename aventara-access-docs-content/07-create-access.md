---
title: createAccess
description: "Better Auth with Access beside it: the options, claims, principal, profiles, tokens and sessions."
order: 7
section: guides
---

# createAccess

`createAccess` builds Better Auth with Access beside it. It opens no port and mounts nothing ([Hosts](/docs/hosts) does
that). Better Auth's options sit in the `betterAuth` block exactly as `betterAuth({...})` takes them, so you can paste
them from an existing Better Auth setup. Access's own concerns sit in their own blocks beside it.

```ts
// src/access.ts
import { createAccess } from "@aventara/access/auth";
import { PrismaPg } from "@prisma/adapter-pg";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { policies } from "./access.policies.js";
import { PrismaClient } from "./generated/prisma/client.js";

/** Better Auth's own Prisma client: it reads and writes its tables through it. */
const prisma = new PrismaClient({
	adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL ?? "" }),
});

/** What every token carries beside `sub`. */
const claims = { role: "string", banned: "boolean" } as const;

export const access = createAccess({
	// Better Auth's options, as betterAuth({...}) takes them.
	betterAuth: {
		database: prismaAdapter(prisma, { provider: "postgresql" }),
		emailAndPassword: { enabled: true },
		user: {
			additionalFields: {
				role: { type: "string", required: false, input: false },
				banned: { type: "boolean", required: false, input: false },
			},
		},
	},
	// The rules, and the claims they read. Each claim is read from the user's field
	// of the same name.
	policies: { rules: policies, claims },
	// The rules are typed with your own Principal, so map the token to it.
	principal: ({ sub, claims }) => ({
		id: sub,
		claims: {
			...(claims.role === "admin" ? { role: "admin" as const } : {}),
			...(claims.banned === undefined ? {} : { banned: claims.banned }),
		},
	}),
	// The rules read User, one of Better Auth's tables: open it explicitly.
	resources: { users: true },
});

export default access;
```

`src/access.policies.ts` is the file from [Rules](/docs/rules).

## With the framework: `access` replaces `policy` and the host's `state`

The instance is the framework's `access` option ([Hosts](/docs/hosts)). It brings the policy engine and each
request's state, `{ me, device }`. So the framework's configuration has no `policy`, and the host has no `state` option. Either
one beside `access` stops the app at startup:

| Beside `access` | Refused by | Message |
|---|---|---|
| `policy` in the configuration | `createFramework`, on every host (`CONFIG_INVALID_VALUE` at `policy`) | `policy cannot be configured with access: access.policy is the policy engine, and ctx.$state.me the principal; remove policy` |
| `state` on `AventaraModule` (NestJS) | The compiler where the configuration states `access`, and the module when the app starts | ``AventaraModule: the Framework is built with `access`, whose `state` seeds each request's state; remove the module's `state` option.`` |
| `state` in `Aventara()` (Next.js) | The compiler, and `Aventara()` when it is called | ``Aventara: the options carry both `access` and `state`; `access` seeds each request's state, so remove `state`.`` |

An app that seeds its own `state` today removes that option in the same change that adds `access`:

- Who the caller is comes from `principal`, as `me`. It may look the caller up in your own tables
  ([The principal](#the-principal)).
- `me` cannot be replaced, deleted or changed during the request. Every other key of `ctx.$state` is yours: a pipeline
  stage may write one (`ctx.$state.till = "till-1"`) for the stages after it, as on any `ctx.$state`. A compute stage
  reads it through the framework's read-only view.

## The base URL

Better Auth reads `BETTER_AUTH_SECRET` and `BETTER_AUTH_URL` from the environment, or takes `secret` and `baseURL` in
the block. Access needs a base URL it can fix when the instance is built. Its tokens' issuer and audience are that URL's
origin: `baseURL`, else `BETTER_AUTH_URL`, or a dynamic `baseURL`'s `fallback`. With none, `createAccess` refuses with
`ACCESS_OPTIONS_INVALID`.

The issuer is the origin alone, not the path. Two apps on one origin that share a database (and so Better Auth's key
set) accept each other's tokens. Give each app its own origin, or its own key set: its own database or Postgres schema, or its `jwks` table
renamed (`jwt: { schema: { jwks: { modelName } } }`).

## Two apps on one database

Two Access instances (two apps, or an app and its admin) can share one database. What works today:

- **Each app has its own origin** (`BETTER_AUTH_URL`). The origin is its tokens' issuer and audience, so neither app
  accepts the other's tokens.
- **Each app has its own Better Auth tables**: its own `user`, `session`, `account`, `verification` and `jwks`, for
  example in a PostgreSQL schema of its own (a second Prisma schema and client that this app's Better Auth reads
  through, or, in one Prisma file, its tables renamed with `modelName`). Two instances over the same tables share users, sessions and the signing key set.
- **The framework's Prisma schema** can span several PostgreSQL schemas (Prisma's multi-schema support) and hold the
  app's own models beside them.

The schema the rules are built from can also hold another app's Better Auth tables. Access reads a table that is not
this instance's but looks like Better Auth's as another app's: an ordinary Resource, its secret columns sealed and its
owner columns never written. Which tables are this instance's, the two layouts (a Prisma file per app with
`resources: { authTables: null }`, or one Prisma file with one app's tables renamed with `modelName` and
`jwt: { schema }`), and the startup checks are in [Two apps in one schema](/docs/auth-tables#two-apps-in-one-schema).

## The levers

| Option | Takes | Default |
|---|---|---|
| `betterAuth` | Better Auth's options | required |
| `policies.rules` | The builder, its `.contract()`, or a pulled policies file as JSON | required, except on a registry-only server |
| `policies.claims` | The claims a token carries beside `sub`, by type: `{ role: "string", banned: "boolean" }` | required with `rules` |
| `policies.claimsOf` | `({ user, session }) => claims`, or a promise of them, when the claims are not the user's fields of the same name | each claim from the user's field |
| `policies.guardrails` | The org's guardrails, as pulled ([Guardrails](/docs/guardrails)) | none |
| `policies.lock` | The project's `avAccess.lock.json` ([The lock at startup](/docs/registry-and-cli#the-lock-at-startup)) | none |
| `policies.requireLock` | `true`: refuse to start without `policies.lock`. Recommended in production. | `false` |
| `policies.tokenTtl` | How long a token lives, in whole seconds from 300 to 900 | 900 |
| `principal` | `(identity) => principal \| null`, or a promise of it: maps `{ sub, claims }` to your principal | `me` is the identity |
| `profile` | `{ kind: "web" }` or `{ kind: "service" }`. Kiosk mode is a Better Auth plugin in `betterAuth.plugins` ([Kiosk mode](/docs/kiosk)) | `web` |
| `registry` | `{ enabled: true }` turns on the registry ([Namespaces, the registry and the CLI](/docs/registry-and-cli)) | `{ enabled: false }` |
| `registry.ownership` | `"first-push"` or `"assigned"` | `"first-push"` |
| `audit` | `true`, `false` or `{ sink }` ([The audit log](/docs/audit-log)) | off |
| `resources` | `{ users?, members?, authTables? }` ([Better Auth's tables as Resources](/docs/auth-tables)) | both off |
| `jwt` | `{ schema }`, the `jwt()` plugin's own `schema`: renames its `jwks` table ([Two apps in one schema](/docs/auth-tables#two-apps-in-one-schema)) | `jwks` |
| `passwords` | `{ argon2id, legacyScrypt? }` ([Passwords](/docs/passwords)) | `"owasp-minimum"` |
| `mcp` | `{ resource, openRegistration? }` ([Agents over MCP](/docs/agents-mcp)) | none |
| `audience` | This service's URL, for tokens addressed to it alone ([One audience per service](/docs/agents-mcp#one-audience-per-service)) | none |
| `crossOrigin` | `true` when Better Auth's routes are on another origin than the API's: `access.client.url` keeps Better Auth's absolute URL ([Access on the API's own origin](/docs/hosts#access-on-the-apis-own-origin)) | `false` |

An option `createAccess` does not take, or a block it cannot read, is refused with `ACCESS_OPTIONS_INVALID` and a
sentence that says what it takes.

## Claims

Each declared claim is read from the user's field of the same name. That field needs `input: false`, as `role` and
`banned` have above. A field without it is one the user sets themselves, at sign-up or with `/update-user`.
`createAccess` refuses such a field (`ACCESS_OPTIONS_INVALID`), for fields a plugin adds too.

Better Auth answers a sign-up that sends an `input: false` field by whether the field has a `defaultValue`: with one, the value sent is dropped without a word and the default is stored; without one, the sign-up fails `400 FIELD_NOT_ALLOWED`. Either way the user cannot set the claim.

- To read a claim from somewhere else (a field your server alone writes, a table of your own, the session), return
  it from `policies.claimsOf`. The check above runs only without `claimsOf`: with it, read no claim from a field the
  user can set. `claimsOf` must return every declared boolean claim, as `banned: user.banned === true`. An answer
  without one is a type error (`AccessClaimsAnswer`), and at run time it is refused and no token is issued.
- `null` or `undefined` for a boolean claim is `false`. A token carries every declared boolean claim.
- Read claims in `claimsOf` only from fields your server alone writes. Access does not check what it returns beyond
  the boolean claims.
- `policies.claims` is an `AccessClaimsDeclaration` (exported from `@aventara/access`, `@aventara/access/auth` and `@aventara/access/better-auth`, beside `AccessClaimsOf`, the claims a token carries): each
  claim's name and its type, `"string"`, `"number"` or `"boolean"`.
- A claim the rules read that `policies.claims` does not declare is a type error, and is refused at construction
  (`ACCESS_CLAIMS_UNDECLARED`).
- `tokenTtl` bounds how long a changed claim takes to reach every service. A user you ban gets the new claim with their
  next token.
- `claimsOf` may be async, to read a claim from a table of your own (an employee's role kept beside Better Auth's
  user). Access does not cache its answer. It runs when a token is issued, and once on each request read by its
  session cookie. A request with a bearer token reads the claims the token carries and does not run it. A query in `claimsOf` is that many more queries per request.

## The principal

`principal` is required when the rules are typed with your own principal, and optional when they are typed with
`AccessIdentity<typeof claims>`.

- Return `null` to leave the caller anonymous.
- Carry the token's claims as they are. A boolean claim the principal drops is unknown to the rules, so a deny such as
  `banned: true` refuses it.
- `principal` may be async: look the caller up in your own tables (`await prisma.employee.findUnique({ where: {
  authId: sub } })`). Access does not cache its answer. It runs once on every request whose cookie or token proves
  someone, and never for an anonymous one, so a query in it is one more query per request. If you cache it, key the
  cache by `sub` and keep its life short: a role you change reaches `me` only when the cache lets it go.
- A throw from `principal` (or `claimsOf`) reaches the framework as a throw from `state`, and `@aventara/core` 1.0.0-rc.16 reads one whose numeric `status` or `statusCode` is 401, 403 or 409 as a refusal: `401 A4000`, `403 A4001` or `409 A2013` (concurrent modification, retry), with core's own message and nothing of your error, not reported, and the request runs no operation. Any other throw is `500 A3000` (before 1.0.0-rc.16 a 409 was too). Catch an error from your own tables or an upstream service inside `principal`, so its status is not taken for the caller's.
- Return a new object for each user (one cached per user is fine). An object `principal` already returned for another
  user is refused with `ACCESS_OPTIONS_INVALID`: the audit log names the user each principal stands for. Only the
  object `principal` returns is checked; a `Map`, `Date` or other object inside it is not. `me` is a frozen copy of
  its plain data, so your object itself is never frozen.

## Profiles

| Profile | What it does |
|---|---|
| `{ kind: "web" }` | Better Auth as you configured it. The default. |
| `{ kind: "service" }` | Hands no caller a new session, and reads the principal from bearer tokens only |

On the `service` profile, the routes that start a session answer `404`: `/sign-in/*`, `/sign-up/*`, the OAuth callbacks
(`@better-auth/sso`'s OIDC and SAML ones too), and the plugins' routes that sign a user in. They are matched by Better
Auth's endpoint path, whatever the URL's spelling. Any other route cannot create a session either, and no session cookie
leaves `access.handler`. Your server's own calls to Better Auth's API with no request still sign users in.

## The plugins it installs

`createAccess` installs Better Auth's `jwt()` plugin and its own Access plugin (plugin id `aventara-access`). Putting
either in `betterAuth.plugins` is a type error, and is refused at run time with `ACCESS_PLUGIN_DUPLICATE`. So is a plugin
that defines one of `jwt()`'s endpoints. Every other Better Auth plugin passes through as it is.

With several plugins that start or hold sessions, list `onboarding()` first, then `bearer({ requireSignature: true })`,
then `kiosk()`: the onboarding plugin refuses `bearer()` listed before it (while sign-up signs users in), and the kiosk
refuses it listed after itself. Other plugins keep the order you give them; `createAccess` adds `jwt()` and its own
plugin after them, and runs a cookie integration (`nextCookies()`) last.

## What the instance holds

| Member | What it is |
|---|---|
| `access.handler` | Better Auth's request handler, `(Request) => Promise<Response>`, with Access's routes |
| `access.api` | Better Auth's server API, as `auth.api` |
| `access.options` | The options Better Auth runs with: your block plus the installed plugins. Your block's plain data (its plain objects and arrays) is a frozen copy taken when `createAccess` ran, so changing it in your block afterwards does not reach Better Auth. Plugin objects, functions and class instances (the adapter, a database client or pool) are kept as you gave them and not frozen |
| `access.$Infer` | Types only: `Session`, `Me` (the principal) and `Claims` |
| `access.policy` | The policy engine. It is built on first read. |
| `access.state({ headers })` | The request's state, `{ readonly me, readonly device }`. `device` is the enrolled kiosk device the request comes from (`{ id, name }`), beside the kiosk plugin, with or without a session; else `null` ([Kiosk mode](/docs/kiosk#which-device-sent-a-request)). `me` beside it is the user's session on that device: an identity from elsewhere (a session opened elsewhere, a token, an API key's session) sent with a till's credential is `null`; a session caller is ended, a token or an API key's session dropped with nothing ended. `device` is set only when the credential is the device's current one and, for a cookie, comes from a site Better Auth trusts (`null` for a retired credential, a cross-site cookie, or a cookie beside the `kiosk-device` header). `me` is a copy of the plain data `principal` returned (its plain objects and arrays, all the way down), frozen, and the state holds it read-only, so no code that runs during the request can replace or change the principal the policy decides for. A class instance, `Map`, `Set`, `Date`, typed array or getter is kept as you returned it and is not frozen: return plain data for the fields the rules read. Your own objects are never frozen. Under an OAuth access token, return a plain object: a `Map` or `Set` principal is not supported there, and a class instance loses its `#private` fields. The host passes `readOnly: true` for a request the framework decoded as reads alone: beside the kiosk plugin, that request is never a till's use of its session, whatever its method |
| `access.registry` | The registry's operator API, with `registry: { enabled: true }` only |
| `access.client` | Where Access is mounted and the `$access` verbs it serves ([The `$access` verbs](/docs/access-verbs)) |
| `access.mcp` | The framework's `mcp.authorization`, with `mcp` only ([Agents over MCP](/docs/agents-mcp)) |

## Tokens and sessions

`state` reads the `Authorization` header first. When the header is there, the session cookie is never read: a valid
`Bearer` token gives its identity, and anything else gives `me: null`.

A token is accepted when all of this holds:

- It is signed by a key of the instance's key set (`GET /api/auth/jwks`). Access reads the set every 5 minutes, and at
  once (at most every 5 seconds) for a key it does not hold.
- Its `iss` and its `aud` are both the instance's issuer. An audience list that merely includes it is refused.
- It has `sub`, `exp` and `iat`, has not expired, and was issued no longer ago than `tokenTtl`. 5 seconds of clock skew
  are allowed.
- It carries no claim beyond the declared ones.

The session cookie (the `web` profile) is read from Better Auth's store, never from its cookie cache, so a
revoked session gives `me: null` at once. On a request that may change something, the cookie counts only when the
request comes from a site Better Auth trusts (its `Origin`, or `Sec-Fetch-Site`).

A token is not revoked. One issued before a sign-out keeps verifying until it expires, for at most `tokenTtl` (15
minutes by default). A service that must see a sign-out at once reads the session instead.

Install the API-key plugin with `@better-auth/core`, both at the `better-auth` version the app has (`npm ls
better-auth`), as for the OAuth provider:

```sh
v=$(npm ls better-auth --depth=0 --json | node -p 'JSON.parse(require("fs").readFileSync(0, "utf8")).dependencies["better-auth"].version')
npm install --save-exact "@better-auth/core@$v" "@better-auth/api-key@$v"
```

Without `@better-auth/core` named, npm can put a newer `@better-auth/core` (1.7.30 beside `better-auth` 1.7.29) beside
the copy `better-auth` keeps, and `apiKey()` or `oauthProvider()` in `plugins` then fails to compile (`TS2322`).

An API key can mint a token. With `@better-auth/api-key` and `enableSessionForAPIKeys`, `GET /api/auth/token`
answers a request that carries only a key, as it answers a session. This is Better Auth's own behaviour (its `jwt()`
plugin, which Access carries), and earlier releases of Access had it too. The token is the key's owner until it
expires, for at most `tokenTtl` (15 minutes by default), even after the key is disabled or deleted, and requests made
with it do not count against the key's rate limit. When that matters:

- Set `policies.tokenTtl` short (300 seconds is the least it takes).
- Leave out `jwt()` where keys alone should mint no token. Under Access this is not open to you: `createAccess` and
  `aventaraAccess()` install `jwt()` themselves, as it is how Access issues tokens. Use the hook below instead.
- Refuse `/token` to a key in a Better Auth `after` hook. It reads no key: `GET /token` keeps its token only for the
  session the request's own session cookie names, so a key mints none from any header, `authorization` or
  `customAPIKeyGetter` the plugin reads it from, while a session (a cookie, or a `bearer()` token) still gets its own:

```ts
// src/api-key-token.hook.ts
import { APIError, createAuthMiddleware } from "better-auth/api";

/** Only a session cookie mints a token, never an API key: put it in `betterAuth.hooks.after`. */
export const keyMintsNoToken = createAuthMiddleware(async (ctx) => {
	const session = ctx.context.session;
	if (ctx.path !== "/token" || session === null) {
		return;
	}
	const cookie = await ctx.getSignedCookie(
		ctx.context.authCookies.sessionToken.name,
		ctx.context.secret,
	);
	if (session.session.token !== cookie) {
		throw new APIError("FORBIDDEN", {
			message: "An API key cannot mint a token.",
		});
	}
});
```

Then `hooks: { after: keyMintsNoToken }` in the `betterAuth` block (with `aventaraAccess()`, in your own
`betterAuth({...})`). A key sent to `/token` is answered `403`.

With Better Auth's OAuth provider ([Agents over MCP](/docs/agents-mcp)), a key can also record its owner's consent to a client. A
request that carries only a key can accept an authorization request (`POST /api/auth/oauth2/consent`, what the consent
page sends) or widen a consent (`POST /api/auth/oauth2/update-consent`), and the consent is stored as the user's. The
key gets no token from it: the code exchange refuses the key's session. But the user's own authorization request for
that client then skips the consent page and goes straight back to the client with a code. So someone with a leaked key
and a client of their own can approve that client in the user's name, and an authorization link the signed-in user
later follows hands the code to that client's redirect URI. Getting such a client takes no open registration: a
`cimd()` client is a metadata document anyone can host, and with the provider's dynamic registration on
(`allowDynamicClientRegistration`), a key is a signed-in user, so it can register an OAuth client itself (`POST
/api/auth/oauth2/register`) with `mcp.openRegistration` off. With the provider's defaults that route answers `403` to
a key and a session alike. Any app with the OAuth
provider and API-key sessions needs the hook below, whatever its registration settings. This is Better Auth's own
behaviour, and earlier releases of Access had it too.

Refuse the two consent routes to a key in a Better Auth `before` hook. They then record a consent only for a request
with a session cookie and no key. The hook asks the API-key plugin itself whether the request carries a key, so it
finds one from any source the plugin reads (a header, `authorization` or a `customAPIKeyGetter`): the plugin builds
the key's session in a `before` hook of its own, which runs after yours. An `after` hook cannot do this, as the
consent is stored before it runs.

```ts
// src/api-key-consent.hook.ts
import type { HookEndpointContext } from "better-auth";
import { APIError, createAuthMiddleware } from "better-auth/api";

/** The OAuth provider's routes that record or widen a user's consent to a client. */
const consentRoutes = new Set(["/oauth2/consent", "/oauth2/update-consent"]);

/** Only a session cookie records an OAuth consent, never an API key: put it in `betterAuth.hooks.before`. */
export const keyRecordsNoConsent = createAuthMiddleware(async (ctx) => {
	if (!consentRoutes.has(ctx.path)) {
		return;
	}
	const cookie = await ctx.getSignedCookie(
		ctx.context.authCookies.sessionToken.name,
		ctx.context.secret,
	);
	// The API-key plugin's own test for a key in this request, from any source it reads one.
	const carriesKey = ctx.context.options.plugins?.some(
		(plugin) =>
			plugin.id === "api-key" &&
			plugin.hooks?.before?.some((hook) =>
				hook.matcher(ctx as HookEndpointContext),
			),
	);
	if (!cookie || carriesKey) {
		throw new APIError("FORBIDDEN", {
			message: "Only a session cookie can record an OAuth consent.",
		});
	}
});
```

Wired beside the token hook, in the `betterAuth` block (with `aventaraAccess()`, in your own `betterAuth({...})`):
`hooks: { before: keyRecordsNoConsent, after: keyMintsNoToken }`. A key sent to either consent route is answered
`403`, alone or beside any cookie (its owner's or another user's), and so is a request with no session cookie. A
`bearer()` session is refused too (`bearer()` sets the cookie in its own `before` hook, after yours), so the user's
consent page must send the session cookie; a consent page that sends only a bearer token stops working.

A key is its owner on Better Auth's routes too, so a key alone can also create more keys (`/api-key/create`):
when a key leaks, revoke all of its owner's keys, not only that one.

A session cookie set to `sameSite: "none"` is refused with `ACCESS_OPTIONS_INVALID` unless `trustedOrigins` names the
origins your app is served from.

Better Auth's origin and CSRF checks stay on, or Access refuses to start (`ACCESS_OPTIONS_INVALID`): with them
off, a sign-in form another site posts signs the browser in, and a request with the session cookie acts as its user.
Refused, whatever NODE_ENV: `advanced.disableOriginCheck` (`true`, or a list of paths) and `advanced.disableCSRFCheck`;
and the checks off in Better Auth's context (`skipOriginCheck`, `skipCSRFCheck`), as another plugin's `init` may set
them, but for `@better-auth/sso`'s SAML paths. Outside NODE_ENV=test, Better Auth's test mode is refused too: it takes
any value of the `TEST` environment variable but `"false"` as test mode, which turns these checks and its secret check
off. Under NODE_ENV=test, Better Auth's own default stands: it turns the origin check off unless you write
`advanced.disableOriginCheck: false`, as a test of origins does. There is no way around the refusal of the two options: [Instead of turning the CSRF
check off](/docs/hosts#instead-of-turning-the-csrf-check-off) says what to do for an API, a native app, another
server, tests and local development.

`trustedOrigins` is also Better Auth's CSRF and redirect allowlist, so a wildcard in it must sit under a domain you
own. An entry whose host is a wildcard alone (`"*"`, `"http://*"`, `"*://*"`, `"*:3000"`), here or in
`BETTER_AUTH_TRUSTED_ORIGINS`, trusts every site, as the CSRF check off would, and is refused
(`ACCESS_OPTIONS_INVALID`). Access warns of any other wildcard (`https://*.example.com`) outside
`NODE_ENV=production` (`ACCESS_TRUSTED_ORIGIN_WILDCARD`) and takes it; what it cannot guarantee when a wildcard matches a site you do not control is in [Trusted origins and
wildcards](/docs/hosts#trusted-origins-and-wildcards).

### When a user's role changes

A role read in `principal` or `claimsOf` takes effect on the user's next request read by a session cookie. To make
the user sign in again after a role change (a manager demoted), end their sessions with Better Auth's admin plugin
(`admin()` in `betterAuth.plugins`): your server calls `revokeUserSessions` with the request headers of an admin who
made the change. Ending sessions does not stop anyone from signing in again: for someone who leaves, see
[below](#when-someone-leaves).

```ts
// src/staff.role-change.ts
import { access } from "./access.js";

/**
 * `access.api.revokeUserSessions`, as Better Auth's admin plugin types it once `admin()`
 * is in `betterAuth.plugins` (named here so this file compiles beside any `access.ts`).
 */
type AdminApi = {
	revokeUserSessions(input: {
		readonly body: { readonly userId: string };
		readonly headers: Headers;
	}): Promise<{ readonly success: boolean }>;
};

/** After your own write of `userId`'s new role, made by the admin whose request `headers` carries. */
export const endSessionsOf = async (userId: string, headers: Headers) => {
	const api = access.api as unknown as AdminApi;
	await api.revokeUserSessions({ body: { userId }, headers });
};
```

- The call needs an admin's session: with another user's headers it is refused `403`, and with none `401`.
- Every session of the user ends at once, on every device: a cookie gives `me: null` on its next request.
- The user's password and kiosk PIN still work. They sign in (or switch in at a till) again, and their new session
  reads the new role.
- A token issued before keeps verifying until it expires, for at most `tokenTtl` (15 minutes by default).
- A till stays enrolled. Ending a user's sessions ends their PIN session on it, and they switch in again with their PIN;
  the device belongs to the till, not to its users. Revoke a device with `kioskOf(access).revokeDevice` ([Kiosk](/docs/kiosk)).
- An app that builds Better Auth itself (the Better Auth plugin) can also end them with no admin request, through
  Better Auth's internal adapter: `(await auth.$context).internalAdapter.deleteUserSessions(userId)`.

`createAccess` does not hand out Better Auth's context, so a role change made where there is no admin's request (a
job, a PIN-switched owner on a till, a change in your own tables) cannot call `revokeUserSessions`. A Better Auth
plugin of your own can hold the context Better Auth gives its `init`, and your server ends the sessions through it,
with no request:

```ts
// src/session-ender.plugin.ts
import type { AuthContext, BetterAuthPlugin } from "better-auth";

let context: AuthContext | undefined;

/** Put `sessionEnder()` in `betterAuth.plugins`: it keeps Better Auth's context for `endSessionsOf`. */
export const sessionEnder = (): BetterAuthPlugin => ({
	id: "session-ender",
	init: (ctx) => {
		context = ctx;
	},
});

/** Ends every session of `userId`, on every device, from server code alone. */
export const endSessionsOf = async (userId: string): Promise<void> => {
	if (context === undefined) {
		throw new Error("sessionEnder() is not in betterAuth.plugins");
	}
	await context.internalAdapter.deleteUserSessions(userId);
};
```

It needs neither `admin()` nor a second role source. Everything above holds for it too: the sessions end at once, a
PIN session on a till included; the password and PIN still work; a token issued before lives out its `tokenTtl`.
Call it only from your own server code, after the write that changed the role, with a user id your server chose,
never one a request sent. `context` belongs to the module and the last `init` sets it: put `sessionEnder()` in one
Better Auth instance only (a second instance's would end sessions in that instance's database instead).

### When someone leaves

Ending a leaver's sessions is not enough: their password and their kiosk PIN still open new ones. Ban them, or remove
them, with the admin plugin's `banUser` or `removeUser`, called with an admin's request headers as above:

```ts
// src/staff.offboarding.ts
import { access } from "./access.js";

/** Better Auth's admin plugin's `banUser` and `removeUser`, as `access.api` carries them once `admin()` is on. */
type AdminApi = {
	banUser(input: {
		readonly body: { readonly userId: string; readonly banReason?: string };
		readonly headers: Headers;
	}): Promise<unknown>;
	removeUser(input: {
		readonly body: { readonly userId: string };
		readonly headers: Headers;
	}): Promise<{ readonly success: boolean }>;
};

/**
 * Ends `userId`'s sessions and refuses them new ones, password and PIN alike, and
 * Access counts them as nobody. Their rows stay, API keys included (see below).
 */
export const banLeaver = async (userId: string, headers: Headers) => {
	const api = access.api as unknown as AdminApi;
	await api.banUser({ body: { userId, banReason: "left" }, headers });
};

/** Deletes `userId`: their sessions, accounts and kiosk PIN go with the user row. */
export const removeLeaver = async (userId: string, headers: Headers) => {
	const api = access.api as unknown as AdminApi;
	await api.removeUser({ body: { userId }, headers });
};
```

- A ban ends every session of the user at once, and sets the user's `banned` field. Better Auth then refuses them a new
  session, by password (`403 BANNED_USER`) or by PIN at a till. A banned user cannot enroll a till, their device
  enrollment codes stop working, and they cannot approve on a till ([Kiosk](/docs/kiosk)).
- A token issued before the ban keeps verifying, still carrying `banned: false` (the claim in the samples here), for
  at most `tokenTtl`. A service that must refuse at once reads the session instead.
- With the API-key plugin (`@better-auth/api-key` with `enableSessionForAPIKeys`), a ban does not stop the leaver's
  keys. The plugin builds a session for a key's owner without checking the ban, so Better Auth's own routes still act
  as them. Access checks it: for a user the admin plugin holds banned, `me` is `null` whatever session the request
  carries, and `GET /token` issues no token (`403 BANNED_USER`). To stop the keys everywhere, remove the user (a key
  whose owner is gone opens nothing), or delete the plugin's `apikey` rows whose `referenceId` is the leaver's id.
  The plugin's own routes let only a key's owner delete it, and refuse a banned owner.
- Removing a user deletes their row. Their kiosk PIN goes with it (the PIN table references the user with `onDelete:
  cascade`), so keep foreign keys on where your database lets you turn them off.
- `banUser` takes `banExpiresIn` (seconds) for a ban that ends by itself. Without it the ban never ends, unless the app
  set `admin({ defaultBanExpiresIn })`: then every ban ends after that many seconds, and `banUser` cannot make one
  permanent (`banExpiresIn: 0` counts as left out). For someone who left, leave `defaultBanExpiresIn` unset, or remove
  them.

### What `admin()` also opens

`admin()` mounts more than `revokeUserSessions`, `banUser` and `removeUser`. Under `/admin/` it also serves
impersonating a user, setting a user's role or password, creating and updating users, and listing users and their
sessions. Each is allowed to every user whose `role` the plugin counts as an admin role, and by default that is any
user whose `role` is `"admin"`: the role the samples here give an app's administrators. With the defaults, every app
admin may sign in as any other non-admin user and set anyone's password.

Give the plugin a role of its own, that your rules do not use, and give it only to the people who should hold those
powers: `admin({ adminRoles: ["auth-admin"], roles: { "auth-admin": adminAc, user: userAc } })`, with `adminAc` and
`userAc` from `better-auth/plugins/admin/access`. A role made with that module's `defaultAc.newRole({ session:
["revoke"], user: ["ban"] })` may only end sessions and ban, once it is listed in `roles` beside the others (`roles: {
"auth-admin": adminAc, ops, user: userAc }`, with `ops` that role). A user whose role is not in `roles` gets none of
the plugin's routes.

## Social and OIDC sign-in

Better Auth's `socialProviders` (Google, GitHub, Apple, Microsoft and the rest) and its `genericOAuth()` plugin (any
OAuth or OIDC provider) work under Access as they do without it. Their callbacks, and `@better-auth/sso`'s, start a
session: the `service` profile answers them `404`, and the audit log records them. Access adds no option for them, and
a few of Better Auth's choices are yours to make:

- **Account linking.** Better Auth signs a provider's user in as the existing user with the same email when the
  provider says the address is verified, or when the provider is listed in `account.accountLinking.trustedProviders`.
  Do not list a `genericOAuth()` provider there unless it verifies addresses and its users cannot set their own: with
  it listed, someone who registers a victim's address at that provider, before or after the victim signs up, signs in
  as the victim. Keep `account.accountLinking.allowDifferentEmails` off (the default): on, a provider account at any
  address can be linked to the signed-in user, so whoever holds a session for a moment can add a sign-in method of
  their own that outlives it. Keep `requireLocalEmailVerified` at its default, `true`. Microsoft Entra ID reports a
  verified address only through the `email_verified`, `verified_primary_email` or `verified_secondary_email` claims;
  without them, its users' addresses count as not verified.
- **An ID-token sign-in answers the session token.** `POST /sign-in/social` with `idToken` (a native app's Google or
  Apple sign-in) signs the user in at once and returns the session's `token` in its JSON body; with `bearer()` that
  token is a credential on its own. Never log that response, in the app or in a proxy. The audit log keeps no token.
- **`confirmPassword` cannot confirm a user who has no password.** A user who signs in only through a provider has no
  password, so `access.confirmPassword` refuses them (`400 INVALID_PASSWORD`), and each try counts as a wrong
  password. Ask such a user to sign in again through their provider instead, and check that the session is new (its
  `createdAt`) before the sensitive action.
- **Organization invitations need a verified email.** Access requires `requireEmailVerificationOnInvitation: true`
  (GHSA-fmh4-wcc4-5jm3), so a user whose provider reports no verified address (Microsoft Entra ID without the claims
  above, a `genericOAuth()` provider that sends `email_verified: false`) cannot accept an invitation. Add such a user
  from your server with the organization plugin's `addMember` instead.

`/link-social` checks no session age: Better Auth asks only for a session there, where `/unlink-account` asks for one
signed in within `session.freshAge` (a day by default). To ask the same before a sign-in method is added, refuse an
older session in a `before` hook:

```ts
// src/link-social-fresh.hook.ts
import { APIError, createAuthMiddleware, getSessionFromCtx } from "better-auth/api";

/** `/link-social` only for a session signed in within `session.freshAge`: put it in `betterAuth.hooks.before`. */
export const linkNeedsFreshSession = createAuthMiddleware(async (ctx) => {
	if (ctx.path !== "/link-social") {
		return;
	}
	const session = await getSessionFromCtx(ctx);
	const freshAge = ctx.context.sessionConfig.freshAge * 1000;
	if (
		session !== null &&
		freshAge !== 0 &&
		Date.now() - new Date(session.session.createdAt).getTime() >= freshAge
	) {
		throw new APIError("FORBIDDEN", {
			message: "Sign in again to link another account.",
		});
	}
});
```

Then `hooks: { before: linkNeedsFreshSession }` in the `betterAuth` block (with `aventaraAccess()`, in your own
`betterAuth({...})`). Better Auth takes one `before` hook: beside another of yours, call both from one middleware.

## Better Auth's tables

Better Auth's tables go into your schema the way Better Auth's docs say. With Prisma,
`npx auth@~1.7.27 generate --config src/access.ts --yes` writes Better Auth's models (and Access's own tables, when `audit` or
`registry` is on) into `prisma/schema.prisma`. It reads the module's default export. Then migrate with Prisma and run
`aventara:prepare` again. `generate` maps Better Auth's `User` model to the table `user` (`@@map("user")`). If you already ran `prisma db push` from the CLI's next steps, the scaffold's table is still `User`, so this push wants to drop it and create `user`, and Prisma asks before it drops a table that holds rows. On a new project with nothing to keep, let it; to keep the rows on PostgreSQL, rename the table from `User` to `user` in the database first. Run the scaffold's first `db push` after this step to avoid it. Its first run may print a Babel note that an identifier such as `AvComputedFields` "is not
declared in Babel's scope tracker": a type the discovery artifact re-exports, and harmless.

Access closes Better Auth's tables to every request until you open them ([Better Auth's tables as
Resources](/docs/auth-tables)).

Under pnpm with `declaration: true` (the NestJS scaffold's `tsconfig.json` sets it), exporting the `createAccess`
instance fails with `TS2883` or `TS2742` when a Better Auth plugin in it has types your project cannot name. `admin()`,
`twoFactor()` and `passkey()` do (their types reach zod's, and `passkey()`'s `@simplewebauthn/server`'s), and other
plugins may. This is Better Auth's typing (an exported Better Auth instance of your own fails the same way: keep it
unexported). Annotate the `createAccess` export with `Access` (from `@aventara/access/auth`) over Better Auth's own options type:
`export const access: Access<BetterAuthOptions, typeof claims, Record<never, never>, AccessIdentity<typeof claims>> =
createAccess({ … })`. Its four types are Better Auth's options (`BetterAuthOptions` from `better-auth`), the claims,
the fields the rules govern, and the principal (`AccessIdentity<typeof claims>` without a `principal`
option, else what it returns). The annotated `access.api` is Better Auth's API without the plugins' endpoints: call
one of those through a type of its own, as [When a user's role changes](#when-a-users-role-changes) does. Left
unannotated, the instance keeps every plugin's types. A server app that ships no declaration files can instead set
`"declaration": false` in its `tsconfig.json`. Adding `zod` as a dependency does not help.

Read the governed fields from your rules instead of writing them: with the builder's rules,
`type Governed = ReturnType<typeof rules.contract> extends AccessPolicies<infer G> ? G : never` (`AccessPolicies` from
`@aventara/access`) gives the type (`Record<never, never>` when they govern none, such as
`{ readonly User: readonly "email"[] }` when they do). `Record<never, never>` type-checks whatever the rules govern,
but the annotated instance then tells the framework's types and `access.policy` that no field is governed: use it
only when the rules govern none.

## User ids

Better Auth's ids are strings. If `User.id` in `prisma/schema.prisma` is an `Int` (`aventara new` 1.0.0-rc.11 and
earlier writes one), make it `id String @id @default(cuid())` before you run `generate`. Better Auth's numeric ids
(`advanced.database.generateId: "serial"`) are refused: under them Better Auth does not enforce its single-use checks
(`private_key_jwt` client assertions, DPoP proofs, SAML assertion ids, the magic-link, email-OTP and SIWE locks), and
ids written differently (`"01"`, `"1e0"`) name the same user. Ids the database makes
(`advanced.database.generateId: false`, or the earlier `advanced.generateId: false`) are refused too: Access does not
support them. A `generateId` function is not checked: it must not answer `false` for a model.

Moving an app off numeric ids is on [Upgrading](/docs/upgrading#100-rc1-to-100-rc2).

## SQLite

Access runs on SQLite either way Better Auth reaches it. `examples/sqlite` in the repository runs both: sign-up, sign-in,
a token, `me` by cookie and by token, and a decision of the rules.

On Better Auth's Prisma adapter, with the Prisma 7 client on its better-sqlite3 driver adapter
(`@prisma/adapter-better-sqlite3`) and `provider: "sqlite"`. Better Auth's models go into a `provider = "sqlite"`
schema as on PostgreSQL, and Access finds each table by its Prisma model:

```ts
// src/access.sqlite.ts
import { createAccess } from "@aventara/access/auth";
import { PrismaBetterSqlite3 } from "@prisma/adapter-better-sqlite3";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { policies } from "./access.policies.js";
import { PrismaClient } from "./generated/prisma/client.js";

/** Better Auth's own Prisma client on the SQLite file: never the one your framework adapter is given. */
const prisma = new PrismaClient({
	adapter: new PrismaBetterSqlite3({
		url: process.env.DATABASE_URL ?? "file:./dev.db",
		// Refused at once while another connection's transaction holds the file, instead
		// of stopping the process for better-sqlite3's default 5 s busy wait.
		timeout: 0,
	}),
});

const claims = { role: "string", banned: "boolean" } as const;

export const access = createAccess({
	betterAuth: {
		database: prismaAdapter(prisma, { provider: "sqlite" }),
		emailAndPassword: { enabled: true },
		user: {
			additionalFields: {
				role: { type: "string", required: false, input: false },
				banned: { type: "boolean", required: false, input: false },
			},
		},
	},
	policies: { rules: policies, claims },
	principal: ({ sub, claims }) => ({
		id: sub,
		claims: {
			...(claims.role === "admin" ? { role: "admin" as const } : {}),
			...(claims.banned === undefined ? {} : { banned: claims.banned }),
		},
	}),
	resources: { users: true },
});

export default access;
```

The later samples import `{ access }` from `./access.js`: copy this file to `src/access.ts` (or point the imports at
this name), and add the kiosk and onboarding plugins to its `betterAuth.plugins`. Better Auth's CLI reads the module's
default export: `npx auth@~1.7.27 generate --config src/access.sqlite.ts --yes`
writes Better Auth's models into `prisma/schema.prisma`, and Prisma makes the tables (`npx prisma db push`, or
`npx prisma migrate dev`).

On Better Auth's built-in SQLite, `database` is the database itself: Node's `DatabaseSync` (`node:sqlite`), as here, or
a better-sqlite3 `Database`. This sample opens the scaffold's own `dev.db`, the file `DATABASE_URL` names, so Better
Auth writes the same `user` rows the framework reads through Prisma. Prisma owns the tables: Better Auth's models are
in `prisma/schema.prisma` (as `generate` writes them from the Prisma-adapter sample above) and `npx prisma db push`
makes them. Do not run Better Auth's migration on that file: it finds nothing to make, and warns that Prisma's
date columns are not the type it would make. Off Prisma's adapter nothing ties a table to a Resource by name, so
`resources.authTables` names the Prisma model each one is ([Better Auth's tables as Resources](/docs/auth-tables)):

```ts
// src/access.sqlite-builtin.ts
import { DatabaseSync } from "node:sqlite";
import { createAccess } from "@aventara/access/auth";
import { policies } from "./access.policies.js";

const claims = { role: "string", banned: "boolean" } as const;

export const access = createAccess({
	betterAuth: {
		// The scaffold's `dev.db` (Prisma's `file:` URL, as a path from the project root,
		// without any `?` query).
		database: new DatabaseSync(
			(process.env.DATABASE_URL ?? "file:./dev.db")
				.replace(/^file:/, "")
				.replace(/\?.*$/, ""),
		),
		emailAndPassword: { enabled: true },
		user: {
			additionalFields: {
				role: { type: "string", required: false, input: false },
				banned: { type: "boolean", required: false, input: false },
			},
		},
	},
	policies: { rules: policies, claims },
	principal: ({ sub, claims }) => ({
		id: sub,
		claims: {
			...(claims.role === "admin" ? { role: "admin" as const } : {}),
			...(claims.banned === undefined ? {} : { banned: claims.banned }),
		},
	}),
	resources: {
		users: true,
		authTables: {
			user: "User",
			session: "Session",
			account: "Account",
			verification: "Verification",
			jwks: "Jwks",
		},
	},
});

export default access;
```

On a file of its own, which nothing else reads (no framework Resource on Better Auth's tables), Better Auth's
migration makes the tables instead: `npx auth@~1.7.27 migrate --config src/access.sqlite-builtin.ts --yes`. Keep one
owner per file, Prisma or Better Auth's migration, never both.

### Give Better Auth a connection of its own

On SQLite, Better Auth must have a database connection that nothing else writes through: a `PrismaClient` (with its
own better-sqlite3 driver adapter) made for Better Auth alone, as in the sample above, or Better Auth's built-in SQLite.
Never hand Better Auth's adapter the Prisma client your framework adapter or your own code uses. With kiosk mode, the
audit log or the registry on, this is a requirement, not a tuning choice.

SQLite takes one write at a time per file, and Prisma's better-sqlite3 driver adapter holds one connection per client.
Only an interactive transaction (`$transaction(async (tx) => …)`) takes that connection's lock. A plain query that
arrives while one is open runs on the same connection, inside it. `examples/sqlite` shows what that means:

- **Better Auth on the same Prisma client as another transaction.** A Better Auth write that lands while another
  request's interactive transaction is open (a framework write with `forceTransaction`, or any `$transaction` of
  yours) runs inside it. Better Auth answers success, and when that transaction rolls back the write goes with it. For
  a sign-up that loses a user. For the writes security rests on it is worse: an audit row, a session revocation, a ban,
  a kiosk device's or PIN's failure counter, each answered as done and then undone.
- **The other way round.** Better Auth opens short transactions of its own on Prisma's adapter: with `transaction:
  true`, and for a few steps (using up a verification value, counting a two-factor attempt or a rate-limit hit in the
  database). A framework write or one of yours that arrives on a shared client while one is open runs inside it, and
  is undone if that Better Auth step fails.
- **Better Auth on a connection of its own to the same file** (a second Prisma client, or its built-in SQLite). A write
  while the other connection's transaction holds the file is refused: SQLite answers "database is locked". Nothing a
  client was told succeeded is undone, and the write is lost only if the client gives up. How soon, and what the
  client sees, depends on the connection:
  - Both connections wait first, for better-sqlite3's busy timeout (its `timeout` option, 5000 ms by default), on
    every write that does not fail before it waits (measured: a Prisma client's writes and the kiosk's on the built-in
    SQLite wait; a sign-up on the built-in SQLite is refused at once). better-sqlite3 waits synchronously, so the
    whole Node.js process stops while it does: the transaction that holds the file cannot commit either, and both
    take the full 5 s. Give Better Auth's connection a short busy timeout, so the write is refused at once and the
    other transaction is not held: `new PrismaBetterSqlite3({ url, timeout: 0 })`, or
    `new Database(file, { timeout: 0 })` for the built-in SQLite on better-sqlite3 (node:sqlite's `DatabaseSync`
    waits for none unless given a `timeout`) (or a few hundred milliseconds at most; the process
    stops for as long).
  - Better Auth answers what the route makes of the refusal: a sign-up `422 FAILED_TO_CREATE_USER`; the kiosk's
    routes and `kioskOf(auth)`'s calls `409 KIOSK_DEVICE_BUSY`. Another route that does not map it may answer a `500`
    with no code. Retry it.

  Keep transactions on SQLite to milliseconds, so such refusals stay rare.
- **Better Auth's built-in SQLite, on a database nothing else writes.** Its query builder (Kysely) runs one query or
  transaction at a time on that database, so its own writes never meet inside another's transaction.

On the framework's side, a change to `@aventara/prisma7-adapter` makes its plain operations wait for an open
transaction on its client ([framework pull request #221](https://github.com/mhmd-hatem/Aventara-Framework/pull/221)).
That covers the framework's queries, not the ones Better Auth sends through a Prisma client, so Better Auth needs its
own connection either way.
