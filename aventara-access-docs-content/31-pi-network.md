---
title: Pi Network sign-in
description: "Sign Pioneers in with a Pi access token verified by Pi's Platform API, with or without Access, and in the Pi Browser: the @aventara/better-auth-pi plugin."
order: 31
section: guides
---

# Pi Network sign-in

Pi Network apps sign their users in with Pi: the page gets an access token from Pi's SDK, and the server asks Pi who
it belongs to. `piNetwork()` from `@aventara/better-auth-pi` does the server's part as a Better Auth plugin, which any
Better Auth app can use, with or without Access. Beside Access it goes in `betterAuth.plugins`; Access needs nothing
more to run beside it.

```sh
npm install --save-exact @aventara/better-auth-pi@rc
```

It runs on `better-auth` `~1.7.27`, the range Access runs on, and the `@better-auth/core` Better Auth brings (a peer
at the same range).

1. In the Pi Browser, the page calls `Pi.authenticate(["username"], …)`; on the open web, Pi's sign-in returns the
   token in the URL's fragment.
2. The page posts the token to `POST /sign-in/pi` (`authClient.signIn.pi({ accessToken })` with `piNetworkClient()`).
   The body is `{ "accessToken": "…" }` and nothing else: what Pi's SDK says about the user is never sent.
3. The plugin asks `GET https://api.minepi.com/v2/me` with the token, finds the Pioneer's user by their Pi `uid` (or
   makes one, named after their Pi username, with a placeholder email under `pi.placeholder.invalid`), and starts
   Better Auth's session. The Pi token is stored nowhere.

## With Access

```ts
// src/access.pi.ts
import { createAccess } from "@aventara/access/auth";
import { piNetwork } from "@aventara/better-auth-pi";
import { bearer } from "better-auth/plugins/bearer";
import { Pool } from "pg";
import { policies } from "./access.policies.js";

const claims = { role: "string", banned: "boolean" } as const;

export const access = createAccess({
	betterAuth: {
		database: new Pool({ connectionString: process.env.DATABASE_URL }),
		baseURL: "https://pi-app.example.com",
		user: {
			additionalFields: {
				role: { type: "string", required: false, input: false },
				banned: { type: "boolean", required: false, input: false },
			},
		},
		plugins: [
			piNetwork(),
			// The Pi Browser shows the app in a frame, where iOS sends no cookies: the
			// client keeps the session token the sign-in's answer carries instead.
			bearer({ requireSignature: true }),
		],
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
			verification: null,
			jwks: null,
		},
	},
});
```

The plugin adds no table. What Access does beside it:

- **A sign-in route.** `/sign-in/pi` starts a session by Access's rule for routes under `/sign-in/`: the `web` profile
  serves it, and the `service` profile answers it `404` before Pi is asked.
- **The audit log.** A Pi sign-in is a `sign-in` event; a refused one is a `sign-in-failed` event on the route
  `/sign-in/pi`, the plugin's code its `reason`, with no `target` ([The audit log](/docs/audit-log)).
- **A signed bearer token.** The `set-auth-token` value of the sign-in's answer, sent as `Authorization: Bearer`, is a
  request credential Access reads. In the Pi Browser on iOS a page navigation and a Server Action carry neither the
  cookie nor the token, so `ctx.$state.me` is `null` in what the server renders: load signed-in data from the browser,
  with the token on each request.
- **No password.** A Pioneer has none, so `access.client.confirmPassword` always fails for them (`400
  INVALID_PASSWORD`, counted toward their lockout): ask a Pioneer to sign in with Pi again instead. A
  password reset cannot add one: the plugin refuses a placeholder address on every route but its own
  (`400 PI_PLACEHOLDER_EMAIL`), `/request-password-reset` included.
- **The kiosk and onboarding plugins.** A Pioneer's email is never verified, so `requireEmailVerification` keeps them
  from the kiosk's PIN switch and approvals, and onboarding's `verifiedEmailStep()` holds them for good. Onboarding
  does not know `/sign-in/pi` yet: do not hold Pioneers with an onboarding step.

## Linking Pi to a signed-in user

`POST /link/pi` (`authClient.link.pi({ accessToken })`) adds a Pioneer to the user who is signed in, on a session
read from the database (never Better Auth's cookie cache) and made in the last ten minutes (or within Better Auth's
`session.freshAge`, when that is shorter; `403 SESSION_NOT_FRESH` otherwise, `401` without a session), and never in
an admin's impersonation of the user (`403`). It runs a sign-in's checks and changes no name, email or session; a Pioneer who is another user's, or a
second one, is `409 PI_ACCOUNT_CONFLICT`. `/link/pi` starts no session, so Access's profiles do not hide it and its
audit log records nothing for it. Better Auth's `POST /unlink-account` takes the link away and keeps a user's last
account.

## The client

```ts
// src/pi.auth-client.ts
import { piNetworkClient } from "@aventara/better-auth-pi/client";
import { createAuthClient } from "better-auth/client";

const TOKEN_KEY = "app.session-token";

export const piAuthClient = createAuthClient({
	baseURL: "https://pi-app.example.com/api/auth",
	plugins: [piNetworkClient()],
	fetchOptions: {
		auth: { type: "Bearer", token: () => localStorage.getItem(TOKEN_KEY) ?? "" },
		onSuccess: ({ response }) => {
			const token = response.headers.get("set-auth-token");
			if (token !== null) {
				localStorage.setItem(TOKEN_KEY, token);
			}
		},
	},
});
```

## Options and codes

`piNetwork()` takes `apiURL` (Pi's Platform API, `"https://api.minepi.com/v2"` by default; it exists for a stand-in
Pi in tests) and `timeoutMs` (how long to wait for Pi, 5000 by default). The plugin's id is `pi-network`
(`PI_NETWORK_PLUGIN_ID`), its type `PiNetworkPlugin`, its options' type `PiNetworkOptions`, and an options error is a
`PiNetworkOptionsError`. Its route's rate limit is ten sign-ins a minute per address.

| Code | Status | When |
|---|---|---|
| `PI_REQUEST_INVALID` | 400 | The body is not `{ "accessToken": "…" }` alone |
| `PI_TOKEN_INVALID` | 401 | Pi refused the token |
| `PI_TOKEN_EXPIRED` | 401 | The token's `valid_until` has passed |
| `PI_SCOPE_MISSING` | 401 | The token does not carry the `username` scope |
| `PI_UNAVAILABLE` | 503 or 502 | Pi out of reach, redirected or too slow (503), or an error status from Pi (502) |
| `PI_RESPONSE_INVALID` | 502 | Pi's answer is not the user it documents |
| `PI_PLACEHOLDER_EMAIL` | 400 | An address under `pi.placeholder.invalid` given to any other route, or to a user by any other write |
| `PI_ACCOUNT_CONFLICT` | 409 | A link of another user's Pioneer or of a second one, or a link that raced another sign-in of the same Pioneer, each with a message of its own; or the database's rows for this Pioneer need repair (the code's own message) |
| `PI_OPTIONS_INVALID` | thrown | `piNetwork()`'s options, or a Better Auth older than `~1.7.27` |

The package README has the whole reference: the client in the Pi Browser and on the open web, how a sign-in works, the
placeholder email, and the security notes (among them the token's audience, which Pi does not document).
