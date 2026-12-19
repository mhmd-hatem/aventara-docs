---
title: Better Auth tables as Resources
description: "Which of Better Auth's tables the rules may open, which columns stay sealed, and authTables."
order: 14
section: guides
---

# Better Auth tables as Resources

Better Auth's tables are in your schema, so the framework sees them as Resources. Access runs built-in rules over every
one of them. These rules only narrow. `resources` decides which tables your rules may open:

| Key | Opens | Writes through Aventara |
|---|---|---|
| `users: true` | `user`, `session` and `account` (session and account read only) | on `user`, an update of `role`, by a grant that names it |
| `members: true` | the organization plugin's `member`, and its `organization` (read only) | on `member`, a create, an update of `role` by a grant that names it, and a delete |

- Every other Better Auth table stays closed: `verification`, `jwks`, the organization plugin's `invitation`,
  `twoFactor`, `deviceCode`, and Access's own tables. A key that is off leaves its tables closed too.
- An opened table is read as your rules grant. Writes are limited because a write through Aventara skips Better Auth's
  hooks, its cookie cache and its secondary storage. Change a name or an email through Better Auth's API.
- **`role` is the only `User` field a write through Aventara sets.** `banned`, `name`, `email`, `image` and every other
  field stay with Better Auth's API (`/update-user`, the admin plugin's `banUser`), whatever your rules govern. A grant
  that names another `user` field for a create or update (`fields: ["User.banned"]`) is refused at startup with
  `ACCESS_OPTIONS_INVALID`. Keep account state your app owns (a suspension, a status) in a table of your own, and read
  it in `claimsOf`.
