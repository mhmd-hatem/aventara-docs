---
title: Kiosk mode
description: "Shared tills with the kiosk plugin: a first run, enrolling, device enrollment codes, switching by PIN, locking, approvals, revoking and recovering devices, native tills, LAN without TLS and Expo apps."
order: 13
section: guides
---

# Kiosk mode

Kiosk mode is staff switching by PIN on shared devices, such as the tills of a shop. It is a Better Auth plugin of its
own, `kiosk()` from `@aventara/better-auth-kiosk`, which any Better Auth app can use. Beside Access it goes in
`betterAuth.plugins`, on the `web` profile, and Access reads what it needs of it: the kiosk's verbs reach the
framework's `$access`, a session bound to a device gets no token from Access, and the kiosk's events go to the audit
log.

```sh
npm install --save-exact @aventara/better-auth-kiosk@rc
```

1. A manager enrolls a device once.
2. After that, anyone with a PIN switches the device to themselves with their user id and PIN.
3. The session that opens is bound to that device, and locks when idle.

```ts
// src/access.kiosk.ts
import { createAccess } from "@aventara/access/auth";
import { kiosk } from "@aventara/better-auth-kiosk";
import { Pool } from "pg";
import { policies } from "./access.policies.js";

const claims = { role: "string", banned: "boolean" } as const;

export const access = createAccess({
	betterAuth: {
		database: new Pool({ connectionString: process.env.DATABASE_URL }),
		baseURL: "https://kiosk.example.com",
		// Staff accounts are made by a manager; nobody signs up at a till.
		emailAndPassword: { enabled: true, disableSignUp: true },
		user: {
			additionalFields: {
				role: { type: "string", required: false, input: false },
				banned: { type: "boolean", required: false, input: false },
			},
		},
		plugins: [
			kiosk({
				// Who may enroll, list and revoke devices: asked with the user and session of a
				// fresh full-credential session, as Better Auth's rows.
				canEnrollDevice: ({ user }) => user.role === "admin",
				// A session on a till locks after 5 minutes without a write.
				idleTimeout: 300,
				// Who may approve what on a till, for the cashier's session there.
				canApprove: ({ approver, action }) =>
					approver.role === "admin" && action === "refund",
			}),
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
		// The rules grant on `User`, Better Auth's `user` table: `users: true` opens it,
		// and `session` and `account` read only (an admin's `read "*"` reads them),
		// their secret columns sealed.
		users: true,
		// Off Prisma's adapter, every table Better Auth is built with is named: the
		// kiosk's five among them.
		authTables: {
			user: "User",
			session: "Session",
			account: "Account",
			verification: null,
			jwks: null,
			kioskDevice: null,
			kioskPin: null,
			kioskLockout: null,
			kioskRetiredSecret: null,
			kioskDeviceEnrollmentCode: null,
		},
	},
});
```

Adding the kiosk adds tables and session columns. Right after you add it, and before the server starts, regenerate
Better Auth's schema, push it and rebuild the Aventara model, in this order:

```sh
npx auth@~1.7.27 generate --config src/access.ts --yes   # the file that exports your createAccess instance
npx prisma db push
npm run aventara:prepare
```

