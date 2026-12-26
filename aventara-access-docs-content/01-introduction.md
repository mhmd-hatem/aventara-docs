---
title: "Introduction"
description: "What Aventara Access is, its parts, its status and what it needs."
order: 1
section: get-started
---

# Introduction

Aventara Access adds authorization to [Better Auth](https://www.better-auth.com). Better Auth signs users in and issues their tokens. Access decides what each user may do with each row and each field.

You write role-first rules, typed from your app's schema. Access compiles them to a policies file: plain JSON in the `aventara-access/policies@1` format. Its engine answers the questions an [Aventara](https://aventara.razor34.dev/framework/docs/introduction) app asks on every request: who may read, create, update or delete which rows, and which fields they may see.

Access is authorization only. It adds no token endpoint and no OAuth route of its own. Every credential comes from Better Auth: sessions, the `jwt()` plugin's tokens, and the OAuth provider's tokens for agents.

## A first look

A rule set reads like this. Roles first, then what each role may do, then what is refused whatever the grants say.

```ts
import { definePolicies } from "@aventara/access";
import { model } from "./generated/aventara/discovery.artifact.js";

export type Principal = {
	id: string;
	claims: { role?: "admin"; banned?: boolean };
};

export const policies = definePolicies(model)
	.principal<Principal>()
	.roles(({ me }) => ({
		admin: { global: { claims: { role: "admin" } } },
		dm: {
			on: "Campaign",
			where: { members: { some: { userId: me.id, role: "DM" } } },
		},
	}))
	.grants(({ grant }) => [
		grant("signedIn", "read", "Campaign"),
		grant("dm", ["read", "create", "update", "delete"], "Note", { in: "campaign" }),
	])
	.denies(({ deny }) => [deny("*", "*", { if: { claims: { banned: true } } })]);
```

Every name in a rule is checked against your schema. A Resource, field, relation or enum value that does not exist is a type error at the key that names it. See [Rules](/docs/rules) for the whole language.

## The parts

| Part | What it does |
|---|---|
| `@aventara/access` | `definePolicies`, `createAccessEngine`, `defineGuardrails`: the rules and the engine. They need no Better Auth and no server. |
| `@aventara/access/auth` | `createAccess`: Better Auth with Access beside it. Tokens with claims, the engine, each request's principal. |
| `@aventara/access/better-auth` | `aventaraAccess()`, `accessOf`, `aventaraAccessClient()`: Access as a plugin of the Better Auth you build yourself, and its client plugin. |
| `@aventara/access/standalone` | `serve(access)`: Access as its own HTTP server. |
| `@aventara/better-auth-kiosk` | `kiosk()`: shared tills with staff switching by PIN, as a Better Auth plugin of its own ([Kiosk mode](/docs/kiosk)). |
| `@aventara/better-auth-onboarding` | `onboarding()`: users held at the door until they finish what your app asks, as a Better Auth plugin of its own ([Onboarding](/docs/onboarding)). |
| The registry | Namespaces, keys and the org's guardrails, stored in Better Auth's database. |
| `avaccess` | The command line: `push`, `pull`, `verify`, `status`, `diff`, `keys`, `generate`, `schema`, `serve`, `skill`. |
| The generated client | Two TypeScript files (`avAccess.ts` and `avAccess.internal.ts`) that decide for a service that does not run on Aventara. |

## Three ways to use it

| You want | Use | Read |
|---|---|---|
| Better Auth and Access set up together | `createAccess()` | [createAccess](/docs/create-access), then [Hosts](/docs/hosts) |
| Access added to the Better Auth you already have | `aventaraAccess()` and `accessOf(auth)` | [The Better Auth plugin](/docs/better-auth-plugin) |
| Rules only, with your own authentication | `definePolicies(…).engine()` on the framework's `policy` option | [Rules](/docs/rules), [Hosts](/docs/hosts#the-engine-alone) |

When several services share one Access server, each service owns a namespace and pushes its own rules to the registry ([Namespaces, the registry and the CLI](/docs/registry-and-cli)). A service that does not run on Aventara decides with a generated client ([The generated client](/docs/generated-client)).

## How a request is decided

1. The host hands Access the request's headers. Access reads the principal from a bearer token or the session cookie.
2. The framework asks the engine: may this principal run this action on this Resource, on which rows, and with which fields.
3. The engine answers from the policies file. Nothing is allowed until a grant allows it, and any matching deny wins.

A refused request is answered `403 A4002` by the framework. Every decision can go to the [audit log](/docs/audit-log).

## Status and requirements

Access `1.0.0-rc.12` is a release candidate of 1.0. Its public API can still change before the stable release.

| | Version |
|---|---|
| `@aventara/access` | `1.0.0-rc.12` |
| `@aventara/better-auth-kiosk`, `@aventara/better-auth-onboarding`, `@aventara/better-auth-pi` | `1.0.0-rc.12`, beside it (move them together) |
| Aventara framework (`@aventara/core` and the packages that host it) | `1.0.0-rc.22` or later (tested on `1.0.0-rc.26`, the release to run). A framework before 1.0.0-rc.22 refuses Access before it listens. |
| Better Auth | `~1.7.27` (1.7.27 or a later 1.7 patch; tested on 1.7.29) |
| Node.js | `^22.23.4 \|\| >=24.22.1` |

Access has no dependency on the framework, so your package manager will not move the framework for you: its engine and
its instance fit the framework's types by shape. [Installation](/docs/installation) has the full list.

## What changed in 1.0.0-rc.12

Released beside `@aventara/better-auth-kiosk`, `@aventara/better-auth-onboarding` and `@aventara/better-auth-pi`
`1.0.0-rc.12`. Tested with `@aventara/core` `1.0.0-rc.26` and `better-auth` 1.7.29. [Upgrading](/docs/upgrading#100-rc11-to-100-rc12)
has the steps; the package's `CHANGELOG.md` lists everything.

- **Rules over the framework's limits are refused at startup** (framework 1.0.0-rc.26 or later): `createFramework` fails
  with `ACCESS_POLICIES_INVALID` when a condition the rules can hand the framework is over the root's
  `maxBooleanNodes`, `maxNestingDepth` or `maxJsonDepth`. Raise the root's limits or simplify the rules. There is no
  cost per request ([A rule within the framework's limits](/docs/rules#a-rule-within-the-frameworks-limits)).
- **A NULL never lets a row past a deny**, and a grant's `every` holds only where its condition is definitely true on
  every related row, on any framework release. `can` reads rules the same way as the scope.
- **Ready for framework 1.0.0-rc.26**: a `Json` comparison inside a to-many under `NOT`, `every` or `none` now works, a
  list read answers one page (Access's own reads are unchanged), and a refused upsert or `$connectOrCreate` answers one
  message.
- **More `ACCESS_READ_GOVERNED_UNIQUE` warnings** where callers may choose a row's identifier, and the guide explains
  which answers tell a caller that a hidden row exists ([Answers that tell a hidden row exists](/docs/rules#answers-that-tell-a-hidden-row-exists)).

## What changed in 1.0.0-rc.11

Released beside `@aventara/better-auth-kiosk`, `@aventara/better-auth-onboarding` and `@aventara/better-auth-pi`
`1.0.0-rc.11`. Tested with `@aventara/core` `1.0.0-rc.24` and `better-auth` 1.7.29; it still runs on `@aventara/core`
1.0.0-rc.22 or later. [Upgrading](/docs/upgrading) has the steps; the package's `CHANGELOG.md` lists everything.

- **Security fix.** With two apps' Better Auth tables in one rules' schema under different names (an admin app beside the
  app it administers), a grant that reached the other app's tables (`"*"`, or one naming the table) read its session
  tokens, password hashes, provider tokens, verification values and JWT signing key. Access now reads such a table as
  another app's: its secret columns are in no answer, and the columns that say whose a row is take no write
  ([Look-alikes](/docs/auth-tables#look-alikes-another-better-auths-tables)). Take this release at once if your schema
  holds two apps' tables, and rotate those secrets if a grant reached them.
- `resources.authTables` works on Better Auth's Prisma adapter, and `createAccess({ jwt: { schema } })` renames the
  `jwks` table, so two apps can share one schema ([Two apps in one schema](/docs/auth-tables#two-apps-in-one-schema)).
- A create or update grant that names a field of an opened Better Auth table Access never writes (any `User` field but
  `role`) is refused at startup. Before, the app started and each such write failed.
- Move the framework to `1.0.0-rc.24` with it: anyone with rules on 1.0.0-rc.23 or earlier should. It fixes nine security
  gaps in writes under a policy, and refuses a request that changes one record in two places (`422 A2004`)
  ([Upgrading](/docs/upgrading)).
- `createAccess` runs Better Auth's cookie integration (`nextCookies()`) last, wherever you list it.
- A refused `POST /link/pi` says what the conflict is; the code stays `PI_ACCOUNT_CONFLICT`.

## What changed in 1.0.0-rc.10

Released beside `@aventara/better-auth-kiosk` and `@aventara/better-auth-onboarding` `1.0.0-rc.10`, and with the first
release of `@aventara/better-auth-pi`. Tested with `@aventara/core` `1.0.0-rc.23` and `better-auth` 1.7.29; it still
runs on `@aventara/core` 1.0.0-rc.22 or later. [Upgrading](/docs/upgrading) has the steps; the package's
`CHANGELOG.md` lists everything.

- The per-account lockout on server calls ([Rate limits on server calls](/docs/access-verbs#rate-limits-on-server-calls))
  now holds in every storage: with `rateLimit.storage: "database"` a lock lasts its 5 minutes (it lasted about a
  minute), with `secondaryStorage` the 10th failure locks the target for 5 minutes from then, and in memory a flood of
  new addresses or targets can no longer drop a live lock. A `customRules` entry that is `false` turns off the
  per-address count only; the lockout stays on unless `rateLimit.enabled` is `false`.
- The audit log records a refused OAuth or SSO sign-in (Better Auth's callback redirects to its error URL) as
  `sign-in-failed`, and names the provider in `route` (`/callback/google`) ([Audit log](/docs/audit-log)).
- `@better-auth/sso`'s sign-in routes start a session for Access: the `service` profile answers them `404`, and no
  longer logs an empty `ERROR` line for a refused route. New: a [Social and OIDC sign-in](/docs/create-access#social-and-oidc-sign-in)
  section on account linking, ID-token sign-ins and `/link-social`.
- New plugin: [Pi Network sign-in](/docs/pi-network), `@aventara/better-auth-pi`, for any Better Auth app, with or
  without Access. `npx --no-install avaccess skill pi` writes its agent skill.

## What changed in 1.0.0-rc.9

Released beside `@aventara/better-auth-kiosk` and `@aventara/better-auth-onboarding` `1.0.0-rc.9`, and tested with
`@aventara/core` `1.0.0-rc.22` and `better-auth` 1.7.29. It needs `@aventara/core` 1.0.0-rc.22 or later: move the
framework, Access, the kiosk and onboarding together, in one deploy, then generate each frontend's client again.
[Upgrading](/docs/upgrading) has the steps from every earlier release; the package's `CHANGELOG.md` lists everything.

- The `$access` verbs are Access's declarations: the framework names only `can` and `me`, and `access.client.verbs`
  declares every other verb as data ([The $access verbs](/docs/access-verbs)). The kiosk's verbs come from the kiosk
  plugin's own declarations.
- `signIn` works with Better Auth's `twoFactor()`: it resolves `{ twoFactorRedirect: true, twoFactorMethods }` for a
  user with a second factor. Check `"twoFactorRedirect" in answer` before reading `user`.
- `signOut` and `resetPassword` (and the kiosk's `lock`, `setPin` and `revokeDevice`) act only and resolve `undefined`.
- New: `access.confirmPassword({ password, headers })` checks a signed-in user's password on the server, under Access's
  rate limit and audit log. Access turns Better Auth's own `POST /verify-password` route off.
- Access's facts are version 2 and it reads the kiosk's facts version 3: Access 1.0.0-rc.9 and the kiosk 1.0.0-rc.9
  each refuse the other's 1.0.0-rc.8.

Since 1.0.0-rc.4, also: the request state is `{ me, device }` beside the kiosk plugin; `access.state` takes `readOnly`,
so a till's read-only framework calls do not keep its session from idling; `createAccess({ crossOrigin: true })` for
Better Auth on another origin than the API; a membership's role is read as a list; `twoFactor()` sign-ins are audited
at the second factor; and the kiosk gained a first run bound to the browser that started it, device recovery
(`recoverDevices`), `canRevokeDevice`, `pinStatus` and an `idleTimeout` read per request ([Kiosk mode](/docs/kiosk)).

## Where to start

- New to Access: [Why Access](/docs/why-access), then [Getting started](/docs/getting-started).
- Adding it to an app: [Installation](/docs/installation), then [Rules](/docs/rules).
- Looking something up: the [Reference index](/docs/reference-index).