- `role` is a claim, so Access governs `user`'s `role` and `member`'s `role` as `"write"`
  ([Governed fields](/docs/rules#governed-fields)): a create or update grant sets one only when it names it. To let an
  admin set roles, add `.govern("User", { role: "write" })` to your rules, which lets a grant name the field, and
  `fields: ["User.role"]` to that admin's grant, ideally with `where: { NOT: { id: me.id } }`. Never name it in a
  grant for `signedIn`, `anyone` or a role users reach on their own. Name a member's role only in an organization
  admin role's grant, held to `where: { organizationId: me.org }`.
- A member's `role` is a list of roles, comma-joined, and the rules read it as one
  ([A membership's role is a list](/docs/rules#a-memberships-role-is-a-list)). A create or update through Aventara
  stores the list's form (role names, single commas, no whitespace, none twice, no capital letter) or is refused
  with `A4002`, and every update of a membership is checked on the row it leaves.
- `members: true` needs Better Auth's `organization()` plugin with `requireEmailVerificationOnInvitation: true`
  ([The organization bridge](/docs/better-auth-plugin#the-organization-bridge)).
- `explain` and the audit log name a built-in deny `better-auth:<Resource>` (a closed table) or
  `better-auth:<Resource>/<actions>` (a write an opened table never takes).

The project `aventara new` creates has its own `User` model. Once Better Auth's tables are in the schema, it is Better
Auth's `user` table, so a rule on `User` needs `resources: { users: true }`.

## Sealed columns

No grant opens these, on any table, so a request that selects, filters or sorts by one is refused:

| Table | Sealed columns |
|---|---|
| `account` | `password`, `accessToken`, `refreshToken`, `idToken` |
| `session` | `token` |
| `verification` | `identifier`, `value` |
| `jwks` | `privateKey` |
| `twoFactor` | `secret`, `backupCodes` |
| `deviceCode` | `deviceCode`, `userCode` |
| `accessKey` | `keyHash` |
| `apikey` (`apiKey()`) | `key` |
| `oauthClient`, `oauthApplication` (OAuth and OIDC providers) | `clientSecret` |
| `oauthAccessToken` | `token`, `accessToken`, `refreshToken` |
| `oauthRefreshToken` | `token` |
| `ssoProvider` (`sso()`) | `oidcConfig`, `samlConfig` |
| The kiosk plugin's `kioskDevice`, `kioskPin`, `kioskRetiredSecret`, `kioskDeviceEnrollmentCode` | `secretHash`, `previousSecretHash`, `pinHash` |
| The onboarding plugin's `onboardingAttempt`, `onboardingInvite` | `secretHash`, `credential` |

Exempt these columns from your Contracts, or govern them, so a read that names no field leaves them out instead of
being refused.

## Which Resource is which table

Access must know which Resource is which of Better Auth's tables, or it could not keep them closed and their secrets
sealed.

- **On Better Auth's Prisma adapter** (`prismaAdapter`), Access finds each table by the Prisma model the adapter reads
  it through (Better Auth's `modelName`, or its model name). There is nothing to configure. `resources.authTables`, when
  given, replaces this: use it when the rules' schema is not the one Better Auth's own client reads
  ([Two apps in one schema](#two-apps-in-one-schema)).
- **On any other adapter** (Better Auth's built-in Kysely on a `pg` Pool or SQLite, Drizzle, MongoDB, your own), nothing
  ties a table to a Resource by name. You name them: `resources.authTables` maps every table Better Auth is built with
  (its plugins' and Access's own included) to its Resource, or to `null` when the rules' schema does not have it.

```ts
// src/auth-tables.ts
/**
 * Better Auth on a pg Pool, its tables mapped to models of the app's own naming:
 * `resources: { users: true, authTables }`. Better Auth here has `user`, `session`,
 * `account`, `verification` and `jwks` (and `twoFactor` with that plugin, and so on).
 */
export const authTables = {
	user: "AuthUser",
	session: "AuthSession",
	account: "AuthAccount",
	verification: null,
	jwks: null,
};
```

`null` means "this table is not in the rules' schema", never "closed". `authTables: null` (the whole map) means none
of this instance's tables is in the rules' schema. A table's Resource must exist, be no other table's, and have every
column of the table under Better Auth's field name for it, or the map is refused with `ACCESS_OPTIONS_INVALID`. An
`@map` that renames a column is refused: Access could not seal what it cannot find.

A table sent to `null` (or the whole map) while the rules' schema has a Resource under the name this instance's
Better Auth gives that table (its `modelName`, such as AdminSession) is refused: that Resource is this instance's
table, so name it. Under Better Auth's default names (`Session`) the Resource may be another app's table as well as
this instance's, so Access starts and warns once (`ACCESS_AUTH_TABLE_LOOK_ALIKE`), naming each Resource it reads as
another Better Auth's. Check the list: a table of this instance's in it is read as another app's.

## Look-alikes: another Better Auth's tables

A Resource that is not one of this instance's tables but looks like one of Better Auth's is read as another Better
Auth's table (another app's, in a shared schema). It is an ordinary Resource, open to your grants, with two limits:

- its secret columns ([Sealed columns](#sealed-columns)) are sealed for reading and writing, whatever the grants say,
  for every table in that list, the plugins' included, whether or not this instance installs the plugin;
- the columns that say whose a row is (its owner columns, below) are sealed for writing. A write there would sign
  someone in as another user of the other app, or link an account, a passkey or a wallet to them. They stay readable.
  A grant that names one for a create or an update is refused at startup with `ACCESS_OPTIONS_INVALID`, and a request
  that writes one is refused (`A4002`).

| Table | Owner columns, never written on another app's table |
|---|---|
| `user` | `email`, `emailVerified`, `phoneNumber`, `phoneNumberVerified`, `username`, `displayUsername`, `twoFactorEnabled` |
| `session` | `userId`, `token`, `impersonatedBy` (the admin plugin's) |
| `account` | `userId`, `accountId`, `providerId` |
| `verification` | `identifier`, `value` |
| `member` | `userId`, `organizationId`, `role` |
| `teamMember` (the organization plugin's teams) | `userId`, `teamId` |
| `invitation` | `email`, `organizationId`, `role` |
| `twoFactor`, `kioskPin`, `onboardingAttempt` | `userId` |
| `passkey` | `userId`, `credentialID`, `publicKey` |
| `walletAddress` (`siwe()`) | `userId`, `address` |
| `apikey` | `userId`, `referenceId` |
| `deviceCode`, `oauthClient`, `oauthApplication`, `oauthAccessToken`, `oauthRefreshToken`, `oauthConsent` | `userId`, `clientId` |
| `ssoProvider` | `userId`, `organizationId`, `domain` |
| `onboardingInvite` | `email` |

A relation is sealed the same way when a write through it would give such a row another owner: the row's own relation
over those columns (`Session.user`, `Session.impersonator`) and the other side's (`User.sessions`, `User.accounts`, `Organization.members`,
where a `$connect` or `$set` rewrites the row's `userId` or `organizationId`).

A look-alike user's `role`, `banned`, `banReason` and `banExpires` stay writable as your grants say, by design: an
admin app manages the other app's roles and bans that way. A membership's and an invitation's `role` do not: they say
which organization a user holds which power in, as `userId` and `organizationId` do.

Every look-alike is named in one `ACCESS_AUTH_TABLE_LOOK_ALIKE` warning at startup, with the table it is read as and
the columns sealed. One table is left out: a service's ownership beacon, a Resource named `AventaraBeacon` or
`_aventara_beacon` with `namespace` and `value`, and no field beyond those, `id` and `createdAt`. One under that name
with another column, without `namespace`, or with a relation is warned of. Either way the table is always closed, its
`value` sealed: a grant on it, by name or through `"*"`, starts and has no effect.

Call the service's beacon model `AventaraBeacon`. Access recognises the table by that name: under another model name
mapped to the same table it is an ordinary Resource, and your grants can open it. If yours has another name, rename the
model, leave it out of the rules' schema, or deny every action on it.

A Resource looks like a table:

- by its name: Better Auth's name for the table, or this instance's `modelName` for it, or a name that ends with one
  (`Session`, `sessions`, AdminSession, app_session, AdminJwks), in any case. A table without secrets (`user`,
  `member`, `invitation`) needs its name and Better Auth's own columns too (`email` and `emailVerified` for a user):
  a TeamUser { name, email } is yours;
- by its columns, for any table this instance's Better Auth has: every column of the table, or one of its secrets
  beside another of its columns. `id`, `userId`, `createdAt`, `updatedAt` and `expiresAt` do not count: a
  Setting { key, value, createdAt } is not a `verification` table. A plugin's table another app renamed is found only
  by its name, or by its columns when this instance has the plugin too: Access does not know its other columns.

A look-alike that keeps none of a table's secrets under Better Auth's names is refused with `ACCESS_OPTIONS_INVALID`
when it keeps every other column of the table, whatever its other columns are called, or when it keeps the table's
other columns and one whose name reads as a secret renamed: a word of it (camelCase or snake_case) is `token`,
`secret`, "pass", `password`, `pwd`, "cred", `credential`, `bearer`, `jwt`, `otp`, `cipher`, `salt`, `hash` or "pk",
or it holds `privateKey` (a `session: { fields: { token: "sessionToken" } }` of another app; a creditLimit is not one). Access could not find the secret to seal. One
matched only by its name is started and named in the warning as having no secret found: a LinkedAccount
{ providerId, accountId, userId } of your own, or another app's table whose secret has a name Access cannot read as
one. A `verification` table has no other column of its own to tell it by, so only its name finds it. A table of your own named like one of Better Auth's (a bank's `Account` with an
`accessToken` column) has those columns sealed too. Rename the column, or the model.

## Two apps in one schema

Two apps whose Better Auth tables share one database, an admin app beside the app it administers, say. Each app's
Access must know its own tables.

- **A Prisma file per app.** The admin's Better Auth runs on its own Prisma file and client (its own Postgres schema),
  and the rules' schema is the app's file: its `User`, `Session` and `Account`. None of the admin's tables is in it, so
  the admin sets `resources: { authTables: null }`, and the app's tables are ordinary Resources of the admin's rules,
  their secrets and identity columns sealed (Access warns once, naming them). Leave `users` off: it opens this
  instance's tables. Prisma's multi-schema support in one file is not this layout: every model of the file is in the
  rules' schema.
- **One Prisma file, both apps' tables in it** (multi-schema or not). Model names must differ. Rename the admin's
  tables with Better Auth's own `modelName` (`user: { modelName: "adminUser" }`, and so on for `session`, `account`,
  `verification` and each plugin's), and `jwt()`'s `jwks` with
  `createAccess({ jwt: { schema: { jwks: { modelName: "adminJwks" } } } })`. On Prisma's adapter Access finds the
  renamed tables itself (off it, name them in `authTables`). The app's tables, under Better Auth's names, are
  look-alikes to the admin, and the admin's, under names ending with Better Auth's, are look-alikes to the app.

Access's own optional tables have fixed names (`accessAudit`, the registry's): two apps with `audit: true`, or with
the registry on, cannot keep theirs in one Prisma file. Use the first layout for them.

The other write limits are right for the other app's tables too, though Access does not enforce them there. A write
through Aventara is a plain database write: it skips the other app's Better Auth hooks, its cookie cache and its
secondary storage, just as it would this instance's. Deleting the app's session rows does not sign anyone out while
the app's cookie cache holds the session. Ask the app to do it through its Better Auth API, or keep a table of the
app's own (an `AccountStatus` its `claimsOf` reads) that the admin writes.

## When the checks run

These checks run when `access.policy` is first read, which is when the framework is built.

- A key whose tables Better Auth lacks, or that the rules' schema lacks, is refused with `ACCESS_RESOURCE_MISSING`: add
  the plugin, or run `npx auth@~1.7.27 generate --yes` and regenerate the model.
- A grant on a closed table, or of a write the table never takes, is refused with `ACCESS_OPTIONS_INVALID`.

The instance itself still builds, so `npx auth@~1.7.27 generate --yes` can load your configuration before the schema has the
tables.