On a database Better Auth migrates itself, `npx auth@~1.7.27 migrate --config src/access.ts --yes` replaces the first
two ([Tables and codes](#tables-and-codes)).

Before your server listens, start Better Auth with `await access.api.ok()`: the kiosk checks Better Auth's options
then, and a refusal rejects it, so the server never serves a till it cannot protect ([below](#what-the-kiosk-refuses)).
`serve()` and `avaccess serve` do this themselves.

| Option | Takes | Default |
|---|---|---|
| `canEnrollDevice` | `({ user, session, action, device, request }) => boolean`, or a promise of it: who may enroll, list, revoke or recover devices and issue, list or revoke device enrollment codes, asked with Better Auth's user and session rows of a fresh session opened with full credentials, and again for a code's issuer when a device redeems it (`session` is `undefined` then). `action` names the call (`"revoke-device"`, `"recover-device"`, ...), `device` the device a revoke or a recovery names, `request` the request as Better Auth received it (`undefined` for your server's own call). Anything but `true` refuses. | required |
| `canRevokeDevice` | `({ user, session, action, device, request }) => boolean`, or a promise of it: whether a call may revoke that device, or recover it ([below](#who-may-revoke-which-device)). Anything but `true` refuses; a hook that throws answers `500` and changes nothing. | none: every call `canEnrollDevice` passes may revoke |
| `recoverDevices` | `true` turns `POST /kiosk/recover-device` on ([below](#recovering-a-till-revoked-for-a-reused-credential)) | `false`: the route answers `404 KIOSK_FEATURE_OFF`, from any session |
| `idleTimeout` | Seconds without a request that may change something (any method but GET, HEAD or OPTIONS; through the framework under Aventara Access, a call the framework says only reads is never one, whatever its method) after which a session on the device locks: whole seconds from 60 to 3600, or a function `({ user, session }) => seconds` read on every request (one that answers outside 60 to 3600 refuses that request with `500 KIOSK_OPTIONS_INVALID` and ends no session, and so does every request from that till until its answer changes: lock, sign-out and the next PIN switch included) | 300 |
| `insecureLan` | The private IPv4 ranges of a till network without TLS ([below](#a-till-network-without-tls)) | none |
| `pinHasher` | `{ hash, verify, needsRehash? }`: how PINs are hashed, after they are keyed with a key derived from Better Auth's secret ([below](#pins)) | Better Auth's password hasher: under `createAccess`, argon2id at the `passwords` profile |
| `schema` | Better Auth's plugin schema override: other table or column names ([below](#tables-and-codes)) | none |
| `deviceEnrollmentCode` | `{ lifetime?, batch? }`: how long a device enrollment code is good (whole seconds from 60 to 900) and how many one call issues (1 to 10); `false` turns the code routes off ([below](#enrolling-a-device-with-a-code)) | `{ lifetime: 300, batch: 1 }` |
| `canApprove` | `({ approver, requester, session, action, subject, device }) => boolean`, or a promise of it: who may approve what on a till ([below](#supervisor-approval)), asked with Better Auth's user rows of the approver and of the user whose session asks. Anything but `true` refuses. | none: `/kiosk/approve` answers `404` |
| `approval` | `{ lifetime? }`: how long an approval may be consumed, whole seconds from 10 to 300 | `{ lifetime: 60 }` |
| `bootstrap` | `{ lifetime? }`: how long the browser that started a first run may finish it ([below](#a-first-run-on-a-till)), whole seconds from 60 to 3600; `false` turns the bootstrap calls off (`404`) | `{ lifetime: 900 }` |

`canEnrollDevice`, `canRevokeDevice` and `canApprove` are the kiosk's own and get Better Auth's rows, never Access's principal: the kiosk
works without Access, where there is no `me`. When the role lives in a table of yours (an employee's role, beside Better
Auth's user), make the callback async and look it up by the user's id, as `principal` does:

```ts
// src/access.kiosk-staff.ts
import { kiosk } from "@aventara/better-auth-kiosk";

/** A user's role on the shop floor, from your own tables, by Better Auth's user id. */
type ShopRoleOf = (userId: string) => Promise<string | undefined>;

/** Managers enroll tills; supervisors and managers approve a refund. */
export const tills = (shopRoleOf: ShopRoleOf) =>
	kiosk({
		canEnrollDevice: async ({ user }) =>
			(await shopRoleOf(user.id)) === "manager",
		canApprove: async ({ approver, action }) =>
			action === "refund" &&
			["manager", "supervisor"].includes((await shopRoleOf(approver.id)) ?? ""),
	});
```

No answer is cached: `canEnrollDevice` is asked on every enroll, list, revoke or recovery of devices, every issue, list
or revoke of device enrollment codes, and once more for the issuer when a device redeems a code; `canRevokeDevice` on
every call that would revoke a device; `canApprove` on every approval whose PIN matched. A role you change is seen on
the next call.

A value `kiosk()` cannot run with is refused when it is called, with `KIOSK_OPTIONS_INVALID` (on the error's `code`).
`createAccess` refuses the kiosk under the `service` profile (`ACCESS_OPTIONS_INVALID`): a service hands no caller a
session, and a kiosk is made of them. `profile: { kind: "kiosk" }` is gone: it is refused with a sentence that names
the plugin.

## What the kiosk refuses

Each of these is a way around the device binding, so the kiosk refuses it with `KIOSK_OPTIONS_INVALID` when Better
Auth builds its context: the first request, or `await access.api.ok()` before your server listens (`createAccess` itself builds nothing;
`serve()` and `avaccess serve` start Better Auth before they listen, and refuse to start). Until then every request to
Better Auth fails, and the refusal is logged once, through Better Auth's logger as you configured it (`logger.disabled`
silences it):

| Refused | Why |
|---|---|
| Better Auth's memory adapter (`memoryAdapter`, or no `database`, which Better Auth runs on it) | It enforces no unique index, and the PIN limits and single-use credentials rest on the kiosk tables' unique columns ([Tables and codes](#tables-and-codes)) |
| Better Auth's cookie cache (`session.cookieCache`) | A locked or revoked session must end at once; the cookie would keep answering it |
| `@aventara/access` whose facts (`plugin.$access`) the kiosk does not read: it reads version 2 (Access 1.0.0-rc.9); Access 1.0.0-rc.8 publishes version 1, and 1.0.0-rc.7 and earlier none | The two are released together; one moved alone would run half a fix. Install the matching releases |
| `secondaryStorage` without `session.storeSessionInDatabase: true` (`null` is no secondary storage, as Better Auth reads it) | The kiosk finds a device's sessions in the database to end them |
| `secondaryStorage` without `verification.storeInDatabase: true`, while the bootstrap is on | The bootstrap, and the mark every enrollment writes, live in the verification table, which Better Auth then keeps out of the database. Set it, or `bootstrap: false` |
| `secondaryStorage` without `verification.storeInDatabase: true`, with `recoverDevices: true` | The devices recovery may bring back are remembered in the verification table, which Better Auth then keeps out of the database. Set it, or turn recovery off |
| `bearer()` without `requireSignature: true`, or listed after `kiosk()` | Unsigned, it takes the raw session token Better Auth stores and lists as a credential; listed after, its `set-auth-token` would be set after the kiosk's last word on an `auth.api` call. Signed and listed before, it is a native till's session transport ([A till that is a native app](#a-till-that-is-a-native-app-headers)). A plugin under another id that sets `set-auth-token` (a renamed `bearer()`) has it stripped from every answer, unless `bearer()` itself is installed and the answer is a native till's header call that sets the same session cookie |
| `multiSession()` | The browser would keep the session before a switch and switch back to it |
| `twoFactor()` listed after `kiosk()` | A full sign-in clears the user's failed PINs once its session still stands after the hooks listed before the kiosk's; two-factor's, run later, would end the password step's session after that, so a password without the second factor would lift a PIN lockout. List it before |
| Better Auth's own `jwt()` without `disableSettingJwtHeader: true`, where the kiosk runs without Access | It would hand page code a bound session's JWT on every `/get-session`. `GET /token` refuses a bound session |
| `oneTimeToken({ setOttHeaderOnNewSession: true })` | It would hand page code a one-time token of every new session, a bound one's included |
| `deviceAuthorization()`, and the OAuth provider's `oauthDeviceAuthorization()` | The device flow hands the device that showed a code a session of its own. Run it on another Better Auth instance |
| `@better-auth/electron`, by its id or by its exchange's paths (any plugin serving `/electron/transfer-user` or `/electron/token`) | It turns a session, or a sign-in on the device, into a one-time code that opens a session wherever it is redeemed. Served under another id at other paths, its code is refused on any request from an enrolled device, and its cookies, known by what they hold whatever their names, are expired on every answer to one |
| `advanced.database.generateId: "serial"` (`createAccess` refuses it too) | Better Auth's single-use checks are off under numeric ids, and several spellings name one user |
| `advanced.database.generateId: false`, or the earlier `advanced.generateId: false` (`createAccess` refuses them too) | The database would make the ids, which the kiosk does not support. A `generateId` function is not checked |
| `advanced.disableOriginCheck` and `advanced.disableCSRFCheck`; the same checks off in Better Auth's context (another plugin's `init`), but `@better-auth/sso`'s SAML paths; Better Auth's test mode (`TEST` set outside NODE_ENV=test); a trusted origin whose host is a wildcard alone (`"*"`, `"http://*"`) (`createAccess` refuses them too) | A page on any site could post a PIN switch or a device's request on the till's cookies. List the app's other origins in `trustedOrigins` instead; a wildcard there is warned of outside `NODE_ENV=production` ([Trusted origins and wildcards](/docs/hosts#trusted-origins-and-wildcards)). Under NODE_ENV=test, Better Auth's default stands |
| `advanced.crossSubDomainCookies`, and `SameSite=None` on any cookie | The credential and the sessions would reach other hosts, or come from other sites |
| A plain http: base URL, except on a loopback host or on an address `insecureLan` lists; a dynamic `baseURL` without `protocol: "https"`, unless every allowed host is a loopback host | The credential, the sessions and the PINs would cross an open network in the clear |
| Another plugin with an endpoint under `/kiosk/`, an endpoint marked for PIN sessions at a path another endpoint (Better Auth's own included) also has, a kiosk table named as one of the app's tables, or two fields in one column | It would answer for a PIN switch, open another endpoint to PIN sessions, or mix rows and columns |
| With `canApprove`: the onboarding plugin with facts of a version the kiosk does not read, or two plugins with its id | An approval asks it whether the approver has finished onboarding |

A plugin's `init` can add options after the kiosk has read them, so the kiosk checks the options once more before it
answers its first request. A refusal found then answers every request with `500 KIOSK_OPTIONS_INVALID` and the same
sentence. `await access.api.ok()` is such a first request, and `serve()` and `avaccess serve` make it before they
listen, so they refuse to start the same way.

## The verbs and routes

The routes sit under Better Auth's base path. The plugin declares five of them as `$access` verbs in its facts
(`plugin.$kiosk.verbs`, facts version 3): for each, the endpoint it runs, its method, the JSON Schemas of its arguments
and result, whether its answer hands a till new credentials (`handsCredentials`), and, for `lock` alone,
`rateLimitExempt`. Access reads them when it finds the plugin in `betterAuth.plugins`, checks them, and publishes them
in `access.client.verbs` after its own, so the framework's `$access` offers them. Better Auth's client calls the same
routes through `kioskClient()` from `@aventara/better-auth-kiosk/client` (`authClient.kiosk.switchUser`).

| Verb | Route | Arguments | Result | Who |
|---|---|---|---|---|
| `enrollDevice` | `POST /kiosk/enroll-device` | `name` | `device: { id, name }` | A fresh full-credential session `canEnrollDevice` allows |
| `revokeDevice` | `POST /kiosk/revoke-device` | `deviceId` | none: it resolves nothing | The same |
| `setPin` | `POST /kiosk/set-pin` | `pin` | none: it resolves nothing | A fresh full-credential session, for its own user |
| `switchUser` | `POST /kiosk/switch-user` | `userId`, `pin` | `user: { id }` | An enrolled device |
| `lock` | `POST /kiosk/lock` | none | none: it resolves nothing | An enrolled device |

The route itself still answers Better Auth's body (`{ success: true }`); the `$access` verb resolves `undefined`, since
the plugin declares no result for it. Access's server calls of the verbs with arguments are under its rate limit; a
`call` of `lock` is not, and is sent no body and only the session, device, origin and fetch-metadata headers.

`GET /kiosk/list-devices` answers a manager with `devices: [{ id, name, enrolledBy, enrolledAt, lastSwitchAt? }]`,
never a credential. `POST /kiosk/change-pin` (`userId`, `pin`, `newPin`) replaces a PIN on an enrolled device
([below](#pins)), and `POST /kiosk/approve` (`userId`, `pin`, `action`, `subject?`) answers a supervisor's approval
([below](#supervisor-approval)). `POST /kiosk/recover-device` (`deviceId`) enrolls a till theft detection revoked anew
under its id ([below](#recovering-a-till-revoked-for-a-reused-credential)), and `GET /kiosk/get-device` answers the
device the request comes from, `device: { id, name }` or `null`, with no session needed. They are routes only: call
them from the device, or through `kioskClient()` (`authClient.kiosk.changePin`, `authClient.kiosk.approve`,
`authClient.kiosk.recoverDevice`, `authClient.kiosk.getDevice`).

Call the verbs' routes from the device, or their `call` from your server. A `call` of `switchUser`, `lock` or
`enrollDevice` sets the session cookie and the device's credential through your cookie plugin (`nextCookies()` in a
Server Action). Without one, the browser keeps the credential the switch replaced, and the device's next switch is
refused as a copy: call the route from the device instead. A till that is a native app
([below](#a-till-that-is-a-native-app-headers)) always calls the routes itself: a `call` of a verb the plugin declares
`handsCredentials` (`switchUser`, `enrollDevice`) with its headers (`Authorization` or `kiosk-device`) is refused `400`
before it runs, since its answer would hand the till new credentials in headers that a server's `call` does not pass
on.

Without the plugin there is no PIN route: each answers `404`.

## Your server's own calls

No route opens these:

```ts
// src/kiosk.admin.ts
import { kioskOf } from "@aventara/better-auth-kiosk";
import { access } from "./access.kiosk.js";

/** The kiosk's operator API, over the instance `createAccess` built. */
const kiosk = kioskOf(access);

/** The enrolled tills, for a manager's screen your app guards. */
export const tills = () => kiosk.listDevices();

/** Takes a till out of service, ending every session on it. */
export const retireTill = (deviceId: string) => kiosk.revokeDevice(deviceId);

/** The enrolled device a request comes from (a kitchen screen with no user, say), or `null`. */
export const screenOf = (headers: Headers) => kiosk.deviceOf({ headers });

/** Gives a member of staff with no password a PIN, which they replace at the till before it opens a session. */
export const givePin = (userId: string, pin: string) => kiosk.setUserPin(userId, pin);

/** A device enrollment code for a tablet to be named `name`, issued for a manager `canEnrollDevice` allows. */
export const codeFor = (managerId: string, name: string) =>
	kiosk.issueDeviceEnrollmentCode({ issuedBy: managerId, name });
```

| Call | Does |
|---|---|
| `kioskOf(auth).listDevices()` | The enrolled devices, as `GET /kiosk/list-devices` answers them (dates as `Date`) |
| `kioskOf(auth).revokeDevice(deviceId)` | Revokes a device, ending every session on it, or voids the recovery of one revoked for `token-reuse`; `false` when there is neither. `canRevokeDevice` is not asked. Pass the id as the kiosk gave it: a recovery is found by its id as written |
| `kioskOf(auth).deviceOf({ headers })` | The enrolled device whose current credential the request's headers bring, read as the routes read it, with no session needed; `null` for none, and for a device cookie on a request from a site Better Auth does not trust ([below](#which-device-sent-a-request)) |
| `kioskOf(auth).setUserPin(userId, pin)` | Sets anyone's PIN, for staff who have no password, marked to be changed before it opens a session; `PIN_TOO_WEAK` or `USER_NOT_FOUND` when it cannot |
| `kioskOf(auth).pinStatus([userId, …])` | Reads, for up to 500 users, whether each has a PIN: `[{ userId, hasPin, mustChange, updatedAt }]` in the order given (`updatedAt` is `null` with no PIN); never the hash |
| `kioskOf(auth).issueDeviceEnrollmentCode({ issuedBy, name, count? })` | Issues `codes: [{ id, code, name, expiresAt }]` for a manager; `KIOSK_ENROLL_REFUSED` when `canEnrollDevice` does not pass for `issuedBy` |
| `kioskOf(auth).listDeviceEnrollmentCodes()`, `revokeDeviceEnrollmentCode(codeId)` | The codes not redeemed yet (never a code itself); revoking answers `false` when there is no such code |
| `kioskOf(auth).consumeApproval({ headers, approvalId, action, subject? })` | Consumes a supervisor's approval once ([below](#supervisor-approval)): `{ approverId, requesterId, deviceId }`, or `KIOSK_APPROVAL_INVALID` |
| `kioskOf(auth).startBootstrap({ headers, userId })`, `checkBootstrap({ headers })`, `setBootstrapPin({ headers, pin })`, `finishBootstrap({ headers, name })` | A first run on a till, bound to the browser that started it ([below](#a-first-run-on-a-till)) |

`kioskOf` takes the instance `createAccess` built, or a Better Auth instance with `kiosk()` in its plugins.

## Enrolling, switching and locking

- **A fresh full-credential session** is one opened with a password (or any sign-in but a PIN) within Better Auth's
  `session.freshAge`, one day by default. An API key of the user counts too, under `enableSessionForAPIKeys`: a key
  acts as its owner everywhere. A PIN session never enrolls, lists, revokes or sets a PIN, and neither does a session
  an admin impersonates (Better Auth's `admin()`, `403 KIOSK_FULL_CREDENTIAL_REQUIRED`), which proves nothing of the
  user.
- **Enrolling** gives the device its credential: 32 random bytes in an HTTP-only cookie, kept 400 days, always
  `SameSite=Lax`. On an https base URL it is `__Host-better-auth.kiosk_device`. Enrolling ends the session that
  enrolled it, so the device starts locked. Enrolling a device again revokes the old enrollment first. One browser profile is one device: the credential is a cookie, so a second window of the same profile shares it, and enrolling there replaces the first enrollment (use a separate browser profile for a second till).
- **A switch** checks the device's credential, then the PIN. A right one ends every session on the device, and opens a
  new one for the user named, with that user's own claims. The device's credential is replaced in the same answer, so a
  copy of the old one is spent. The audit log records a `kiosk-switch`.
- **An admin's impersonation.** A switch, a lock, an enrollment, a redeemed enrollment code, and the end of an
  impersonated session on a till (idle, or brought without the device's credential) also end the session Better
  Auth's admin plugin keeps in its impersonation cookie (`admin_session`: the admin's own, its token readable on
  the till) and expire the cookie, at the path the admin plugin set it with. An admin impersonating on a browser of
  their own is not touched.
- **Lock** ends the same sessions and keeps the device enrolled. A session idle for `idleTimeout` is ended on its next
  request, as if locked. Only a request that may change something counts as use: a page left open that keeps reading,
  such as Better Auth's client polling `/get-session` or a screen polling finds, does not keep the session alive. On
  Better Auth's routes, any method but GET, HEAD or OPTIONS is use. Through the framework, a call the framework says
  only reads (a find, `find.count` included, a `POST /_all` of finds alone, or `POST /_access/can`; the host passes
  it to `access.state` as `readOnly: true`) is never use, whatever its method; a write, a `POST /_all` holding any
  write, a transaction and a call the framework does not place are. A caller cannot make its own request a read. A
  read in a Next.js Server Component or Server Action counts as use: Next's host passes no `readOnly` there, so poll
  from the client through the route for a screen that must still lock. With a framework release that does not pass
  `readOnly` (1.0.0-rc.18 and older), a find without a cache stage (a `POST`) counts as use: give the Resources a till
  polls a cache stage (`cache({ for: "user", maxAge: 0 })`) so their finds go as `GET`.
- **Revoking** a device ends every session on it at once. Nothing is pushed to the till: it learns on its next
  request, which finds no session, and its next switch is refused `KIOSK_DEVICE_NOT_ENROLLED`. A locked till asks
  `GET /kiosk/get-device` whether it is still enrolled: `null` once it is revoked. It needs no session and counts as
  no use.

### Who may revoke which device

`canEnrollDevice` says who manages devices at all; it is told the call (`action`), the device a revoke names
(`device`), and the request. `canRevokeDevice({ user, session, action, device, request })` says which device a call may
revoke. It is asked after `canEnrollDevice` passed, on `POST /kiosk/revoke-device`, on `POST /kiosk/recover-device`
(with the revoked device: the recovering browser takes its identity), and wherever enrolling a browser replaces the
device it already is (a password enrollment, a redeemed code, where `user` is the code's issuer and `session` is
`undefined`, or a recovery). Key it on `device.id`, never on `device.name`: a manager names devices, and two can share
a name. Anything but `true` refuses with `KIOSK_ENROLL_REFUSED` and leaves the device
as it is; a hook that throws answers `500` and changes nothing.

A password session opened on an enrolled device is bound to it (`session.kioskDeviceId`), so "the Master till is
revoked only from the Master, and recovered only on it" reads:

```ts
// src/access.kiosk-master.ts
import { kiosk } from "@aventara/better-auth-kiosk";

/**
 * The Master till's device id, as your app keeps it: `undefined` only when there is no Master.
 * A lookup that fails throws (the hook then answers 500 and changes nothing).
 */
type MasterOf = () => Promise<string | undefined>;

/**
 * Whether a request comes from the Master machine: a client certificate your server or your own
 * proxy verified (mTLS), never a header the client sets. Without such a check, `async () => false`.
 */
type FromMasterMachine = (request: Request | undefined) => Promise<boolean>;

/**
 * Managers enroll tills; the Master is revoked only from a session on the Master itself, and
 * recovered only on the Master machine.
 */
export const tills = (masterOf: MasterOf, fromMasterMachine: FromMasterMachine) =>
	kiosk({
		canEnrollDevice: ({ user }) => user.role === "manager",
		canRevokeDevice: async ({ action, session, device, request }) =>
			device.id !== (await masterOf()) ||
			(action === "recover" ? await fromMasterMachine(request) : session?.kioskDeviceId === device.id),
	});
```

Your server's `kioskOf(auth).revokeDevice` is never refused, and neither is the revocation a replaced credential brings.
A header on `request` is what the client sent unless your own proxy writes it: decide on the session's device, never on
a header a till could set.

`action` is `"recover"` on `POST /kiosk/recover-device` (with `recoverDevices: true`; off by default) and `"revoke"` on every other call. The manager's recovering session is not bound to the revoked device, and recovery hands the device's identity to whichever browser asks (anyone who once held a copy of the Master's credential can cause the `token-reuse` revocation), so the hook above recovers the Master only when `fromMasterMachine` says the request comes from the Master machine. Write it on a client certificate the Master machine presents and your server or your own proxy verifies (mTLS). An address check (the Master's fixed LAN IP, as your proxy sees it) is only as strong as the LAN: an insider who once copied the Master's cookie can replay it to cause the `token-reuse` revocation, then take the Master's address (a static IP, ARP spoofing) while the Master is off, and recover it. Never a header the client sets: whoever passes becomes the Master. An app without such a check passes `async () => false`: recovering the Master stays refused (`403 KIOSK_ENROLL_REFUSED`); after a `token-reuse` revocation of the Master, enroll the Master machine anew on that machine, move the Master role to the new id through your app's own owner-only step (as you named the Master first), and call `kioskOf(auth).revokeDevice` with the old device id to remove the leftover recovery record. Other tills recover as before.

Beside Access, a framework rule can read the same fact from the request state: `ctx.$state.device?.id === master`
with `ctx.$state.me` set is a session signed in on the Master, never an identity from elsewhere sent with a copy of the
Master's credential ([Which device sent a request](#which-device-sent-a-request)).

`masterOf()` answers `undefined` only when your app has no Master: a lookup that fails must throw (a hook that throws answers `500` and changes nothing, so it fails closed). Map a missing row deliberately: a `findUnique` answers `null`, and a hook that compares against `null` or `undefined` lets every device, the Master included, be revoked from anywhere and recovered.

### Recovering a till revoked for a reused credential

Every switch replaces the device's credential in its answer, and a credential the device replaced, brought back after
30 seconds, revokes the device (`kiosk-device` `token-reuse`). A browser till that loses the switch's answer (a power
cut before the browser wrote its cookie store to disk; Chromium writes it every 30 seconds) comes back with that
credential and is revoked, as a thief's copy would be: nothing on the server tells the two apart, and the kiosk never
lets either pass.

With `kiosk({ recoverDevices: true })` (off by default: the route answers `404 KIOSK_FEATURE_OFF` from any session, a till's own PIN session too, and nothing is remembered), a manager
recovers the till in one step instead of enrolling a new device: they sign in with their password on the till, and it calls `POST /kiosk/recover-device` with the device's id (`authClient.kiosk.recoverDevice({ deviceId })`).
The till is enrolled anew under the same id and name with a new credential, the manager's session ends as after an
enrollment, and the audit log records `kiosk-device` `recovered` with the manager. Whatever your app keeps against the
device id still holds.

- Recovery hands the device's identity to the browser that recovers it: its id, and whatever your app keeps against
  it (the Master's role, `ctx.$state.device.id`). Anyone who once held a copy of the device's credential can bring it
  back after a switch and cause the `token-reuse` revocation. So recovery asks `canEnrollDevice` (`action:
  "recover-device"`) and `canRevokeDevice` with the revoked device: refuse there whatever your app would not let revoke
  that device (`canRevokeDevice` gets `action: "recover"`). The Master pattern above refuses the Master's recovery unless your server-verified `fromMasterMachine` says the request comes from the Master machine ([above](#who-may-revoke-which-device)).
- Only a device revoked for `token-reuse` in the last 30 days is recovered, and once. A device a manager revoked, one
  recovered already, or one whose id a manager revoked after the `token-reuse` revocation (route or
  `kioskOf(auth).revokeDevice`: that voids the recovery), answers `404 KIOSK_DEVICE_NOT_FOUND`: enroll it anew.
- Every credential of the revoked enrollment stays dead, a thief's copy included. The recovered till's next replaced
  credential revokes it again.
- Turning `recoverDevices` off forgets nothing remembered while it was on: such a device stays remembered for the rest
  of its 30 days and is recovered if the option is turned on again inside them (`canRevokeDevice` is still asked). To
  forget one, revoke its id with `kioskOf(auth).revokeDevice(id)`.
- A manager's revocation (`POST /kiosk/revoke-device`, `kioskOf(auth).revokeDevice(id)`) leaves the device not enrolled and not recoverable, whatever theft detection or a recovery of the same device does at the same moment. It answers `200` (`true`) whenever the id names the device or a revoked device the kiosk remembers, in any state: theft detection caught between removing the device and remembering it included. `404 KIOSK_DEVICE_NOT_FOUND` (`false`) means nothing under the id was left to revoke. Only a server that stops in the middle of a recovery can leave the device listed, with a credential no browser holds: revoke it again. A recovery that finds the record already voided changes nothing on the recovering browser. A server that stops, or a database that fails and keeps the record from being given back, after a recovery took the record and before it wrote the device leaves the record taken until its 30 days end or a manager revokes the id: the till is still listed as recoverable, `recover-device` answers `404`, and the till is enrolled anew (it fails safe). Two theft detections of one device at once remember it once, and a theft detection never revokes the device a recovery enrolled after it. Pass the id as the kiosk gave it (from `listDevices`, an event or an enrollment's answer): once theft detection removed the device, an id written another way (a uuid in capitals) finds nothing remembered, and the call answers `false`.

### Which device sent a request

A screen with no user (a kitchen display) is an enrolled device with no session. `kioskOf(auth).deviceOf({ headers })`
answers the enrolled device whose current credential the request brings: the device cookie, or a native till's
`kiosk-device` header beside signed `bearer()`, under the routes' own rules. It answers `null` for none, for a cookie
beside the header, for the credential the last switch replaced within its 30 seconds, and for a device cookie on a
request whose `Origin` Better Auth does not trust (or, with no `Origin`, whose `Sec-Fetch-Site` is not `same-origin` or
`none`). A credential the device replaced revokes it, as on every route. Beside Access, the request state carries the
same device as `device` ([With Access](#with-access)).

`me` beside `device` means this user's session on this till. Access hands the plugin the caller it verified for the
request (`$kiosk.deviceOf(headers, context, caller)`), and the plugin holds it to the rule its own routes hold a request
to: a session is kept beside a device's credential only when it is bound to that device, the credential is the
device's current one, and the session is not idle. Any other identity sent with a till's credential is nobody there
(`me: null`): a session opened elsewhere (as a cookie or a signed bearer), a `jwt()` token, an OAuth access token
(an agent's, or one addressed to the service), an API key's session. The state, Access's `GET /me` and the `me` verb
answer alike. `device` is set only when the credential is the device's current one and, for a cookie, comes from a site Better Auth trusts (`null` for a retired credential, a cross-site cookie, or a cookie beside the `kiosk-device` header). A session caller is ended, as Better Auth's own `/get-session` ends it (`kiosk-lock`
`device-mismatch` in the audit log); a token or an API key's session is dropped with nothing ended. So a rule may key on `me` beside `device`, for example "a manager
signed in on the Master".

The credential is a bearer secret: only a switch replaces it. A copy of the cookie (a saved browser state loaded into a
second browser) is the same device until the next switch, and on a screen nobody switches, until the device is revoked.
Decide what a device alone may do in your server code, only what that screen needs, keyed on `device.id`: Access
grants go to people (principals) only, so no Access rule decides for a device with no user, and an `anyone` grant
would open the rows to every anonymous caller. Never read a device id from a request's body or a header of your own.

## Enrolling a device with a code

A tablet can be enrolled without a manager's password typed on it, as a POS enrolls a till from a QR:

1. On the manager's own screen, a fresh full-credential session that `canEnrollDevice` allows calls
   `POST /kiosk/issue-device-enrollment-code` with the device's `name` (`authClient.kiosk.issueDeviceEnrollmentCode`),
   or your server calls `kioskOf(access).issueDeviceEnrollmentCode`. The answer holds the code, `avk_enroll_` and 256
   random bits, once; only its SHA-256 is stored.
2. The app shows the code with what else the tablet needs, such as the server's address, as a QR. What the QR holds is
   the app's choice.
3. The tablet calls `POST /kiosk/redeem-device-enrollment-code` with the code (`authClient.kiosk.redeemDeviceEnrollmentCode`).
   It is enrolled under the code's issuer, named as the code was, and locked: no session opens, no token is answered,
   and any session the request carried ends. A `trust_device` cookie and an OAuth popup marker the browser held are
   expired, and a device enrolled already is revoked first.
4. Staff switch on it by PIN.

| Route | Body | Answers | Who |
|---|---|---|---|
| `POST /kiosk/issue-device-enrollment-code` | `name`, `count?` | `codes: [{ id, code, name, expiresAt }]` | A fresh full-credential session `canEnrollDevice` allows |
| `GET /kiosk/list-device-enrollment-codes` | none | `codes: [{ id, name, issuedBy, expiresAt }]` | The same |
| `POST /kiosk/revoke-device-enrollment-code` | `codeId` | `success` (`false` when there was no such code) | The same |
| `POST /kiosk/redeem-device-enrollment-code` | `code` | `device: { id, name }` | Anyone with the code |

- **Single use.** Of any number of redemptions of one code at once, one enrolls a device. A code is good for
  `deviceEnrollmentCode.lifetime`, five minutes by default. `count` issues up to `deviceEnrollmentCode.batch` codes in
  one call, each single-use.
- **The issuer is asked again.** At redemption `canEnrollDevice` must still pass for the code's issuer, asked with
  `session: undefined`. A manager demoted, deleted, or banned by Better Auth's `admin()` since leaves dead codes.
- **One answer.** An unknown, used, revoked or expired code, and one whose issuer no longer passes, all answer
  `401 KIOSK_DEVICE_ENROLLMENT_CODE_INVALID`. Better Auth's rate limit, when it is on (in production by default),
  holds a redeeming address to 10 tries a minute.
- **No confirm step.** If a photographed code is redeemed first, the real tablet gets
  `KIOSK_DEVICE_ENROLLMENT_CODE_INVALID`: list the devices and revoke the extra one.
- **No code from a PIN session.**
- **On a till network without TLS** the code crosses the network in the clear, as PINs do.

## A first run on a till

A shop's first run can take several calls before anyone has a password on the till: your server makes the owner's
account with no password and an invite they claim on their own device ([Onboarding](/docs/onboarding)), then the
till sets the owner's PIN and takes the first device's enrollment code. None of those calls has a session. The
kiosk's bootstrap binds them to the browser that made the first one, so a rogue browser on the shop's network cannot
finish the setup, whoever calls first.

```ts
// src/first-run.routes.ts
import { kioskOf } from "@aventara/better-auth-kiosk";
import { access } from "./access.kiosk.js";

const kiosk = kioskOf(access);

/** A JSON answer that carries the cookie lines the kiosk handed over. */
const answer = (body: unknown, cookies: Headers) => {
	const headers = new Headers({ "content-type": "application/json" });
	for (const line of cookies.getSetCookie()) {
		headers.append("set-cookie", line);
	}
	return new Response(JSON.stringify(body), { headers });
};

/** The first setup call, once your code has made the owner's account (`userId`). */
export const startFirstRun = async (request: Request, userId: string) => {
	const { headers, expiresAt } = await kiosk.startBootstrap({
		headers: request.headers,
		userId,
	});
	return answer({ expiresAt }, headers);
};

/** The till's call, from the browser that started: the owner's PIN, then the till's code. */
export const finishFirstRun = async (request: Request, pin: string) => {
	await kiosk.setBootstrapPin({ headers: request.headers, pin });
	const { code, headers } = await kiosk.finishBootstrap({
		headers: request.headers,
		name: "Master till",
	});
	return answer({ code: code.code }, headers);
};
```

1. **Start.** Your first setup call makes the owner's account and calls `startBootstrap` with the browser's request
   headers; send the answer's `headers` (one `Set-Cookie`) back. The browser gets a one-time token, `avk_bootstrap_` and
   256 random bits, in an HTTP-only, `SameSite=Strict` cookie at `/` with no `Domain` (on https
   `__Host-better-auth.kiosk_bootstrap`, `Secure`), good for `bootstrap.lifetime` (15 minutes by default). Only its
   SHA-256 is stored, as a row of Better Auth's verification table written through its database adapter: no
   migration, and Access keeps that table sealed.
2. **The PIN.** From the same browser, `setBootstrapPin` sets the owner's own PIN (not one to change first).
3. **The code.** From the same browser, `finishBootstrap` issues one device enrollment code for the owner and spends
   the token; its `headers` expire the cookie. The till redeems the code at `/kiosk/redeem-device-enrollment-code`.

- **Another browser is refused**: no token, a token a later start replaced, a spent or expired one, anything else:
  `401 KIOSK_BOOTSTRAP_INVALID`, one answer for all, nothing spent. The token is compared in constant time.
- **One at a time.** One browser holds the bootstrap at most. A start from the browser that holds it replaces its
  token, for the same user only; from another browser, or for another user, it answers `409
  KIOSK_BOOTSTRAP_IN_PROGRESS` until that one's time is up.
- **Not for an account with a way in.** A start for a user with a PIN or any sign-in already answers `403
  KIOSK_BOOTSTRAP_CLOSED`, unless the browser holds that user's bootstrap. An account with neither can be started
  again once the earlier bootstrap's time is up: the plugin cannot tell who calls, so do it only from a call gated like
  your first setup call. The account is not made again.
- **A restart renews the time.** A start from the browser that holds the bootstrap gives it a new token, good for
  `bootstrap.lifetime` counted from that start, so the time is no hard cap: for one, compare with the time of your own
  first start. `checkBootstrap` answers `null` alike for a first run that is over, no token, a replaced token and an
  expired one: to tell "expired" apart, keep the `expiresAt` that `startBootstrap` answered.
- **Once.** Of any number of finishes with one token at once, one issues a code.
- **Over for good.** Once a first run finished or any device was enrolled in any way, every call answers `403
  KIOSK_BOOTSTRAP_CLOSED`, and revoking every device does not open it again: a till replaced later is enrolled as a
  manager enrolls one. Start it only from a call you trust as the shop's first-run browser: your first setup call,
  right after your code made the owner's account; again from a browser `checkBootstrap` says holds it; or, once its
  time is up, again from a call gated like the first.
- **The owner must pass `canEnrollDevice`** at each step, asked as for your server's own
  `issueDeviceEnrollmentCode` (`action: "issue-device-enrollment-code"`, `session` and `request` undefined), and again
  at the redemption (`action: "redeem-device-enrollment-code"`, with the till's request).
- **From the app's own pages.** A request a browser marks as another site's (`Sec-Fetch-Site: cross-site`,
  `Origin: null`, an `Origin` outside the base URL's and `trustedOrigins`) answers `403 INVALID_ORIGIN`. A
  `trustedOrigins` function is read once, when Better Auth starts, with no request.
- **A restart keeps it**, and the time is the server's, never the browser's.
- **A browser that lost the cookie** cannot finish: your app may start it again as above, or the owner claims their
  invite, signs in on the till with their
  password and enrolls it as a manager does.
- Never inside a transaction: inside `runWithTransaction` (or a `before` database hook, which runs in the write's
  transaction) every bootstrap call throws `KIOSK_OPTIONS_INVALID` before it reads or writes; an `after` hook runs once
  the write is committed. An enrollment whose first-run mark cannot be written is refused (`500
  KIOSK_OPTIONS_INVALID`), before a redeemed code is taken. On Kysely's or Drizzle's MySQL (a `timestamp` column) the
  mark's time never passes 2038-01-18: set `bootstrap: false` there by then. The kiosk reads that from the adapter's
  options: a Kysely `dialect` without `type`, an adapter of your own or a Prisma `@db.Timestamp` gets no cap, so check
  the column there.
- With `secondaryStorage`, set `verification.storeInDatabase: true` (or `bootstrap: false`): the bootstrap and the
  mark every enrollment writes live in the verification table, and the plugin refuses to start without it. With
  `recoverDevices: true` it needs that setting whatever `bootstrap` is: the devices it may recover are remembered there.
- `bootstrap: false` turns it off (`404 KIOSK_FEATURE_OFF`). Under `insecureLan` the cookie is no `__Host-` cookie: another service on the
  server's address can set one of its name in front of it, which only stops the first run.

The audit log gets the device's `kiosk-device` (`enrolled`, by the issuer), and each code issued, redeemed, revoked or
refused (`enrollment-code-issued`, `-redeemed`, `-revoked`, `-refused`), by its id, never with the code
([With Access](#with-access)).

## Supervisor approval

A supervisor approves an action on the cashier's till without signing the cashier out, such as a refund the cashier's
rules do not allow. On the till, in the cashier's session, the supervisor types their user id and PIN, and the till
calls `POST /kiosk/approve` with them, the `action` and its `subject` (`authClient.kiosk.approve`). The answer,
`approval: { id, approverId, action, expiresAt }`, goes with the refund request to your server, which consumes it
before it writes:

```ts
// src/refund.approval.ts
import { kioskOf } from "@aventara/better-auth-kiosk";
import { access } from "./access.kiosk.js";

/**
 * Before a refund the cashier's rules do not allow alone: the supervisor's approval,
 * consumed once, from the headers of the till's own request. It throws Better Auth's
 * `APIError` (409, `error.body.code` `KIOSK_APPROVAL_INVALID`) unless this session on
 * this till was given it for a refund of this order.
 */
export const approvedBy = async (
	headers: Headers,
	orderId: string,
	approvalId: string,
) => {
	const { approverId } = await kioskOf(access).consumeApproval({
		headers,
		approvalId,
		action: "refund",
		subject: orderId,
	});
	return approverId;
};
```

The consume is the approval. A page that checks for an approval id and never calls `consumeApproval` on the server
approves nothing: anyone can send an id, and only the consume checks it. An approval is not yet a condition of an
Access rule: consume it in the code that writes.

- **Who asks.** The till's current credential and a session bound to it, a PIN session or a password one
  (`401 UNAUTHORIZED` without one), not one an admin impersonates (`403 KIOSK_APPROVAL_REFUSED`: she could approve
  her own request). The cashier's session stays, and the device's credential is not replaced. `canApprove` gets the
  session's row as `session`, without its token.
- **Who approves.** The PIN is checked under the switch's limits ([below](#pins)): a wrong one counts for the
  supervisor on this device and for the device, a right one clears the supervisor's failed PINs here. The supervisor may
  not be the session's user, whatever `canApprove` says; must have verified their email under
  `requireEmailVerification`; must not be banned by Better Auth's `admin()` (`banExpires` honoured); must have finished
  onboarding when `@aventara/better-auth-onboarding` is installed; and `canApprove` must answer `true`. A refusal
  answers `403 KIOSK_APPROVAL_REFUSED` (`EMAIL_NOT_VERIFIED` for the email, `KIOSK_PIN_CHANGE_REQUIRED` for a PIN
  someone else set).
- **Bound.** The approval sits in Better Auth's `verification` table under an identifier that keys its id with the
  session that asked, the action and the subject (HMAC-SHA-256, with a key derived from Better Auth's secret). A consume from another session, or for another action or subject,
  finds nothing and leaves it as it was. A switch or a lock ends that session, and its approvals with it. The id is not
  a secret: without that session on that till it is worth nothing.
- **What `subject` names** is what the approval is for, as precisely as the write: for a refund or a discount, the
  order and the amount (`order-17:12.50`) or a hash of the cart, so an approval of a small refund is no approval of a
  large one.
- **Once, and briefly.** One of any number of consumes at once wins; an approval lives `approval.lifetime`, 60 seconds
  by default.
- **The headers** are the till's own request's: its session cookie and the device's credential. The consume reads the
  session through Better Auth's API, so a session that came without its device's credential is ended there, as
  everywhere, and consumes nothing.

The audit log records each approval granted, refused and consumed (`approval-granted`, `-refused`, `-consumed`): who
approved, for whose session, on which device, the action and the subject. A refused one names its approver by a keyed
hash of their id, never the id. A wrong PIN is a refused sign-in on `/kiosk/approve`.

## PINs

A PIN is 6 to 12 digits. It is refused when it is set (`400 PIN_TOO_WEAK`) if a guesser would try it first: repeated
digits or blocks, alternating digits, palindromes, straight runs, doubled digits, keypad lines, and the most common
6-digit PINs of leaked passwords. Dates are not refused. A PIN is keyed (HMAC-SHA-256, with a key derived from Better Auth's secret by HKDF), then
hashed by Better Auth's password hasher (under `createAccess`, argon2id at the `passwords` profile) unless `pinHasher`
says otherwise, and never stored, logged or answered. The PIN table alone is then not enough to guess PINs offline. A
PIN is hashed again at its user's next right PIN when it was keyed with an older secret, or when
`pinHasher.needsRehash` says its hash is outdated, written only while the row still holds the hash just checked.
Changing the app's `emailAndPassword.password` hook changes the PIN hasher too, and nothing is hashed again without
`needsRehash`. Setting a PIN clears its user's failed PINs.

Rotate Better Auth's secret through its `secrets` (`[{ version: 2, value: newSecret }, { version: 1, value: oldSecret
}]`): a PIN keyed with a version still listed keeps working, and is keyed with the current one at its next right entry.
Moving from a plain `secret` to `secrets` keeps PINs too, while `secret` stays set beside them. Changing a plain
`secret`, or dropping a version some PINs still use, makes those PINs fail as wrong ones: give those users new PINs.

A PIN given with `kioskOf(auth).setUserPin` is marked to be changed. At the switch, the right PIN answers
`403 KIOSK_PIN_CHANGE_REQUIRED` and opens no session; the till calls `POST /kiosk/change-pin` with the user's id, that
PIN and a new one, and the user switches with the new one. Only someone who typed the right PIN learns that it must
change, and wrong PINs there count against the limits below. A user changes their own PIN on a till the same way, from
their own PIN session there. A switch refused with `KIOSK_PIN_CHANGE_REQUIRED` or `ONBOARDING_REQUIRED` leaves the previous user's session open on the till: the refused switch ends nothing. Lock the till (`POST /kiosk/lock`) when the refused user should not find it.

What protects a PIN:

| Limit | What happens |
|---|---|
| Per user, on one device | 5 wrong PINs free, then one try per backoff that doubles from 1 minute to 1 hour (`429 KIOSK_PIN_LOCKED`). After 100 in a row, the PIN stops working on that device (`403 KIOSK_PIN_DISABLED`). Other devices are not affected, and a full sign-in or a new PIN clears both. The account itself is never locked. |
| Per device | 10 wrong PINs at once, for any users, then one more every 90 seconds. A user with no wrong PIN on the device since their last right one still gets one try while it is held, so one person cannot lock everyone out of a till. |

The counts are kept in the database before the PIN is checked, so parallel guesses cannot all pass one reading. They
are kept for any user id, whether it holds a PIN or names no user, and a user id with no PIN costs the same hash
check as one with a PIN, so no answer tells who holds a PIN. An admin's impersonation is not a full sign-in: it clears
nothing. With `twoFactor()`, the password alone is not one either: the counts are cleared once the second factor is
given and the session stands. List `twoFactor()` before `kiosk()` in `plugins`; the kiosk refuses it after. The
refusal knows `twoFactor()` by its id only, and the rule is general: put any plugin whose after hook ends a sign-in's
session (another MFA plugin, say) before `kiosk()`. One listed after it that makes a session and then deletes it still
clears the user's failed PINs.

## How a session is bound to its device

- Every session opened on an enrolled device is bound to it: a PIN switch's, and a password sign-in's on the device
  too. A bound session is held to the idle timeout, and is issued no token: `GET /token`, `/one-time-token/generate`,
  `/api-key/create`, the device flow's `/device/*` and `@better-auth/electron`'s `/electron/*` (whatever plugin serves
  them) refuse it. No answer on an enrolled device carries a session's
  token (a sign-in's `token`, `session.token`, a session list's tokens, an `access_token`), no answer carries
  `set-auth-jwt` or `set-ott`, none but a native till's header call carries `set-auth-token` or `set-kiosk-device`, and an enrolled device is refused passkey registration, two-factor's
  `trustDevice` and the OAuth popup's start (enrolling expires a `trust_device` cookie and an OAuth popup marker the
  browser held). Do not turn a token you find
  in an answer into a cookie. A sign-in that brings the credential the last switch replaced, within 30 seconds of
  it, is refused `409 KIOSK_DEVICE_BUSY`, as every kiosk route refuses it.
- On every call that carries a session, a bound session is ended unless the request brings its device's current
  credential. A session copied to another browser is no session there, and no longer one on the device it came from.
  A session bound to no device, brought with an enrolled device's credential, is ended the same way.
- Every credential a switch replaced is kept as a hash for 400 days. Any of them brought back revokes the device with
  every session on it. The one exception is the credential the last switch replaced, within 30 seconds of it: that is a
  double tap, refused `409 KIOSK_DEVICE_BUSY` with the device left as it is.
- A PIN session reaches only `/get-session`, `/sign-out`, `jwt()`'s key set (`/jwks`, or its `jwks.jwksPath`),
  `/kiosk/switch-user`, `/kiosk/lock`, `/kiosk/change-pin`, `/kiosk/approve`, the routes that sign in with full
  credentials, and an endpoint whose `metadata` carries `{ "aventara-kiosk": { pinSession: true } }`, as Access's `/me` does. Any other is refused `403 KIOSK_SESSION_NOT_ALLOWED`.
- With `mcp` or `audience`, a bound session is refused at the OAuth provider's authorization routes, and at its routes
  that manage clients and consents (`/oauth2/create-client`, `/oauth2/get-consents` and the like). A sign-in on an
  enrolled device that carries an authorization request to resume opens no session there, whether the request came in
  the body (the login page's `oauth_query`) or in a social sign-in's state, begun elsewhere. An agent is authorized
  from a manager's own browser, off the till.

An API key (`@better-auth/api-key` with `enableSessionForAPIKeys`) is not bound: it acts as its owner everywhere, a
till included, outside the device binding and the idle lock. It counts as full credentials too: a key of a user
`canEnrollDevice` allows sets that user's PIN and manages devices and enrollment codes. A key is its owner's secret:
keep it as a password, and never type one into a till. A ban does not stop it on Better Auth's own routes: see
[When someone leaves](/docs/create-access#when-someone-leaves).

## A till network without TLS

An on-prem shop may run its server on the tills' own network: a router of its own, WPA3, with nothing else on it,
and no certificate a tablet would trust. `insecureLan` lists that network's ranges. The kiosk then takes a plain http:
base URL on an address inside one.

Everything that crosses that network does so in the clear: the device's credential, the PIN sessions and the PINs.
Anyone who joins the network, or reads its radio, can take a till's session or learn a PIN. Use it only on a network
that is the tills' alone.

```ts
// src/access.till.ts
import { createAccess } from "@aventara/access/auth";
import { kiosk } from "@aventara/better-auth-kiosk";
import { expo } from "@better-auth/expo";
import { Pool } from "pg";
import { policies } from "./access.policies.js";

const claims = { role: "string", banned: "boolean" } as const;

export const access = createAccess({
	betterAuth: {
		database: new Pool({ connectionString: process.env.DATABASE_URL }),
		// The server's fixed address on the tills' own network.
		baseURL: "http://192.168.1.10:3000",
		emailAndPassword: { enabled: true, disableSignUp: true },
		user: {
			additionalFields: {
				role: { type: "string", required: false, input: false },
				banned: { type: "boolean", required: false, input: false },
			},
		},
		// The tills are an Expo app: its scheme is a trusted origin.
		plugins: [
			expo(),
			kiosk({
				canEnrollDevice: ({ user }) => user.role === "admin",
				insecureLan: ["192.168.1.0/24"],
			}),
		],
		trustedOrigins: ["tillapp://"],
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
		// The rules grant on `User`, Better Auth's `user` table: `users: true` opens it,
		// and `session` and `account` read only (an admin's `read "*"` reads them),
		// their secret columns sealed.
		users: true,
		// Off Prisma's adapter, every table Better Auth is built with is named: the
		// kiosk's five among them.
		authTables: {
			user: "User",
			session: "Session",
			account: "Account",
			verification: null,
			jwks: null,
			kioskDevice: null,
			kioskPin: null,
			kioskLockout: null,
			kioskRetiredSecret: null,
			kioskDeviceEnrollmentCode: null,
		},
	},
});
```

- **A range** is an IPv4 CIDR written in full, with its host bits clear (`192.168.1.0/24`, or `192.168.1.10/32` for the
  server alone). It is a /16 or narrower and lies wholly inside 10.0.0.0/8, 172.16.0.0/12 or 192.168.0.0/16. A
  hostname, an IPv6 range, any other range, an empty list, a range listed twice and a range inside another listed one
  are refused with `KIOSK_OPTIONS_INVALID`. A hostname or a missing prefix length is a type error first.
- **The base URL** is http: on an IPv4 address inside a listed range, never a hostname and never IPv6, written in
  dotted decimal as the browser reads it: under `createAccess`, `http://192.168.01.10` or `http://3232235786` is
  refused (`ACCESS_OPTIONS_INVALID`), naming the form to write, so the address you read is the one used. Without
  Access the plugin cannot see the written form (Better Auth writes its base URL as the URL parser reads it before any
  plugin starts) and checks the address the browser uses. A range's
  network or broadcast address (`192.168.1.0` or `192.168.1.255` in a /24) is refused too. It is a fixed `baseURL` (or
  `BETTER_AUTH_URL`), not a dynamic one. An https: or loopback base URL ignores `insecureLan`.
- **Cookies** follow http: they are not `Secure`. Settings that make a cookie `Secure`, or a `__Secure-` or `__Host-`
  prefix, are refused here. Cookies are not kept apart by port: run nothing else on the server's address. A service
  on another port of that address receives every till's credential and session, and can set cookies in any browser
  that visits it. With a till's credential planted in a browser, it can end that browser's session and bind its next
  sign-in to the till.
- **At startup** Better Auth's logger warns, naming the base URL and the ranges. `logger: { disabled: true }` in
  `betterAuth` silences it with the rest of Better Auth's log.

Everything else is as on https.

### Client addresses

Better Auth's rate limit, and the address it records on each session, read the client's address from a request header
only: `x-forwarded-for` by default (`advanced.ipAddress.ipAddressHeaders`). Tills that reach the server directly send no
such header, so every request to a path shares one bucket: one tablet's ten wrong device enrollment codes hold back
every till's redemption for a minute. And without `advanced.ipAddress.trustedProxies`, Better Auth takes a single-value
`x-forwarded-for` as the client wrote it: a device on the network can spend another till's bucket, or write a new
address with each try and never be held back. Put a reverse proxy in front of the server that writes the header from
the connection's address (replacing the client's), let only the proxy reach the server, and name it in
`betterAuth.advanced.ipAddress`: `{ ipAddressHeaders: ["x-forwarded-for"], trustedProxies: ["192.168.1.10"] }`. Tills
behind one shared address still share a bucket.

## A till that is an Expo app

A till can be a React Native app on Better Auth's Expo integration (`@better-auth/expo`) instead of a browser. Its
client keeps the cookies in SecureStore and sends them in a `Cookie` header, so enrolling, switching, the idle lock,
lock and revoking work as they do in a browser. The sample above shows the server side.

- Add Better Auth's `expo()` to `betterAuth.plugins`, and the app's scheme to `trustedOrigins`. The app names itself in
  an `expo-origin` header, which `expo()` makes the request's `Origin` when it has none. In Expo Go the origin is
  `exp://`, which `expo()` trusts only when `NODE_ENV` is `development`.
- Send the app's cookies to your Aventara API too (`Cookie: await authClient.getCookie()`). The device's credential is
  one of them, and without it a bound session is ended.
- On the till, staff sign in with their password (`signIn.email`) or switch by PIN. A native ID-token sign-in
  (`signIn.social` with `idToken`) is sent with no cookie, so the session is not bound and the till ends it. Pass the
  cookies and the origin yourself, `{ headers: { cookie: await authClient.getCookie(), "expo-origin": "tillapp://" } }`,
  as `signIn.social`'s second argument, and the session is bound.
- A sign-in in the system browser handed back to the app (a magic link, a social sign-in's redirect) cannot be bound.
  The system browser does not hold the device's credential, and it keeps that session itself: the next person at the
  till who opens that browser is signed in. On a till, use a password or a PIN. If a till must sign in that way, open
  the browser session as an ephemeral one (`preferEphemeralSession` in `expo-web-browser`'s
  `openAuthSessionAsync`, on iOS), so the system browser keeps nothing.
- `expo()` hands a redirect sign-in's session cookie to the app in the redirect URL (`?cookie=`). On Android another
  app that registers the same scheme could receive it. That is Better Auth's Expo integration, not the kiosk, and on a
  till such a session is not bound, so the till ends it.
- A native app has no HTTP-only cookie: the credential and the session token sit in SecureStore, where the app's own
  code can read them.
- Under `insecureLan`, React Native refuses plain http by default. Allow the server's address in Android's network
  security configuration (`cleartextTrafficPermitted`) and in iOS's App Transport Security.

## A till that is a native app (headers)

A till can also be a native app that keeps no cookie jar: a Capacitor or Cordova WebView, an Electron app's main
process, a native HTTP client. Its PIN session travels in `Authorization: Bearer`, read by Better Auth's own
`bearer()`, and its device credential in a `kiosk-device` header. Answers hand them back in `set-auth-token`
(`bearer()`'s) and `set-kiosk-device`. A PIN switch rotates the device credential, so its answer carries both.

### The server

Put `bearer({ requireSignature: true })` in `plugins` before `kiosk()`. The kiosk refuses `bearer()` without
`requireSignature: true` (Better Auth stores and lists the raw session token, and an unsigned bearer would take it as
a credential) and `bearer()` listed after `kiosk()` (its `set-auth-token` would be set after the kiosk's last word on a
call of `auth.api`). With the onboarding plugin, list `onboarding()` first, then `bearer()`, then `kiosk()`.

With Aventara Access's `audience` on, a native till's signed session bearer reads as nobody on framework routes (the
request state then takes only the OAuth provider's access token addressed to the service), so the policies refuse its
calls except on public resources. A browser or Expo till on cookies is not affected.

```ts
// src/auth.native-till.ts
import { kiosk } from "@aventara/better-auth-kiosk";
import { betterAuth } from "better-auth";
import { bearer } from "better-auth/plugins";
import { Pool } from "pg";

export const auth = betterAuth({
	database: new Pool({ connectionString: process.env.DATABASE_URL }),
	baseURL: "https://192.168.1.10:3443",
	// Only for a password sign-in typed in a WebView till (Better Auth checks its Origin). An app-unique scheme and
	// host, never capacitor://localhost, and never the server's own host.
	trustedOrigins: ["capacitor://till.example", "app://till"],
	plugins: [
		bearer({ requireSignature: true }),
		kiosk({ canEnrollDevice: ({ user }) => user.role === "manager" }),
	],
});
```

A WebView calls the server cross-origin, so the server answers CORS for the app's origins: every request header the
till sends allowed, the two answer headers exposed, and no credentials (no cookie is sent). Browsers on your web
origins still get credentialed CORS.

The headers to allow are `content-type`; the kiosk's `authorization` and `kiosk-device`; and the three the generated
framework client adds: `aventara-protocol-version` and `aventara-contract-hash` (sent on every operation,
transaction and Operation Set call) and `aventara-request-id` (sent when a call passes `requestId`). A header that is not
in `allowedHeaders` fails the preflight, and with it every call that sends it, so a list without the two `aventara-`
identity headers refuses every framework call from the till. The client's `$access` calls other than `can` send only
`content-type` and your own headers (`can` sends the identity headers and the request id, like an operation), and a
cached read (`GET`) only your own (`authorization`, `kiosk-device`, the request id), so those are the same list. The client sets no `If-None-Match`: a cache adds it itself, which no preflight covers. It
reads no answer header but `content-type`, which needs no exposing; add `aventara-request-id` to `exposedHeaders` only
if till code reads the correlation id an answer echoes, `etag` only if it reads that (`cache-control` is
safelisted), and `x-retry-after` (the PIN rate limit's wait, `KIOSK_PIN_LOCKED` and Access's verb limit) if it shows the
wait. Answer both from one `enableCors`, in place of the scaffold's in `src/main.ts`
([Hosts](/docs/hosts)): a second `enableCors` adds a second CORS middleware, which answers every preflight before the
other is reached. The native origins are the ones `trustedOrigins` lists.

```ts
// src/till.cors.ts
import type { IncomingMessage } from "node:http";
import type { INestApplication } from "@nestjs/common";

/** The native tills' own origins: app-unique, and the ones `trustedOrigins` lists. */
const NATIVE_TILL_ORIGINS = ["capacitor://till.example", "app://till"];

/**
 * The server's one CORS setup, called in `src/main.ts` in place of the scaffold's
 * `app.enableCors(...)` (on Express): the web origins in CORS_ORIGINS with
 * credentials, the native tills' without, with the headers a till sends.
 */
export const tillCors = (app: INestApplication): void => {
	const webOrigins = (process.env.CORS_ORIGINS ?? "")
		.split(",")
		.map((origin) => origin.trim())
		.filter(Boolean);
	app.enableCors(
		(
			request: IncomingMessage,
			done: (error: Error | null, options: object) => void,
		) => {
			const origin = request.headers.origin;
			if (origin !== undefined && NATIVE_TILL_ORIGINS.includes(origin)) {
				done(null, {
					origin,
					allowedHeaders: [
						"content-type",
						"authorization",
						"kiosk-device",
						// The generated framework client's own (`AvProtocol.headers`).
						"aventara-protocol-version",
						"aventara-contract-hash",
						"aventara-request-id",
					],
					exposedHeaders: ["set-auth-token", "set-kiosk-device"],
					credentials: false,
				});
				return;
			}
			done(null, {
				origin: webOrigins.length > 0 ? webOrigins : false,
				credentials: true,
			});
		},
	);
};
```

### Which calls are header calls

Each call is read one way, decided once from the request as the client sent it:

- With no signed `bearer()` before the kiosk, every call is a cookie call: `kiosk-device` is not read.
- A request that brings `kiosk-device` and a kiosk cookie (the device cookie, or Better Auth's session cookie with
  another value than the `Authorization` bearer) is refused `400 KIOSK_DEVICE_CREDENTIAL_CONFLICT`, with both cookies
  expired. Behind it, a retired `kiosk-device` revokes its device, and so does a retired device cookie, unless the
  header is that same device's current credential (a jar that missed a rotation). Every such answer is the same.
- A request with a kiosk cookie is a cookie call.
- So is one a browser marks as a page of the app's own site: `Sec-Fetch-Site` `same-origin` or `same-site`,
  `Origin: null`, or an `Origin` (or, with none, a `Referer`) on the server's host, whatever its scheme or port.
- Anything else is a header call: a cross-host `Origin` (`capacitor://till.example`, `app://till`) or no browser
  signal at all (native HTTP).

Serve a browser till's page from the server's own host. The test is the host, not the site: a page on another host
of the same site (`pos.example.com` calling `api.example.com`) is a cookie call only when the browser sends
`Sec-Fetch-Site: same-site`, which it does not over plain http (`insecureLan`) or in Safari before 16.4. Such a page's
redeem or first sign-in is then a header call, and its answer hands `set-kiosk-device` to page code wherever your CORS
lets that page read it.

Other cookies (a load balancer's, the app's own) are ignored. A header call's answer sets no device cookie, and keeps
`set-auth-token` only when it is `bearer()`'s copy of the session cookie the same answer sets. A cookie call's answer
never carries `set-auth-token` or `set-kiosk-device`. `set-auth-jwt` and `set-ott` are never sent. A `kiosk-device`
header sent on a cookie call is ignored, and a kiosk route answers `401 KIOSK_DEVICE_NOT_ENROLLED`, naming the
conditions above.

| Request | `Authorization` | `kiosk-device` |
|---|---|---|
| Redeem an enrollment code | none | none |
| A manager's password sign-in on a till not enrolled yet | none | none |
| `enroll-device` | `Bearer <manager's token>` | none |
| `switch-user` | `Bearer <previous>`, if any | the credential |
| `lock`, `change-pin`, `approve`, `get-session`, `sign-out` | `Bearer <token>` | the credential |
| Your API (Access's state, `/me`) | `Bearer <token>` | the credential |

A bound session sent without `kiosk-device` is ended, as a copied cookie is.

### The client

Attach both headers at send time, to the till's own server only, and keep what answers hand back. Store
`set-kiosk-device` first: a switch whose rotated credential is lost revokes the till on its next call.

```ts
// src/till.client.ts
import { kioskClient } from "@aventara/better-auth-kiosk/client";
import { createAuthClient } from "better-auth/client";

/** Keychain or Keystore backed (Electron: `safeStorage`), excluded from backups; never `localStorage`. */
declare const vault: {
	get(key: "session" | "device"): string | undefined;
	set(key: "session" | "device", value: string): Promise<void>;
	delete(key: "session" | "device"): Promise<void>;
};

const API = new URL("https://192.168.1.10:3443").origin;

/** The credentials go to the till's own server only, never to a CDN, a payment provider or analytics. */
const ours = (url: string | URL) => new URL(url, API).origin === API;

const attach = (url: string | URL, headers: Headers) => {
	if (!ours(url)) {
		return;
	}
	const session = vault.get("session");
	const device = vault.get("device");
	if (session) {
		headers.set("authorization", `Bearer ${session}`);
	}
	if (device) {
		headers.set("kiosk-device", device);
	}
};

const keep = async (url: string | URL, response: Response) => {
	if (!ours(url)) {
		return;
	}
	const device = response.headers.get("set-kiosk-device");
	if (device) {
		await vault.set("device", device);
	}
	const session = response.headers.get("set-auth-token");
	if (session) {
		await vault.set("session", session);
	}
};

export const tillClient = createAuthClient({
	baseURL: `${API}/api/auth`,
	plugins: [kioskClient()],
	fetchOptions: {
		credentials: "omit",
		onRequest: (context) => {
			attach(context.url, context.headers);
			return context;
		},
		onResponse: async (context) => {
			await keep(context.request.url, context.response);
		},
	},
});

/** The till's calls to your API: the headers attached when the request is sent, never stored with it. */
export const tillFetch = async (input: string | URL, init: RequestInit = {}) => {
	const headers = new Headers(init.headers);
	attach(input, headers);
	const response = await fetch(input, { ...init, headers, credentials: "omit" });
	await keep(input, response);
	return response;
};

export const signOutTill = async () => {
	await tillClient.kiosk.lock();
	await vault.delete("session");
};
```

- **No cookie jar.** A client that stores the session's `Set-Cookie` (CapacitorHttp with its cookies on, an Electron
  session) sends it back beside `kiosk-device` and gets `400 KIOSK_DEVICE_CREDENTIAL_CONFLICT`; the answer expires the
  cookies, so the next call on a Better Auth route works, but every switch costs one failed call. On a framework route
  Access reads the conflict as nobody's, and the answer's cookie-expiry headers never reach the client, so the jar keeps
  its cookies and every call stays refused until it is cleared. Turn the jar off.
- **Retry once on `409 KIOSK_DEVICE_BUSY`.** A call sent while a switch rotates the credential is refused that way,
  inside Access's state too, where `@aventara/core` 1.0.0-rc.16 and later answer it `409 A2013` (concurrent modification, nothing changed),
  and earlier versions `500 A3000`. Retry it the same way. A call that races a switch can also be read as nobody's
  (it fails closed: the switch ended the session it carried, or replaced the credential past what the call brought),
  and it never runs as anyone else. Serialize calls around a switch.
- **Never replay stored headers.** An offline queue that keeps a request's headers, or a vault restored from a backup,
  sends a retired credential later, and that revokes the till. Attach the headers at send time, and exclude the vault
  from backups.
- **An app-unique origin.** `capacitor://localhost` and `https://localhost` are every Capacitor app's origins: give the
  app its own scheme or host (Capacitor's iOS scheme setting and its `server.hostname`), and never the server's own host, which
  would make its calls cookie calls. Prefer enrollment codes to a manager's password typed in a WebView.
- **Fetch Metadata from the HTTP stack.** Better Auth checks the `Origin` of a redeem and of a sign-in whenever the
  request carries Fetch Metadata, and some native stacks add it on their own (Node's `fetch` sends
  `Sec-Fetch-Mode: cors`). Without an `Origin` such a request is refused `403 MISSING_OR_NULL_ORIGIN`: send the app's
  own origin (`app://till`), listed in `trustedOrigins`.
- **Electron.** Make the calls from the main process (`net.fetch`), keep both values encrypted with `safeStorage` and
  refuse to start when it has no OS keyring to use (its plain-text fallback on Linux); the renderer gets IPC actions only. A renderer on `file://`
  sends `Origin: null`, which is a cookie call. Pass `credentials: "omit"` on every `net.fetch` call: `net.fetch`
  stores the session's `Set-Cookie` and sends it back, and Better Auth refuses a state-changing call that carries a
  cookie and no `Origin` or `Referer` with `403 MISSING_OR_NULL_ORIGIN` (`approve`, `change-pin` and `lock` after a
  switch). Sending the app's origin (`app://till`) also passes that check (a native client sets its own headers; the
  check guards browsers), but `credentials: "include"` with it sends the jar's cookies, and one that is not the
  bearer's own copy answers `400 KIOSK_DEVICE_CREDENTIAL_CONFLICT`. Prefer `omit`. A password sign-in or a redeem from
  `net.fetch` carries Fetch Metadata, so it needs `Origin: app://till` whatever the credentials mode (above).
- **Proxies and logs.** Keep `authorization` and `kiosk-device` out of request logs.
- **Your server's own reads.** `kioskOf(auth).consumeApproval({ headers: request.headers, ... })` reads the till's
  headers as they came, so a route that copies only the `cookie` header must forward `authorization` and
  `kiosk-device` too. A nested `auth.api.getSession({ headers: ctx.headers })` inside an endpoint is fine: the kiosk
  tells `bearer()`'s own copy of the token from a cookie.
- **A plugin that answers early.** A plugin listed before the kiosk whose `onResponse` answers stops the ones after it,
  so the kiosk's last strip of an answer does not run, and its internal mark reaches the client. Keep such plugins
  after the kiosk.

A native till's secrets are as exposed as Expo's: the app's own code can read them. A session token stolen alone is
ended at its next use off the device; a device credential stolen alone needs a PIN, and the real till's next call after
a switch made with it revokes the device.

## With Access

Access imports nothing of the plugin. It finds it in `betterAuth.plugins` (or Better Auth's plugins under
`aventaraAccess()`) by its id, `aventara-kiosk`, and reads its facts.

- **Rules read the session's kiosk facts** ([below](#the-sessions-kiosk-facts-in-the-rules)).
- **No token for a bound session.** Access's `jwt()` issues none to a session bound to a device (`GET /token`,
  `set-auth-jwt`), and its token verifiers take none issued in one. An agent is authorized from a manager's own
  browser, off the till.
- **The `service` profile** refuses the plugin (`ACCESS_OPTIONS_INVALID`): a service hands no caller a session, and a
  kiosk is made of them. Facts of a version this Access does not read are refused with `ACCESS_KIOSK_UNSUPPORTED`
  (Access 1.0.0-rc.9 reads version 3, the kiosk's 1.0.0-rc.9): install the matching releases. The other way, the
  plugin reads Access's facts (`$access`, version 2 from Access 1.0.0-rc.9) and refuses to start
  (`KIOSK_OPTIONS_INVALID`) beside an Access whose facts it does not read, Access 1.0.0-rc.8 and earlier included.
- **The framework's `$access` verbs** (`switchUser`, `lock`, `setPin`, `enrollDevice`, `revokeDevice`) are the
  plugin's own declarations, at the same routes. Access refuses a declaration it cannot check, or a result naming a
  credential, with `ACCESS_KIOSK_UNSUPPORTED`, and one that takes a name or route of its own verbs with
  `ACCESS_PLUGIN_DUPLICATE`. Device enrollment codes and approvals are called through `kioskClient()`.
- **`GET /me`** is within a PIN session's reach.
- **The request state** carries `device`: the enrolled device whose current credential the request brings (`{ id,
  name }`), with or without a session, else `null` ([Which device sent a request](#which-device-sent-a-request)). A
  stage reads it as `ctx.$state.device`; `ctx.$state.me` is `null` on a screen with no user. `me` beside `device` is
  the user's session on that device: an identity from elsewhere beside a till's credential is nobody.
- **The audit log** records the kiosk's events with `audit` on: `kiosk-switch`, `kiosk-lock`, `kiosk-device`,
  `kiosk-pin`, a wrong PIN as a `sign-in-failed`, and the device enrollment codes' and approvals' events
  ([The audit log](/docs/audit-log)). With `audit: true` the table gains nullable columns for them.
- **The plugin's hash columns are sealed** for `resources`, whatever the tables are called.

### The session's kiosk facts in the rules

`policies.claimsOf({ user, session })` sees the session row, with `kioskDeviceId` (the device it is bound to) and
`kioskPin` (a PIN opened it). Declare the claim, return it with every other claim, and grant on the positive fact, as
"a PIN session refunds at most 50" would:

```ts
// src/access.kiosk-claims.ts
import { definePolicies } from "@aventara/access";
import { type AccessIdentity, createAccess } from "@aventara/access/auth";
import { kiosk } from "@aventara/better-auth-kiosk";
import { Pool } from "pg";
import { model } from "./generated/aventara/discovery.artifact.js";

const claims = { role: "string", banned: "boolean", kioskPin: "boolean" } as const;

/** Rules typed with the token's identity: every claim reaches them, `kioskPin` included. */
const kioskRules = definePolicies(model)
	.principal<AccessIdentity<typeof claims>>()
	// A session a PIN opened on a till.
	.roles(() => ({ pinSession: { global: { claims: { kioskPin: true } } } }))
	.grants(({ grant, me }) => [
		grant("pinSession", "read", "Note", { where: { authorId: me.sub } }),
	]);

export const access = createAccess({
	betterAuth: {
		database: new Pool({ connectionString: process.env.DATABASE_URL }),
		baseURL: "https://kiosk.example.com",
		emailAndPassword: { enabled: true, disableSignUp: true },
		user: {
			additionalFields: {
				role: { type: "string", required: false, input: false },
				banned: { type: "boolean", required: false, input: false },
			},
		},
		plugins: [kiosk({ canEnrollDevice: ({ user }) => user.role === "admin" })],
	},
	// No `principal`: the rules are typed with `AccessIdentity`, so each claim, `kioskPin`
	// included, reaches them as `claimsOf` returns it.
	policies: {
		rules: kioskRules,
		claims,
		claimsOf: ({ user, session }) => ({
			role: typeof user.role === "string" ? user.role : undefined,
			banned: user.banned === true,
			kioskPin: session.kioskPin === true,
		}),
	},
	resources: {
		// Off Prisma's adapter, every table Better Auth is built with is named: the
		// kiosk's five among them.
		authTables: {
			user: "User",
			session: "Session",
			account: "Account",
			verification: null,
			jwks: null,
			kioskDevice: null,
			kioskPin: null,
			kioskLockout: null,
			kioskRetiredSecret: null,
			kioskDeviceEnrollmentCode: null,
		},
	},
});
```

A rule that grants only on a kiosk fact cannot be met without the plugin. Never deny on its absence. A bound session
gets no token, so these claims come only from the session cookie.

## From Access 1.0.0-rc.2

1.0.0-rc.2 ran kiosk mode as `createAccess`'s `profile: { kind: "kiosk" }`. To move:

| 1.0.0-rc.2 | Now |
|---|---|
| `profile: { kind: "kiosk", canEnrollDevice, idleTimeout?, insecureLan? }` | `kiosk({ canEnrollDevice, idleTimeout?, insecureLan? })` in `betterAuth.plugins`, on the `web` profile |
| `canEnrollDevice({ sub, claims })` | `canEnrollDevice({ user, session })`, with Better Auth's rows: read the role from `user` |
| `access.kiosk.listDevices()`, `revokeDevice()` | `kioskOf(access).listDevices()`, `revokeDevice()` |
| `access.api.kioskSetUserPin({ body: { userId, pin } })` | `kioskOf(access).setUserPin(userId, pin)`: the PIN must now be changed at the till before it opens a session |
| Tables `accessKioskDevice`, `accessKioskPin`, `accessKioskLockout`, `accessKioskRetiredSecret` | `kioskDevice`, `kioskPin`, `kioskLockout`, `kioskRetiredSecret`: keep yours with `schema` ([below](#tables-and-codes)) or rename them, then migrate for the new columns and table |
| Refusals as `ACCESS_OPTIONS_INVALID` when `createAccess` is called | `KIOSK_OPTIONS_INVALID` when Better Auth starts: `await access.api.ok()` before you listen |
| API keys | Act as their owner, on a till too: keep them as passwords |
| PINs hashed by Access's argon2id | Under `createAccess` with no password hook of your own: unchanged. With your own `emailAndPassword.password` hook: give `kiosk()` a `pinHasher` whose `verify` reads argon2id as well as your hook's hashes and whose `hash` is your hook's (each old PIN is hashed anew at its next right PIN), or set every PIN again. Until then such a PIN is refused as a wrong one |

Enrolled devices keep working: the device cookie, the credentials and the session fields are the same. The changelogs
of both packages list every change. Four fixes are reasons to move:

- On a database with one connection, such as SQLite, rc.2's kiosk could hang the whole server: a sign-up, or a
  password change with `revokeOtherSessions`, from an enrolled device never answered, and every request after it
  waited. The plugin reads inside Better Auth's transaction and does not hang.
- In rc.2, a session another plugin opened from its own before or after hook on a till was not bound to the till: it
  escaped the lock, the idle timeout and the PIN session's reach. The plugin binds it.
- rc.2 had no handling of `@better-auth/electron` beside the kiosk. Its exchange turns a till's session into a code
  that opens a session anywhere. The plugin refuses it.
- In rc.2 a session an admin impersonates (Better Auth's `admin()`) passed the check for full credentials: the admin
  could set the user's PIN and enroll a till as them, then switch in as them with no impersonation marked. The plugin
  refuses that session where full credentials are asked.

## Tables and codes

The kiosk's tables are `kioskDevice`, `kioskPin`, `kioskLockout`, `kioskRetiredSecret` and
`kioskDeviceEnrollmentCode`, and Better Auth's `session` gains `kioskDeviceId`, `kioskSeenAt` and `kioskPin`.
`npx auth@~1.7.27 generate --yes` writes them, with the unique indexes that enforce the PIN limits and the single-use
credentials (`kioskLockout.key`, `kioskPin.userId`, each `secretHash`). Tables made by hand must have those indexes
too: Better Auth's schema check compares tables and columns, not indexes, and without them a held device takes
unlimited PIN tries. Under Access they stay closed to every request, and a credential's, a
PIN's or a device enrollment code's hash is a sealed column, whatever the table is called. Off Prisma's adapter, name
each of them in `resources.authTables` ([Auth tables](/docs/auth-tables)).

An app that ran kiosk mode as `createAccess`'s `profile` keeps its tables with the plugin's `schema` option:
`kiosk({ ..., schema: { kioskDevice: { modelName: "accessKioskDevice" }, kioskPin: { modelName: "accessKioskPin" },
kioskLockout: { modelName: "accessKioskLockout" }, kioskRetiredSecret: { modelName: "accessKioskRetiredSecret" } } })`.

In your server's code, a `kioskOf(auth)` method that refuses (`consumeApproval`, `issueDeviceEnrollmentCode`,
`setUserPin` and the rest) throws Better Auth's `APIError`, as a route answers: the code is at `error.body.code`, the
status at `error.status` (`"CONFLICT"` for `KIOSK_APPROVAL_INVALID`) and `error.statusCode` (`409`). The error has no
`code` of its own. Test for it with Better Auth's `isAPIError` (`better-auth/api`). `KIOSK_OPTIONS_INVALID` is the
one exception: `kiosk()` and `kioskOf` throw it as an `Error` whose `code` is on the error itself.

```ts
// src/approval.refusal.ts
import { isAPIError } from "better-auth/api";

/** Whether `consumeApproval` refused: the code is in the body of Better Auth's `APIError`, not on the error. */
export const isApprovalRefused = (error: unknown): boolean =>
	isAPIError(error) && error.body?.code === "KIOSK_APPROVAL_INVALID";
```

| Code | Status | When |
|---|---|---|
| `KIOSK_DEVICE_NOT_ENROLLED` | 401 | The request brings no current device credential |
| `INVALID_USER_OR_PIN` | 401 | A wrong PIN, a user with none, or no such user (`400` for a PIN that is not 6 to 12 digits) |
| `KIOSK_PIN_LOCKED` | 429 | The user's backoff on this device, or the device's limit; `X-Retry-After` says when |
| `KIOSK_PIN_DISABLED` | 403 | 100 wrong PINs in a row for this user on this device |
| `KIOSK_DEVICE_CREDENTIAL_CONFLICT` | 400 | A `kiosk-device` header beside a kiosk cookie: both cookies are expired with the answer ([A till that is a native app](#a-till-that-is-a-native-app-headers)); on a framework route Access reads it as nobody's (the policies refuse it) and the expiry headers do not reach the client |
| `KIOSK_DEVICE_BUSY` | 409 | Two switches on one device at once, or a request or sign-in with the credential the last switch replaced within 30 seconds; or a kiosk write SQLite refused because another connection's transaction held the file ("database is locked"), on a route or in a `kioskOf(auth)` call; on a framework route the same refusal answers `409 A2013` from `@aventara/core` 1.0.0-rc.16 (`500 A3000` before) |
| `KIOSK_FULL_CREDENTIAL_REQUIRED`, `SESSION_NOT_FRESH` | 403 | Enrolling, listing, revoking, issuing a device enrollment code or setting a PIN from a session an admin impersonates, or a session older than `freshAge` (a PIN session gets `KIOSK_SESSION_NOT_ALLOWED` there: those routes are out of its reach) |
| `KIOSK_DEVICE_ENROLLMENT_CODE_INVALID` | 401 | A device enrollment code that is unknown, used, revoked or expired, or whose issuer `canEnrollDevice` no longer allows |
| `KIOSK_ENROLL_REFUSED` | 403 | `canEnrollDevice` did not answer `true`, or `canRevokeDevice` did not for the device the call would revoke |
| `KIOSK_PIN_CHANGE_REQUIRED` | 403 | The right PIN at a switch, given with `setUserPin`: replace it at `/kiosk/change-pin` |
| `UNAUTHORIZED` | 401 | `/kiosk/change-pin` for one's own PIN without one's own PIN session on the device; `/kiosk/approve` without a session bound to the device |
| `EMAIL_NOT_VERIFIED` | 403 | Under `requireEmailVerification`, a switch to, or an approval by, a user whose email is not verified |
| `KIOSK_APPROVAL_REFUSED` | 403 | An approval asked from a session an admin impersonates, by the session's own user, by a user banned or not done with onboarding, or one `canApprove` did not answer `true` for |
| `KIOSK_APPROVAL_INVALID` | 409 | `consumeApproval` of an approval that is used, expired, never given, or given for another session, action or subject |
| `KIOSK_SESSION_NOT_ALLOWED` | 403 | A PIN session on a route it does not reach, a bound session asking for a token or managing OAuth clients or consents, a sign-in on a till that would resume an authorization request, or passkey registration or `trustDevice` from an enrolled device |
| `KIOSK_DEVICE_NOT_FOUND` | 404 | Revoking a device that is not enrolled; recovering one not revoked for `token-reuse` in the last 30 days, or recovered already |
| `USER_NOT_FOUND` | 404 | `kioskOf(auth).setUserPin`, `issueDeviceEnrollmentCode`'s `issuedBy` or `startBootstrap`'s `userId`, for no such user |
| `KIOSK_BOOTSTRAP_INVALID` | 401 | `setBootstrapPin` or `finishBootstrap` from a browser that holds no first run still good ([A first run on a till](#a-first-run-on-a-till)) |
| `KIOSK_BOOTSTRAP_IN_PROGRESS` | 409 | `startBootstrap` from a browser that does not hold another browser's bootstrap still good |
| `KIOSK_BOOTSTRAP_CLOSED` | 403 | A bootstrap call once a first run finished or any device was enrolled; a start for a user with a PIN or a sign-in |
| `INVALID_ORIGIN` | 403 | A bootstrap call from a request a browser marks as another site's |
| `KIOSK_OPTIONS_INVALID` | thrown, or `500` | `kiosk()`'s options, or Better Auth's options beside it, would break a device-bound session (`500` on every request when another plugin's `init` added the option) |
| `PIN_TOO_WEAK` | 400 | A PIN that is not 6 to 12 digits, or one a guesser tries first |
| `INVALID_BODY` | 400 | A body that is not a JSON object of the route's fields, a field out of its bounds, or a control character in a name, an `action` or a `subject` |

The plugin's own codes are listed on `kiosk(...).$ERROR_CODES`. `SESSION_NOT_FRESH`, `EMAIL_NOT_VERIFIED`,
`USER_NOT_FOUND`, `FAILED_TO_CREATE_SESSION` and `INVALID_ORIGIN` are Better Auth's, listed in its `BASE_ERROR_CODES`. A refusal of the
onboarding plugin's (`ONBOARDING_REQUIRED`, `ONBOARDING_BLOCKED`) passes through a PIN switch unchanged
([Onboarding](/docs/onboarding)), and the device is left as it was, even after a right PIN: its credential is not
rotated, and the session of whoever was on it before stays (the refused switch ends nothing, as any switch refused
before its new session stands). Lock the till when the refused user should not find the last one's session there.
