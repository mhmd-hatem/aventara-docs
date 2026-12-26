---
title: Upgrading
description: "What to change in your app when you move to a newer Access, one release at a time."
order: 30
section: get-started
---

# Upgrading

What to change in your app when you move to a newer Access. Each section takes you one release forward; to skip a
release, follow every section in between. The package's `CHANGELOG.md` lists everything a release changed. This page
keeps the steps.

From 1.0.0-rc.3 on, after any upgrade, run `npx --no-install avaccess skill` again so the agent skill in your project
matches the new release ([the CLI](/docs/registry-and-cli#a-services-commands)). The command does not exist in
1.0.0-rc.2 and earlier: on the way from 1.0.0-rc.1 to 1.0.0-rc.2, copy the skill out of
`node_modules/@aventara/access/skill/` by hand, as that release's README says.

## 1.0.0-rc.11 to 1.0.0-rc.12

Move `@aventara/access`, `@aventara/better-auth-kiosk`, `@aventara/better-auth-onboarding` and
`@aventara/better-auth-pi` (the ones you use) to 1.0.0-rc.12 together, and the framework to 1.0.0-rc.26 in the same
deploy. Access 1.0.0-rc.12 is tested with `@aventara/core` 1.0.0-rc.26 and `better-auth` 1.7.29; the `better-auth`
range stays `~1.7.27`.

```sh
npm install --save-exact @aventara/access@1.0.0-rc.12 @aventara/better-auth-kiosk@1.0.0-rc.12 @aventara/better-auth-onboarding@1.0.0-rc.12 @aventara/core@1.0.0-rc.26 @aventara/nest@1.0.0-rc.26 @aventara/prisma7-adapter@1.0.0-rc.26 @aventara/build@1.0.0-rc.26
# or, with pnpm:
pnpm add --save-exact @aventara/access@1.0.0-rc.12 @aventara/better-auth-kiosk@1.0.0-rc.12 @aventara/better-auth-onboarding@1.0.0-rc.12 @aventara/core@1.0.0-rc.26 @aventara/nest@1.0.0-rc.26 @aventara/prisma7-adapter@1.0.0-rc.26 @aventara/build@1.0.0-rc.26
```

On Next.js, take `@aventara/next@1.0.0-rc.26` in place of `@aventara/nest`; with `mcp`, add `@aventara/mcp@1.0.0-rc.26`,
and move each frontend's `@aventara/client` to 1.0.0-rc.26. With Pi Network sign-in, add
`@aventara/better-auth-pi@1.0.0-rc.12`. Access's options and files stay as they are. What to check:

- **Rules over the framework's limits are refused at startup.** On framework 1.0.0-rc.26, Access checks once, when the
  Framework is built, every condition the rules can hand it against the root's `maxBooleanNodes`, `maxNestingDepth`
  and `maxJsonDepth`. It measures each origin on its own: a signed-in caller's scope is the `OR` of the action's
  grants, with every global role counted as held, AND NOT the denies. Rules over a limit fail `createFramework` with
  `ACCESS_POLICIES_INVALID`, naming the Resource and the rules. Before, only the requests that used such a condition
  answered `A3000`. Raise the root's limits, or simplify the rules (split a rule, or move part of it into a row role).
  The check adds nothing to a request. See [A rule within the framework's limits](/docs/rules#a-rule-within-the-frameworks-limits).
- **A deny refuses a row where its condition reads a NULL**, on any framework release, and **a grant's `every` holds
  only when its condition is definitely true on every related row**. Check denies on nullable fields and `every`
  grants on nullable fields of related rows ([Framework 1.0.0-rc.25](#framework-100-rc25) has the forms that keep
  such rows).
- **`can` reads rules the same way as the scope.** A stub `exists` that answers `false` to every question (in a test)
  now refuses a row a deny through a relation reads. Answer from your test data instead.
- **`ACCESS_READ_GOVERNED_UNIQUE` warns about more grants**: a create or update grant that lets callers who may not read
  every row choose a row's identifier, or write one part of a composite unique key. Keep `id` out of every create and
  update grant (`write: { except: ["id"] }`) and let the server make random ids (`uuid()` or `cuid(2)`)
  ([A unique value the caller chooses](/docs/rules#a-unique-value-the-caller-chooses)). The warning changes no decision.
- Rules that name a Resource the schema does not have now say so, and say to add its model first.

The framework's own changes for Access users are in the next two sections.

## Framework 1.0.0-rc.26

With Access 1.0.0-rc.12, move the framework to 1.0.0-rc.26. Access's options and files stay as they are. The
framework's own `CHANGELOG.md` and Upgrading page say what else its release changes.

```sh
npm install --save-exact @aventara/core@1.0.0-rc.26 @aventara/nest@1.0.0-rc.26 @aventara/prisma7-adapter@1.0.0-rc.26 @aventara/build@1.0.0-rc.26
# or, with pnpm:
pnpm add --save-exact @aventara/core@1.0.0-rc.26 @aventara/nest@1.0.0-rc.26 @aventara/prisma7-adapter@1.0.0-rc.26 @aventara/build@1.0.0-rc.26
```

On Next.js, take `@aventara/next@1.0.0-rc.26` in place of `@aventara/nest`; with `mcp`, add `@aventara/mcp@1.0.0-rc.26`,
and move each frontend's `@aventara/client` to 1.0.0-rc.26. What changes:

- **Rules over the framework's limits are refused when the Framework is built.** Aventara now tells the engine the
  root's `limits` (`hosted({ held, limits })`): `maxBooleanNodes` (default 50), `maxNestingDepth` (default 12) and
  `maxJsonDepth`. Access measures every condition the rules can hand it (a signed-in caller's scope is the `OR` of the
  action's `signedIn`, `anyone` and row-role grants and the global roles they may hold, AND NOT the denies; a field
  grant; an `exists` question) and refuses one over a limit with `ACCESS_POLICIES_INVALID`, naming the Resource, what
  is handed and the rules. Before, the requests that used it answered `A3000`. Split such a rule, move part of it into
  a row role, or raise the root's limit ([A rule within the framework's limits](/docs/rules#a-rule-within-the-frameworks-limits)).
- **A list read answers one page.** A `find.many` without a `limit`, and a to-many relation in a `select` or
  `include`, return one page of `maxListLimit` rows (per parent for a relation); a `limit` over it is refused (`A2009`,
  `V1014`). Access's own reads (the registry, the audit log, the verbs) go through Better Auth's adapter and are
  unchanged. Page your app's reads, and any server code that lists rows through Aventara to decide something (a
  `claimsOf`, a hook): read with `limit` and `offset` or `cursor` until a page comes back short.
- **A `Json` comparison inside a to-many under `NOT`, `every` or `none` works.** Framework 1.0.0-rc.25 answered every
  request such a rule reached with `A3000`; 1.0.0-rc.26 states it, so the workaround (a field that is not `Json`, or a
  plain `some`) is no longer needed.
- **An upsert or a `$connectOrCreate` refused on a row the caller cannot reach has one message**: "The policy does not
  allow this request on that row." An upsert by a hidden id is still refused where a free id creates ([A unique value
  the caller chooses](/docs/rules#a-unique-value-the-caller-chooses)).

## Framework 1.0.0-rc.25

With Access 1.0.0-rc.11 or later, move the framework to 1.0.0-rc.25. Access's options and files stay as they are, but
the framework reads some rules differently: check denies and `none` grants on nullable fields of related rows (below).
The framework's own `CHANGELOG.md` says what else its release changes.

```sh
npm install --save-exact @aventara/core@1.0.0-rc.25 @aventara/nest@1.0.0-rc.25 @aventara/prisma7-adapter@1.0.0-rc.25 @aventara/build@1.0.0-rc.25
# or, with pnpm:
pnpm add --save-exact @aventara/core@1.0.0-rc.25 @aventara/nest@1.0.0-rc.25 @aventara/prisma7-adapter@1.0.0-rc.25 @aventara/build@1.0.0-rc.25
```

On Next.js, take `@aventara/next@1.0.0-rc.25` in place of `@aventara/nest`; with `mcp`, add `@aventara/mcp@1.0.0-rc.25`,
and move each frontend's `@aventara/client` to 1.0.0-rc.25. What changes for rules:

- **A NULL never moves a row into a scope.** A row is inside a scope or a per-row field grant only when the whole
  condition is definitely true, through `NOT`, `OR` and related rows alike. This is the fix for the known issue in the 1.0.0-rc.10 to 1.0.0-rc.11 section below:
  rows with a NULL where a rule tests a field are now outside it. To let them in, say so: `{ OR: [{ authorId: me.id },
  { authorId: null }] }`.
- **A deny, a `none` grant, or a grant written `NOT: { notes: { some: … } }`, through a to-many relation on a nullable
  field now also covers rows whose related field is NULL.** `deny("read", "Campaign", { where: { notes: { some: { visibility: "DM_ONLY" } } } })` also refuses a
  campaign with a note whose `visibility` is NULL: the framework cannot tell that note is not `DM_ONLY`, and an unknown
  never admits. To keep such rows, write the NULL case into the rule: `notes: { some: { visibility: { equals:
  "DM_ONLY", not: null } } }` (the same inside a `none` grant). Check your denies and `none` grants on nullable
  fields of related rows when you upgrade.
- **Access 1.0.0-rc.12: a deny refuses a row where its condition reads a NULL**, on any framework release. A deny
  lets a row through only where its `where` is definitely false, so a deny comparing a nullable field, on the row
  itself, through a to-one relation or under a `NOT`, now refuses the rows where that field is NULL:
  `deny("update", "Post", { where: { status: { not: "PUBLISHED" } } })` refuses a post whose `status` is NULL, which
  it let through before (as Prisma's query does). To let such rows through, write the NULL case into the deny so it
  is definitely false there: `{ AND: [{ status: { not: "PUBLISHED" } }, { status: { not: null } }] }` beside the
  comparison, `{ NOT: { OR: [{ status: "DRAFT" }, { status: null }] } }` under a `NOT`, and the same `AND` on the
  related row through a to-one relation (`{ campaign: { AND: [{ state: "ARCHIVED" }, { state: { not: null } }] } }`).
  A row with no related row behind a to-one step still passes (the step is false). An empty list is a definite
  answer, NULL included: `in: []` false, `notIn: []` true. Check your denies on nullable fields when you upgrade.
- **Access 1.0.0-rc.12: a grant's `every` holds only when its condition is definitely true on every related row**,
  on any framework release. A related row whose compared field is NULL keeps it from holding: `grant(…, { where: {
  notes: { every: { visibility: "PUBLIC" } } } })` no longer matches a campaign with a note whose `visibility` is NULL
  (a relation with no related row still holds it). Before, Access read `every` as Prisma does and let that note pass.
  To keep NULL related values passing in a grant, write the NULL case into the condition: `notes: { every: { OR: [{
  visibility: "PUBLIC" }, { visibility: null }] } }`. A deny written with `every` is unchanged: a NULL related value
  keeps the row refused, as in 1.0.0-rc.11, since an unknown never admits. Under a `NOT` the two swap. Check your
  `every` grants on nullable fields of related rows when you upgrade.
- **Access's `can` reads rules the same way.** `access.policy.can` (which the framework asks about a row a write
  creates or leaves), the `_access/can` route and `authClient.access.can` answer what the framework's scope does: a
  deny lets a row through only when its negation is definitely true, so a related row with a NULL the deny reads keeps
  it out there too. The framework's own `exists` decides the related rows; an `exists` of your own, handed to
  `access.policy.can`, is read the way your database reads it. A stub `exists` that answers `false` to every
  question (in a test) now refuses a row a deny through a relation reads: the deny's negation is asked, and `false`
  keeps the row out. Answer from your test data instead.
- **A filter on a field a grant opens on some rows only reads that field only where the caller may.** The framework
  ANDs the grant with the filter's test of the field, so on a row outside the grant the test is false (and its `NOT`
  true): the answer never depends on a value the caller may not read. With `User.email` opened on the caller's own row
  (`grant("signedIn", "read", "User", { where: { id: me.id }, fields: ["User.email"] })`), a filter on another user's
  email answers no row, as for an email no one has, where the request used to be refused (`A4002`); a filter on the
  caller's own email finds their row. Sorting or paging by such a field is still refused when a row in the read scope
  is outside the grant.
- **New `A3000` forms, and the one Access rules can reach.** The framework now refuses, as a server error, a scope or
  grant with an empty part inside an `OR` or a `NOT` (`OR: [{}]`, `NOT: {}`); Access refuses empty conditions when the
  rules compile, so it never writes one. It also refuses a to-many condition it cannot state where a related row holds
  NULL, under `NOT`, `every` or `none`: a list field (Access reads a membership's role list as string comparisons, so
  not that), and **a comparison of a `Json` field**. A deny that tests a `Json` field through a to-many relation
  (`deny("read", "Campaign", { where: { notes: { some: { meta: "a" } } } })`, which reaches the scope under a `NOT`),
  or an `every` or `none` grant on one, answers `A3000` on every request it reaches. Test a field that is not `Json`
  there, or use the condition as a plain `some` in a grant, which works. Framework 1.0.0-rc.26 makes such a comparison
  work.
- The framework's security note about a policy engine that answers "no row" with `{ OR: [] }` does not affect Access:
  it answers `false`.

## 1.0.0-rc.10 to 1.0.0-rc.11

1.0.0-rc.11 carries a security fix for a rules' schema that holds two apps' Better Auth tables: take it at once if
yours does. Move `@aventara/access`, `@aventara/better-auth-kiosk`, `@aventara/better-auth-onboarding` and
`@aventara/better-auth-pi` (the ones you use) to 1.0.0-rc.11 together. Access 1.0.0-rc.11 is tested with
`@aventara/core` 1.0.0-rc.24 and `better-auth` 1.7.29, and declares `@aventara/core` `^1.0.0-rc.24` as an optional
peer, so npm warns when an older framework is installed beside it; it still starts on 1.0.0-rc.22 or later. The
`better-auth` range stays `~1.7.27`. Move the framework to 1.0.0-rc.24 in the same deploy, as the commands below do:
anyone with rules on framework 1.0.0-rc.23 or earlier should upgrade. Access runs your rules as the framework's policy,
so the framework's fixes to writes under a policy are fixes to your app. Before 1.0.0-rc.24:

- a nested write's filter or selector could name a field the caller may not read, and which rows it changed told the
  caller what a sealed or governed column holds;
- a `$connect`, `$disconnect` or `$set` from the other side of a relation (`Campaign.notes`) could rewrite a reference
  the caller may not write (`Note.campaignId`);
- a to-many `$update` or `$delete` inside a to-one nested `$update` could change or remove rows outside the caller's
  scope, through an ordinary `where: { userId: me.id }` update grant (1.0.0-rc.10 and later);
- a row a nested write created could be left unchecked, and an entry that names its row by another unique key (`slug`,
  `email`) could change another row than the one the rules were asked about;
- an upsert could run the branch the rules had not checked (PostgreSQL), and an `update.first` could store a change the
  rules refuse (1.0.0-rc.19 and later);
- a link on the side that holds a one-to-one's reference (`badge: { holder: { $connect: { id } } }`) unlinked the row
  that held the target, with nothing checking whether the caller may change that row;
- an interceptor that answers for a failed write (`try { return await next(); } catch { … }`) could leave that write
  saved, unchecked.

1.0.0-rc.24 also changes what a write may send under a policy, and Access is one:

- one request changes a record in one place. A write whose nested entries may change the same record twice (two
  `$connectOrCreate` of one new tag, a `$connect` and an `$upsert` of one note) is refused with `422 A2004` before
  anything runs: send the second change as its own step of a transaction;
- `update.many` and `update.count` take no nested write: use `update.unique` for each row. On Prisma 7 such a call
  answers `422 A2004` (`V1006` at the relation), with or without a policy. With a policy, a nested entry that gives its
  row another primary identifier, or a write that changes a field related records hold in their own primary
  identifier, is refused (`A4002`): change the identifier in a step of its own;
- an interceptor can no longer turn a failed write into a success, a conflict (`A2008`) included: catch the error where
  you call the operation.

The framework's own `CHANGELOG.md` has the details. Then run `npx --no-install avaccess skill` again.

**Known issue in framework 1.0.0-rc.4 to 1.0.0-rc.24, fixed in framework 1.0.0-rc.25: upgrade the `@aventara/*`
framework packages; Access 1.0.0-rc.11 works with it unchanged, except a rule that compares a `Json` field inside a deny, or inside `every`/`none`: on framework 1.0.0-rc.25 it answers `A3000` (fails closed); framework 1.0.0-rc.26 makes it work ([Framework 1.0.0-rc.26](#framework-100-rc26)).** Under a policy, a row
whose field is `NULL` where a scope or a per-row field grant tests that field can be treated as inside the scope, and be
written, unlinked, deleted or returned although the rule leaves it out. While you are on 1.0.0-rc.24, make every field your rules
test in a `where` (and on related rows: `campaign: { … }`) required (`NOT NULL`), and do not test a path inside a
`Json` field. A grant that compares with a `me` value that is `null` or `undefined` is dropped by Access and never
matches, so such a request is refused (`A4002`). The framework's `CHANGELOG.md` has the details.

```sh
npm install --save-exact @aventara/access@1.0.0-rc.11 @aventara/better-auth-kiosk@1.0.0-rc.11 @aventara/better-auth-onboarding@1.0.0-rc.11 @aventara/core@1.0.0-rc.24 @aventara/nest@1.0.0-rc.24 @aventara/prisma7-adapter@1.0.0-rc.24 @aventara/build@1.0.0-rc.24
# or, with pnpm:
pnpm add --save-exact @aventara/access@1.0.0-rc.11 @aventara/better-auth-kiosk@1.0.0-rc.11 @aventara/better-auth-onboarding@1.0.0-rc.11 @aventara/core@1.0.0-rc.24 @aventara/nest@1.0.0-rc.24 @aventara/prisma7-adapter@1.0.0-rc.24 @aventara/build@1.0.0-rc.24
```

On Next.js, take `@aventara/next@1.0.0-rc.24` in place of `@aventara/nest`; with `mcp`, add `@aventara/mcp@1.0.0-rc.24`,
and move each frontend's `@aventara/client` to 1.0.0-rc.24. With Pi Network sign-in, add
`@aventara/better-auth-pi@1.0.0-rc.11`.

- **Two apps' Better Auth tables in one schema** ([Look-alikes](/docs/auth-tables#look-alikes-another-better-auths-tables)).
  Before, Access read the other app's `Session`, `Account`, `Verification` and `Jwks` tables as ordinary Resources when
  the two apps' tables had different names, and a grant that reached them (`"*"`, or one naming the table) read
  session tokens, password hashes, provider tokens, verification values and the JWT signing key. If your rules had such
  a grant, treat those secrets as read: revoke the other app's sessions, rotate its signing key and its stored provider
  tokens, and consider a password reset. Now:
  - those columns are in no answer, and the columns that say whose a row is (`Session.userId`, `Account.providerId`,
    `User.email`) and the relations that relink it (`User.sessions`) take no write. A create or update grant that
    names one is refused at startup: take it out of the grant;
  - Access warns once at startup (`ACCESS_AUTH_TABLE_LOOK_ALIKE`) with every Resource it reads this way. Read the list:
    a table of your own that is named or shaped like one of Better Auth's has the same columns sealed. Rename the
    column or the model if it is yours;
  - a Resource that looks like one of those tables but keeps its secret under a name Access cannot place is refused at
    startup. The message says which, and what to rename.
- **`resources.authTables: null`**, for the whole map or one table, no longer refuses a Resource that has the table's
  columns: it is read as another app's, with the limits above. Set `null` only for a table that is not in the rules'
  schema, and check the warning's list for a table of this instance's.
- **A grant naming a field of an opened Better Auth table that Access never writes** (`User.banned` on an update grant)
  is refused at startup. Before, the app started and every such write failed. `User.role` is the only `User` field a
  write sets: take the others out of the create or update grant. A grant that only reads them stays as it is.
- **Better Auth's cookie integration** (`nextCookies()`, `sveltekitCookies()`, `tanstackStartCookies()`) runs last under
  `createAccess`, wherever you list it, and Better Auth's "should be placed last" warning is gone. Nothing to change.
- **Pi Network sign-in**: a refused `POST /link/pi` says what the conflict is. The code is still `PI_ACCOUNT_CONFLICT`;
  code that matched the message matches the code instead.

## 1.0.0-rc.9 to 1.0.0-rc.10

Move `@aventara/access`, `@aventara/better-auth-kiosk` and `@aventara/better-auth-onboarding` to 1.0.0-rc.10
together. Access 1.0.0-rc.10 is tested with `@aventara/core` 1.0.0-rc.23 and `better-auth` 1.7.29, and still runs on
`@aventara/core` 1.0.0-rc.22 or later; the `better-auth` range stays `~1.7.27`. The commands below move the framework
to 1.0.0-rc.23 in the same deploy, the tested pairing; the framework's own `CHANGELOG.md` says what its release
changes. Then run `npx --no-install avaccess skill` again.

```sh
npm install --save-exact @aventara/access@1.0.0-rc.10 @aventara/better-auth-kiosk@1.0.0-rc.10 @aventara/better-auth-onboarding@1.0.0-rc.10 @aventara/core@1.0.0-rc.23 @aventara/nest@1.0.0-rc.23 @aventara/prisma7-adapter@1.0.0-rc.23 @aventara/build@1.0.0-rc.23
# or, with pnpm:
pnpm add --save-exact @aventara/access@1.0.0-rc.10 @aventara/better-auth-kiosk@1.0.0-rc.10 @aventara/better-auth-onboarding@1.0.0-rc.10 @aventara/core@1.0.0-rc.23 @aventara/nest@1.0.0-rc.23 @aventara/prisma7-adapter@1.0.0-rc.23 @aventara/build@1.0.0-rc.23
```

On Next.js, take `@aventara/next@1.0.0-rc.23` in place of `@aventara/nest`; with `mcp`, add `@aventara/mcp@1.0.0-rc.23`,
and move each frontend's `@aventara/client` to 1.0.0-rc.23.

- **The per-account lockout on server calls** ([Rate limits](/docs/access-verbs#rate-limits-on-server-calls)) now holds in every storage.
  - A `rateLimit.customRules` entry that is `false` for a route, or a function that answers `false`, turns off the
    per-address count only. The count by target stays on; only `rateLimit.enabled: false` turns it off. If you relied
    on `false` to turn the lockout off, turn the limit off instead.
  - With `rateLimit: { storage: "database" }`, a lock lasts its 5 minutes (it lasted about a minute) and failures more
    than a minute apart add up. Better Auth's router now keeps the `rateLimit` table's rows, its own too, for at
    least 5 minutes.
  - With `secondaryStorage`, the 10th failure also sets a lock key that refuses the target for 5 minutes from then,
    and `X-Retry-After` is the time the lock has left.
- **The audit log** records a refused OAuth or SSO sign-in on Better Auth's callback routes as `sign-in-failed`, with
  the redirect's `error` code as `reason`, and names the provider in `route` (`/callback/google`, not `/callback/:id`).
  A query that grouped rows by `route === "/callback/:id"` matches the `/callback/` prefix instead.
- **The `service` profile** answers `@better-auth/sso`'s sign-in routes `404` before they run, and no longer logs an
  empty `ERROR` line for a refused route when `logger.level` is set.
- **Pi Network sign-in** is a new plugin, `@aventara/better-auth-pi` ([Pi Network sign-in](/docs/pi-network)); install it
  at the same release when you want it. `npx --no-install avaccess skill pi` writes its skill.

## 1.0.0-rc.8 to 1.0.0-rc.9

Access 1.0.0-rc.9 needs `@aventara/core` 1.0.0-rc.22 or later, whose `$access` verb table is open: the framework names
only `can` and `me`, and Access declares every other verb. Move the framework and Access together, in one deploy:
`@aventara/access`, `@aventara/better-auth-kiosk` and `@aventara/better-auth-onboarding` to 1.0.0-rc.9, and the
framework's packages to 1.0.0-rc.22. Access declares no `@aventara/*` dependency of its own, so your package manager
will not do this for you. An earlier framework refuses Access 1.0.0-rc.9 before it listens
(`access.client.verbs.signOut.result` is `CONFIG_INVALID_TYPE`), and its types do not take it. Access is tested with
`@aventara/core` 1.0.0-rc.22 and `better-auth` 1.7.29, and the `better-auth` range stays `~1.7.27`.

```sh
npm install --save-exact @aventara/access@1.0.0-rc.9 @aventara/better-auth-kiosk@1.0.0-rc.9 @aventara/better-auth-onboarding@1.0.0-rc.9 @aventara/core@1.0.0-rc.22 @aventara/nest@1.0.0-rc.22 @aventara/prisma7-adapter@1.0.0-rc.22 @aventara/build@1.0.0-rc.22
# or, with pnpm:
pnpm add --save-exact @aventara/access@1.0.0-rc.9 @aventara/better-auth-kiosk@1.0.0-rc.9 @aventara/better-auth-onboarding@1.0.0-rc.9 @aventara/core@1.0.0-rc.22 @aventara/nest@1.0.0-rc.22 @aventara/prisma7-adapter@1.0.0-rc.22 @aventara/build@1.0.0-rc.22
```

On Next.js, take `@aventara/next@1.0.0-rc.22` in place of `@aventara/nest`; with `mcp`, add `@aventara/mcp@1.0.0-rc.22`.
Then move each frontend's `@aventara/client` to 1.0.0-rc.22 and run its `avclient:generate` script, run
`aventara-build` again if you ship prebuilt Contracts, and run `npx --no-install avaccess skill` again. A client
generated before the upgrade is refused as stale (`A2005`) until it is generated again.

### What the verbs answer now

- **`signIn` with `twoFactor()`.** With framework 1.0.0-rc.22 and Access 1.0.0-rc.8, a user with a second factor could
  not sign in through `$access.signIn`: the framework refused two-factor's answer (the generated client's transport error in the
  browser, `A3000` on the server). Access 1.0.0-rc.9 declares both answers: `signIn` resolves either
  `{ redirect, url?, user: { id } }` or `{ twoFactorRedirect: true, twoFactorMethods }`. Check which one you got
  (`"twoFactorRedirect" in answer`) and, for the second, ask for the code and send it to two-factor's own route. With
  framework 1.0.0-rc.21 and earlier it resolved `{}` for a two-factor sign-in.
- **`signOut`, `resetPassword`, and the kiosk's `lock`, `setPin` and `revokeDevice`** resolve nothing (`undefined`):
  they declare no result. Code that read `success` or `status` from them reads nothing now; their routes still answer
  Better Auth's body.
- **`access.client.verbs`** is an open record: Access's own verbs keep their names, now typed exactly (`signIn`'s
  `call` resolves the union above, `signOut`'s `Promise<void>`), and the kiosk's verbs come from the kiosk's own facts.
- **`access.confirmPassword({ password, headers })`** is new: it checks a signed-in user's password on the server,
  under Access's rate limit and audit log, without opening a session
  ([Confirming a password on the server](/docs/access-verbs#confirming-a-password-on-the-server)). Use it where you
  called `signIn` to check a password. Better Auth's own `POST /verify-password` route now answers `404`, under
  `createAccess` and `aventaraAccess()` (Access adds it to `disabledPaths`, beside yours): a page that posted to it
  calls a server action that runs `confirmPassword` (or, under `aventaraAccess()`, `auth.api.verifyPassword`)
  instead.
- **The kiosk and Access refuse each other's earlier release.** Access 1.0.0-rc.9 reads the kiosk's facts version 3,
  where the kiosk declares its own verbs, and refuses kiosk 1.0.0-rc.8 (`ACCESS_KIOSK_UNSUPPORTED`); the kiosk
  1.0.0-rc.9 reads Access's facts version 2 and refuses Access 1.0.0-rc.8 (`KIOSK_OPTIONS_INVALID`). Move them
  together.
- **A `policies.claims` entry named `constructor` or `prototype`** is refused (`ACCESS_OPTIONS_INVALID`), as
  `__proto__` already was.

If your app uses `@better-auth/api-key` with `enableSessionForAPIKeys`, read [Tokens and sessions](/docs/create-access#tokens-and-sessions)
again. A key alone can get a token from `GET /api/auth/token` that outlives the key, and, beside Better Auth's OAuth
provider, it can record its owner's consent to a client. This is Better Auth's own behaviour and is not new. The two
hooks there, `keyMintsNoToken` and `keyRecordsNoConsent`, refuse both; wire them as
`hooks: { before: keyRecordsNoConsent, after: keyMintsNoToken }`. When a key leaks, revoke all of its owner's keys.

Three more notes, none a change in behaviour. Do not call `signIn` to confirm a signed-in user's password: it opens a
real session ([The `$access` verbs](/docs/access-verbs#calling-a-verb-on-the-server)); call `access.confirmPassword`.
What a device with no user may
do is decided in your server code, not by Access grants ([Rules](/docs/rules)). A kiosk first run's bootstrap may be
started again for the same account once its time is up, from a call gated like your first setup call, and a restart
from the holding browser renews its time ([Kiosk mode](/docs/kiosk#a-first-run-on-a-till)).

## 1.0.0-rc.7 to 1.0.0-rc.8

Move `@aventara/access` and `@aventara/better-auth-kiosk` to 1.0.0-rc.8 together. Each refuses the other's earlier
release when Better Auth starts: Access 1.0.0-rc.8 refuses a kiosk of 1.0.0-rc.7 or earlier
(`ACCESS_KIOSK_UNSUPPORTED`, its facts are version 1 and Access reads version 2), and the kiosk 1.0.0-rc.8 refuses an
Access of 1.0.0-rc.7 or earlier (`KIOSK_OPTIONS_INVALID`, it publishes no `$access`). Access's plugin (`aventaraAccess()`,
and the one `createAccess` builds) now publishes `plugin.$access = { facts: 1 }`, which is what the kiosk reads. Moving
one of the two alone fails at start, not at run time. If you move only the kiosk, Access 1.0.0-rc.7's own check fires
first: `ACCESS_KIOSK_UNSUPPORTED`, "facts of version 2, and this Access reads version 1: install the
@aventara/better-auth-kiosk release that matches this @aventara/access". That message was written before this release:
move Access forward to 1.0.0-rc.8, not the kiosk back. Access is still tested with `@aventara/core` 1.0.0-rc.19 and
`better-auth` 1.7.29, the `better-auth` range stays `~1.7.27`, and no `@aventara/core`, `@aventara/nest` or
`@aventara/next` version changes with this release. `@aventara/better-auth-onboarding` 1.0.0-rc.8 is a compatibility
release with no change to the plugin; keep it on Access's version. Then run `npx --no-install avaccess skill` again.

```sh
npm install --save-exact @aventara/access@1.0.0-rc.8 @aventara/better-auth-kiosk@1.0.0-rc.8 @aventara/better-auth-onboarding@1.0.0-rc.8
# or, with pnpm:
pnpm add --save-exact @aventara/access@1.0.0-rc.8 @aventara/better-auth-kiosk@1.0.0-rc.8 @aventara/better-auth-onboarding@1.0.0-rc.8
```

### `me` beside `device` is the user's session on the till

In rc.7 the request state read `device` from the till's credential whatever `me` came from, so an identity from
elsewhere sent with a till's credential was served as that user on that till. In rc.8 Access hands the kiosk plugin
the caller it verified, and the plugin holds it to the rule its own routes hold a request to: a caller stays beside a
device only when it is a session bound to that device, brought with the device's current credential. Any other
identity beside a till's credential is nobody (`me: null`) in the state, Access's `GET /me` and the `me` verb: a
session opened elsewhere (a cookie or a signed bearer), a `jwt()` token, an OAuth access token, an API key's session.
`device` is set only when the credential is the device's current one and, for a cookie, comes from a site Better Auth trusts (`null` for a retired credential, a cross-site cookie, or a cookie beside the `kiosk-device` header). A session caller is ended, with a `kiosk-lock` `device-mismatch` in the audit log, as Better Auth's
own `/get-session` already ended it; a token or an API key's session is dropped with nothing ended.

What to check:

- A client that calls your API from a till with a token from elsewhere (a `jwt()` token from `GET /token`, an agent's
  or the service's OAuth token, an API key) while the till's device cookie or `kiosk-device` header rides along is
  now nobody there. Call from a till with the till's own session (its cookie, or a native till's signed bearer), and
  call with a token from a browser or server that is no till.
- A rule that keyed on the session's `kioskDeviceId` because `me` beside `device` was not bound may now key on `me`
  beside `device` (for example "a manager signed in on the Master"). The `kioskDeviceId` claim keeps working.
- A mismatch is nobody, not an error: the caller is dropped (`me: null`) and the request is served as no one. An API
  key's session is treated as a token here: beside a till's credential it is dropped with nothing ended, and it never
  ends another user's session.

### `canRevokeDevice` is told `action`

`canRevokeDevice({ user, session, action, device, request })` gets `action: "revoke" | "recover"`. It is `"recover"` on
`POST /kiosk/recover-device` (the revoked device, whose identity the recovering browser takes) and `"revoke"` on every
other call: `POST /kiosk/revoke-device`, and enrolling, redeeming a code or recovering on a browser that is a device
already. A hook that ignores `action` answers as before, and one that throws answers `500` and changes nothing. What to
check: a hook that revokes the Master only from the Master (`session?.kioskDeviceId === device.id`) refused every
recovery of the Master, since the manager's recovering session is not bound to the revoked device. The Master sample in
[Who may revoke which device](/docs/kiosk#who-may-revoke-which-device) is secure by default now: it recovers the Master
only when `fromMasterMachine(request)` says the request comes from the Master machine, a client certificate your server
or proxy verified (mTLS recommended; an address check is only as strong as the LAN, and never a header the client
sets). An app with no such check passes `async () => false`, and recovering the Master stays refused.

### An option that turns a route off answers `404 KIOSK_FEATURE_OFF`

`POST /kiosk/recover-device` without `recoverDevices: true`, the enrollment-code routes and `kioskOf(auth)` calls under
`deviceEnrollmentCode: false`, `POST /kiosk/approve` without `canApprove`, and the bootstrap calls under
`bootstrap: false` answer `404` with the code `KIOSK_FEATURE_OFF`, from any session. They answered `404` with no code
before, and a PIN session got `403 KIOSK_SESSION_NOT_ALLOWED` first. A client that matched on the empty `404`, or on that
`403` for these routes, matches the code now.

### `secondaryStorage: null` is no secondary storage

Better Auth reads a falsy `secondaryStorage` as none, and the kiosk now does too. An app that passed `secondaryStorage:
null` and was refused with the `session.storeSessionInDatabase` sentence starts without setting it. A real `secondaryStorage` is unchanged.

### An API key alone is its owner

With `@better-auth/api-key` and `enableSessionForAPIKeys`, Access used to read the session only when the request had a
`cookie` header: a server client that sent only its key was nobody (`403 A4002` through the framework), and any
unrelated cookie made it its owner. Access now reads the session Better Auth answers with or without a cookie whenever
the plugin is installed. A key alone now resolves to its owner, and a key that is no key is refused as Better Auth's own
routes refuse it (`401` or `403`, depending on the key). Better Auth reads the key from the header the plugin is configured with
(`apiKeyHeaders`, or a `customAPIKeyGetter` that reads headers); a key in `authorization` or read from the query or
the body is still nobody at Access. What to check:

- Set the plugin's `rateLimit` for a server key: the default is 10 a day per key, the plugin counts a framework call
  once and Access's `GET /me` twice, and a key over its limit makes framework calls answer `500 A3000`. The option
  sets the limit of keys created after it, since each key stores its own. A key that exists keeps its limit until you
  update it from your server, with the key owner's `userId`: `auth.api.updateApiKey({ body: { keyId, userId, rateLimitEnabled: true, rateLimitTimeWindow: 60_000, rateLimitMax: 1000 } })`, or issue a new key.
- Beside a till's device credential, a key's session is still dropped.

### `$kiosk.deviceOf` takes the caller

Only code that reads the kiosk's facts itself is affected (Access does; an app rarely). `plugin.$kiosk.facts` is `2`,
and `$kiosk.deviceOf(headers, context)` is `$kiosk.deviceOf(headers, context, caller)`: `caller` (`KioskCaller`, from
`@aventara/better-auth-kiosk`) is `null`, `{ session: { id, kioskDeviceId } }` or `{ token: true }`, and the answer is
`{ device, caller: "kept" | "dropped" }` in place of the device. `kioskOf(auth).deviceOf({ headers })` is unchanged.

### The kiosk's recovery race is closed

The known residual of 1.0.0-rc.7 is closed: a manager's revocation (`POST /kiosk/revoke-device`,
`kioskOf(auth).revokeDevice(id)`) leaves the device not enrolled and not recoverable, whatever theft detection or a
recovery of the same device does at the same moment. The route answers `200` even when it runs while theft detection has
removed the device and not yet remembered it. What to check:

- With `secondaryStorage` and `recoverDevices: true`, set `verification.storeInDatabase: true`, whatever `bootstrap`
  is: the kiosk now refuses to start without it (`KIOSK_OPTIONS_INVALID`). The devices it may recover are remembered
  in the verification table, never in a secondary storage.
- A device revoked for `token-reuse` before the upgrade is no longer recovered (`404 KIOSK_DEVICE_NOT_FOUND`): enroll
  it anew. rc.8 writes a recovery record in two phases (held, then remembered, and recovering while a recovery runs)
  and reads only that shape. An rc.7 record, still in the verification table when the app upgrades, is not read: a
  browser asking to recover that device sees the same `404`, and the old row is simply ignored.
- `kioskOf(auth).revokeDevice(id)` on a device theft detection removed finds its recovery by the id as the kiosk gave
  it: pass that spelling (a uuid in capitals answers `false` and voids nothing).

## 1.0.0-rc.6 to 1.0.0-rc.7

Access 1.0.0-rc.7 ships beside `@aventara/better-auth-kiosk` and `@aventara/better-auth-onboarding` 1.0.0-rc.7. It is
tested with `better-auth` 1.7.29 (1.7.27 in 1.0.0-rc.6) and `@aventara/core` 1.0.0-rc.19 (1.0.0-rc.17 in 1.0.0-rc.6).
The `better-auth` range stays `~1.7.27`, and Access still works with `@aventara/core` 1.0.0-rc.10 or later (core is not
a peer dependency of Access). One thing needs the newer framework: a till's session no longer idles on a call that only
reads, which relies on `readOnly`, passed by `@aventara/core`, `@aventara/nest` and `@aventara/next` 1.0.0-rc.19
([below](#a-call-that-only-reads-is-not-a-tills-use)). Move everything in one command, listing the packages your app has
(`@aventara/build` stays in `devDependencies`), then run `npx --no-install avaccess skill` again:

```sh
npm install --save-exact better-auth@1.7.29 @aventara/access@1.0.0-rc.7 @aventara/better-auth-kiosk@1.0.0-rc.7 @aventara/better-auth-onboarding@1.0.0-rc.7 @aventara/core@1.0.0-rc.19 @aventara/nest@1.0.0-rc.19 @aventara/prisma7-adapter@1.0.0-rc.19 @aventara/build@1.0.0-rc.19
# or, with pnpm:
pnpm add --save-exact better-auth@1.7.29 @aventara/access@1.0.0-rc.7 @aventara/better-auth-kiosk@1.0.0-rc.7 @aventara/better-auth-onboarding@1.0.0-rc.7 @aventara/core@1.0.0-rc.19 @aventara/nest@1.0.0-rc.19 @aventara/prisma7-adapter@1.0.0-rc.19 @aventara/build@1.0.0-rc.19
```

On Next.js, take `@aventara/next@1.0.0-rc.19` in place of `@aventara/nest@1.0.0-rc.19` in either command (`readOnly` needs it).

Install them together, as in the move to rc.6. Better Auth 1.7.29 asks nothing of your code. What does change, in the
order you will meet it:

### A membership's role is read as a list

Under `createAccess` and the plugin, the rules read the organization plugin's `member.role` as Better Auth does, a
list of roles ([A membership's role is a list](/docs/rules#a-memberships-role-is-a-list)). A rule that compares it
with one role name keeps working, and now matches a member who holds that role beside another (`employee,owner` holds
owner). Change these before you upgrade; each is refused when the engine is built, with `ACCESS_POLICIES_INVALID`
and the rule's name:

- `role: { not: "owner" }`: write `NOT: { role: "owner" }`. The old form let `employee,owner` through.
- `role: { in: [...] }`: write `role: { hasSome: [...] }` (any of them), or `role: { equals: [...] }` (exactly that
  set of roles). `role: { notIn: [...] }`: write
  `NOT: { role: { hasSome: [...] } }`.
- `role: "employee,owner"`, a whole stored list: write `role: { hasEvery: ["employee", "owner"] }`. A role name with
  whitespace, a comma, `%`, `_`, `\` or a capital letter cannot be compared at all (`"GM"`: name the role in lower
  case, and store it so).
- A create or update grant that names the membership's role in `fields` and holds a role in the list it
  writes, such as `where: { role: "employee" }` for a manager who hires employees: it would now let the manager write
  `employee,owner`. Name the exact set of roles it may hand out: `where: { role: { equals: ["employee"] } }`. To let
  it hand out anything but some roles, write `where: { NOT: { role: { hasSome: ["owner", "manager"] } } }`.
  `{ equals: "employee" }`, `hasSome`, `hasEvery` and `NOT: { role: { equals: [...] } }` are refused there too.

Writes through Aventara change too. A create or an update that sets a membership's role to anything but the list's
form (role names joined by single commas, none twice, with no whitespace and no capital ASCII letter, or `""`) is
refused with `A4002`: send `"admin,owner"`, not `"admin, owner"` or `"Owner"`. Every update of a membership is
checked on the row it leaves, so on a database without interactive transactions such an update is refused.

### An update that changes a governed field needs a grant that names it

Each field governed for writing that an update changes must be writable by a grant that covers the row both before
and after the update: one that names the field in `fields` (and, for a field a grant's `write.except` locks, one that
does not lock it). Each field is held on its own, so two fields may be written by two grants; the rows in between are
not checked. Before, another update grant whose condition
covered the row could cover it too. If an update your app makes is now refused with
`A4002`, the grant meant to allow it must name the field it changes.

### Plugin order in Better Auth's `plugins`

Better Auth now refuses to start, with `ACCESS_OPTIONS_INVALID` (Access) or `KIOSK_OPTIONS_INVALID` (kiosk), when the
order is wrong:

- With `aventaraAccess()` and `audit`, list `twoFactor()` and `onboarding()` before `aventaraAccess()`. The audit log
  needs to see a sign-in after those plugins have decided it. `createAccess` puts its plugin after the app's itself (only a cookie integration such as `nextCookies()` runs after it).
- List `twoFactor()` before `kiosk()`. With two-factor on, the kiosk used to clear a user's failed PINs as the session
  made at the password step was created, so the password alone could lift a PIN lockout as often as it liked. It now
  clears them once the sign-in's session still stands when the request has answered (after the code with two-factor,
  after the password without it). The kiosk knows `twoFactor()` by its id only: put any other plugin whose after hook
  ends a sign-in's session (another MFA plugin) before `kiosk()` too.

### The audit log's sign-ins

A `sign-in` is logged once the request that made the session has answered with the session still there. With
`twoFactor()` that is at the right code (`/two-factor/verify-totp`, `verify-otp`, `verify-backup-code`), no longer at the
password. Two events are new: `second-factor-pending` (the password was right and two-factor asked for a code) and
`second-factor-failed` (a code refused, with its route, two-factor's reason and the user the challenge is for, or `null`
without one). A refused code used to be a `sign-in-failed`: change an alert or a query that counted those. Refused codes
are folded once a minute per route, reason and user, as anonymous refusals are. A session the onboarding plugin ends in
the same request is no `sign-in` either. The kiosk's `kiosk-device` event gains `reason: "recovered"`.

### Access on the API's own origin, and `crossOrigin`

`access.client.url`, which the framework compiles into the client contract, is now Better Auth's base path
(`/api/auth`) for a fixed `baseURL` or `BETTER_AUTH_URL` too, not `http://localhost:3000/api/auth`. The contract and its
hash no longer name an address, so one web build works at `localhost`, at a LAN address and at the public one.

- An app whose Better Auth has a fixed `baseURL` or `BETTER_AUTH_URL` gets a new client contract hash once. **Regenerate
  the client** (`avclient generate`, or `aventara:prepare` / `aventara-build --client`); until you do, its calls answer
  `A2005`. The prebuilt contracts move too, and `aventara-build --check` flags them. An app with a dynamic `baseURL` is
  unchanged.
- An app whose Better Auth really is on another origin (an auth server of its own) sets
  `createAccess({ crossOrigin: true })` to keep its absolute URL and its hash. It needs a fixed `baseURL`; with a
  dynamic one, or a value that is not a boolean, `createAccess` refuses with `ACCESS_OPTIONS_INVALID`. Without it, an auth
  server on another origin fails closed: sign-ins go to the API's own origin, where nothing answers them.

### A call that only reads is not a till's use

Beside the kiosk plugin, `access.state` takes `readOnly`: the framework's hosts pass `true` for a request decoded as
reads alone (a find, a `POST /_all` of finds alone, `POST /_access/can`), and such a request no longer keeps a till's
session from idling. Before, any method but GET, HEAD or OPTIONS counted, so a till polling finds sent as `POST` never
locked. Writes, transactions, a Next.js Server Component or Server Action call and a request the framework does not place
still count. It needs `@aventara/core`, `@aventara/nest` and `@aventara/next` 1.0.0-rc.19; on an older release give the
Resources a till polls a cache stage (`cache({ for: "user", maxAge: 0 })`) so their finds go as `GET`.

The request state is now `{ me, device }`. Beside the kiosk plugin, `device` is the enrolled device the request comes from
(`{ id, name }`), with or without a session, so a stage reads `ctx.$state.device`; without the plugin it is `null`. Access
needs the matching `@aventara/better-auth-kiosk` (`ACCESS_KIOSK_UNSUPPORTED` otherwise): move them together.

### The kiosk

- **A first run may bind to a browser.** `kioskOf(auth).startBootstrap({ headers, userId })` answers a `Set-Cookie`, and
  only that browser may set the owner's PIN and finish the first run (`bootstrap` option, 15 minutes by default). Every
  bootstrap call throws `KIOSK_OPTIONS_INVALID` inside a transaction: make the account, commit, then start. **With
  `secondaryStorage`, the plugin now refuses to start** (`KIOSK_OPTIONS_INVALID`) unless Better Auth's
  `verification.storeInDatabase` is `true` or you pass `bootstrap: false`. Once a first run finished, or any device was
  enrolled, every bootstrap call answers `403 KIOSK_BOOTSTRAP_CLOSED` for good.
- **`canEnrollDevice` is told more.** Its input is `({ user, session, action, device, request })`: `action` names the
  call (`"enroll-device"`, `"revoke-device"`, `"recover-device"`, ...), `device` the device a revoke or a recovery
  names, `request` the request as Better Auth received it (`undefined` for your server's own call). A callback that
  allowed everything it was asked still does; one that should refuse only some calls can now say which. The new
  `canRevokeDevice({ user, session, device, request })` is optional; key it on `device.id`, never the name.
- **Recovering a revoked till is opt-in.** `POST /kiosk/recover-device` answers `404` (no `code`; `403 KIOSK_SESSION_NOT_ALLOWED` first from a till's PIN session) until you set
  `kiosk({ recoverDevices: true })`. Turned on, a manager's fresh password session re-enrolls a till that was revoked
  for a reused credential, under the same id and name, within 30 days and once. Both `canEnrollDevice` and
  `canRevokeDevice` are asked with the revoked device.
- **`idleTimeout` may be a function**, `({ user, session }) => seconds`, read on every request. What it returns is
  checked each time: outside whole seconds from 60 to 3600 it refuses that request with `500 KIOSK_OPTIONS_INVALID` and
  ends no session, and so does every request from that till until the answer changes (lock, sign-out and the next
  PIN switch included): return a valid number on every path.
- **`kioskOf(auth).pinStatus`** reads, for up to 500 users at once, `hasPin`, `mustChange` and `updatedAt`, never the
  hash. New too: `kioskOf(auth).deviceOf({ headers })` and `GET /kiosk/get-device`.
- **Two instances sharing one `kiosk()` plugin** are refused at start (`KIOSK_OPTIONS_INVALID`) when only one of them
  lists `bearer({ requireSignature: true })`.

### Smaller changes

- On a runtime whose `crypto.argon2` exists but cannot compute (Electron's Node.js), `createAccess` tries one tiny
  computation at start and falls back to `@node-rs/argon2` when it is installed; otherwise it refuses with
  `ACCESS_OPTIONS_INVALID`, saying to install it.
- `ACCESS_REFERENCE_UNREADABLE` no longer warns about a write an unconditional deny refuses (Better Auth's closed tables).

### Known residual

If a device's theft detection and a manager's revocation of the same device interleave in one narrow order (theft
detection removes the device first, and the manager's revocation runs whole before theft detection writes its recovery
record), the record survives, and with `recoverDevices: true` the device can be recovered within its 30 days.
Severity low: the recovery still needs a manager's fresh password session and passes `canEnrollDevice` and
`canRevokeDevice`. `kioskOf(auth).revokeDevice(id)` forgets the record. 1.0.0-rc.8 closes it
([above](#the-kiosks-recovery-race-is-closed)).

## 1.0.0-rc.5 to 1.0.0-rc.6

Access 1.0.0-rc.6 ships beside `@aventara/better-auth-kiosk` and `@aventara/better-auth-onboarding` 1.0.0-rc.6. It is
tested with `better-auth` 1.7.27 (1.7.17 in 1.0.0-rc.5) and `@aventara/core` 1.0.0-rc.17 (1.0.0-rc.16 in 1.0.0-rc.5),
and still works with `@aventara/core` 1.0.0-rc.10 or later. **The `better-auth` range is now
`~1.7.27`, from 1.7.12 on before** (Access, the kiosk and the onboarding plugin): 1.7.12 to 1.7.15 carry the November 2026 advisories fixed in
1.7.16 (among them a critical flaw in the Expo auth proxy and a revoked session that stays valid with `secondaryStorage`
or the cookie cache), and 1.7.27 is the version Access is tested with. `createAccess` refuses an older Better Auth with
`ACCESS_BETTER_AUTH_VERSION`, and the kiosk and the onboarding plugin refuse it when Better Auth starts them
(`KIOSK_OPTIONS_INVALID`, `ONBOARDING_OPTIONS_INVALID`). Move everything in one command, listing the packages your app has (and the
`@better-auth/*` packages you use, at 1.7.27). `@aventara/build` stays in `devDependencies`:

```sh
npm install --save-exact better-auth@1.7.27 @aventara/access@1.0.0-rc.6 @aventara/better-auth-kiosk@1.0.0-rc.6 @aventara/better-auth-onboarding@1.0.0-rc.6 @aventara/core@1.0.0-rc.17 @aventara/nest@1.0.0-rc.17 @aventara/prisma7-adapter@1.0.0-rc.17 @aventara/build@1.0.0-rc.17
# or, with pnpm:
pnpm add --save-exact better-auth@1.7.27 @aventara/access@1.0.0-rc.6 @aventara/better-auth-kiosk@1.0.0-rc.6 @aventara/better-auth-onboarding@1.0.0-rc.6 @aventara/core@1.0.0-rc.17 @aventara/nest@1.0.0-rc.17 @aventara/prisma7-adapter@1.0.0-rc.17 @aventara/build@1.0.0-rc.17
```

Install them together. One by one, npm stops with a peer-dependency error (the new packages need `better-auth` 1.7.27 first), and
`@aventara/core` alone leaves `@aventara/nest`, `@aventara/prisma7-adapter` and `@aventara/build` on the old release,
which fails to type-check (`TS2883`). Nothing else in your code has to change. Access reads a stored organization role
list as Better Auth does, trimmed, as before on 1.7.16 and later. With rc.17, a refusal that depends on the row (no grant covers this row) answers not
found for a row outside the caller's scope or one that does not exist, while a refusal that does not depend on the row (a
field no grant ever writes, an action no grant allows at all) answers `403 A4002` for any row. The release notes from 1.7.20 to 1.7.27 change these things for an app that runs
Access:

- **1.7.20: an `http:` issuer is no longer rewritten to `https:`.** Behind a TLS proxy, set `baseURL` to the public
  `https:` URL, or the issuer in your tokens and discovery documents names `http:`.
- **1.7.21: a throw from `sendVerificationEmail` no longer rejects the sign-up.** To refuse a sign-up, throw from
  `databaseHooks.user.create.before`.
- **1.7.22: `revokeSession`, `revokeSessions` and `deleteUser` expire the session cookie** when they revoke the current
  session.
- **1.7.24: an error from a plugin's hook or endpoint is no longer a generic `500`** when two copies of `better-call`
  are installed. The kiosk's and onboarding's refusals reach the client with their own status and code.
- **1.7.26: a custom `jwt` `adapter.getJwks` runs on every verification.** Cache inside your key store. Access reads the
  keys through `auth.api.getJwks()` and keeps its own five-minute cache.
- **1.7.27: Better Auth prefers the primary `jwks.keyPairConfig.alg` when it signs an ID token, a `/token` JWT or a
  cookie-cache JWT.** Nothing to do in an Access app: `createAccess` installs `jwt()` itself and takes no `jwks` option,
  so it does not run several `keyPairConfigs`. Access verifies a token signed with any of the asymmetric algorithms
  Better Auth's `jwt()` signs with, whose key is in the JWKS.
- **1.7.27: `/sign-in/anonymous` checks the request's origin** and answers `403` outside `trustedOrigins`.
- **1.7.27: `@better-auth/cimd` accepts a `client_uri` on another origin than the `client_id` by default** (1.7.17 refused it). See
  [Registration](/docs/agents-mcp#registration).

## 1.0.0-rc.4 to 1.0.0-rc.5

Access 1.0.0-rc.5 ships beside `@aventara/better-auth-kiosk` and `@aventara/better-auth-onboarding` 1.0.0-rc.5. It is
tested with `better-auth` 1.7.17 and `@aventara/core` 1.0.0-rc.16, and still works with `better-auth` `~1.7.12` and
`@aventara/core` 1.0.0-rc.10 or later. Move the plugins you use to the same release:

```sh
npm install --save-exact @aventara/access@1.0.0-rc.5
npm install --save-exact @aventara/better-auth-kiosk@1.0.0-rc.5
npm install --save-exact @aventara/better-auth-onboarding@1.0.0-rc.5
```

Then run `npx --no-install avaccess skill` again. Nothing in your code has to change; three things differ.

- **A till that sends a session cookie and a `kiosk-device` header** (with signed `bearer()` installed) now reads as
  nobody, as a till on the bearer path did. Before, Better Auth's `400 KIOSK_DEVICE_CREDENTIAL_CONFLICT` escaped the
  request state: a framework route answered `500 A3000`, and `access.client.verbs.me`, `serverClient.$access.me()` and
  the MCP `me` tool rejected. They now return `null`, and the policies refuse the request except on public resources.
- **A framework call with the credential a till's last PIN switch retired**, inside the 30 seconds the kiosk refuses it
  without revoking the device, answers `409 A2013` (concurrent modification: nothing changed, retry) on
  `@aventara/core` 1.0.0-rc.16, where earlier versions answered `500 A3000`. The `409` needs the till's live session
  beside the retired device credential (the new session cookie with the old device cookie, or the new bearer with the
  old `kiosk-device` header). A request that replays the whole old jar, the old session with the old device credential,
  answers `403 A4002` and `/me` answers `null`, because the switch ended that old session. A throw from `principal` or
  `claimsOf` shaped 401, 403 or 409 is read the same way (`A4000`, `A4001`, `A2013`).
- Docs: the native-till CORS sample allows the framework client's own request headers, and an Electron till passes
  `credentials: "omit"` ([A till that is a native app](/docs/kiosk#a-till-that-is-a-native-app-headers)). A till that
  copied the earlier sample should update its CORS answer.

## 1.0.0-rc.3 to 1.0.0-rc.4

Access 1.0.0-rc.4 ships beside `@aventara/better-auth-kiosk` and `@aventara/better-auth-onboarding` 1.0.0-rc.4. It is
tested with `better-auth` 1.7.17 and `@aventara/core` 1.0.0-rc.13, and still works with `better-auth` `~1.7.12` and
`@aventara/core` 1.0.0-rc.10 or later. Move the plugins you use to the same release:

```sh
npm install --save-exact @aventara/access@1.0.0-rc.4
npm install --save-exact @aventara/better-auth-kiosk@1.0.0-rc.4
npm install --save-exact @aventara/better-auth-onboarding@1.0.0-rc.4
```

Then run `npx --no-install avaccess skill` again.

### A till that is a native app (opt in)

A browser till and an Expo till change nothing. A till that is a native app with no cookie jar (a Capacitor or Cordova
WebView, an Electron app's main process, a native HTTP client) can now carry its PIN session in `Authorization: Bearer`
and its device credential in a `kiosk-device` header
([A till that is a native app](/docs/kiosk#a-till-that-is-a-native-app-headers)). To use it:

1. Put `bearer({ requireSignature: true })` (from `better-auth/plugins`) in `plugins` before `kiosk()`. With the
   onboarding plugin the order is `onboarding()`, then `bearer()`, then `kiosk()`. 1.0.0-rc.3 refused `bearer()`
   beside the kiosk outright; now the kiosk refuses it (`KIOSK_OPTIONS_INVALID`) only without
   `requireSignature: true` or when it is listed after `kiosk()`.
2. Answer CORS for the app's origins, allowing the `authorization` and `kiosk-device` request headers and exposing the
   `set-auth-token` and `set-kiosk-device` answer headers, with no credentials.
3. Give the app an origin of its own (never `capacitor://localhost`, `https://localhost` or the server's host), list it
   in `trustedOrigins`, and send it as `Origin` when the app's HTTP stack adds Fetch Metadata (Node's `fetch` sends
   `Sec-Fetch-Mode: cors`). Without it Better Auth refuses a redeem or a sign-in with `403 MISSING_OR_NULL_ORIGIN`.
4. Such a till calls `switch-user` and `enroll-device` itself: `access.client.verbs.switchUser.call` and
   `enrollDevice.call` refuse (`400`) a request that carries its credentials in headers.

### Everything else

- **A signed bearer token is a credential.** With `bearer({ requireSignature: true })` among Better Auth's plugins, on
  the `web` profile and without `audience`, a signed session token in `Authorization: Bearer` now makes the request
  its user's in the framework, kiosk or not. Such a principal is refused every question under origin `agent`. If your
  app lists signed `bearer()`, check that its tokens should reach your rules. Without `requireSignature: true`, a
  bearer token is read only as Access's own token, as before.
- **`KIOSK_DEVICE_BUSY` on SQLite.** A kiosk write SQLite refuses because another connection holds the file now
  answers `409 KIOSK_DEVICE_BUSY` (and `kioskOf(auth)` throws it as Better Auth's `APIError`) instead of a `500`. Retry
  once on it.
- **`ACCESS_POLICIES_INVALID`.** A rule or a guardrail the engine cannot run is refused with an `AccessError` whose
  `code` is `ACCESS_POLICIES_INVALID` (`.contract()`, `.engine()`, `createAccessEngine`, `createAccess`,
  `defineGuardrails`, `policiesHash`). It was a plain `Error` with no code; the messages are the same. Code that
  tells these apart by class or by a missing `code` should read the code.
- **`TS2883` under pnpm with `declaration: true`.** An exported `createAccess` instance with `admin()`, `twoFactor()`
  or `passkey()` fails with `TS2883` (or `TS2742`). Annotate the export with
  `Access<BetterAuthOptions, typeof claims, Governed, Principal>`, which now takes any `createAccess` instance, or set
  `"declaration": false` ([Better Auth's tables](/docs/create-access#better-auths-tables)).
- **`avaccess verify --client`** with a file that is not a `.ts` file inside the project exits `2` (the command could
  not run), not `1`. A script that reads exit `1` as a stale client should treat `2` as a broken call.
- **`access.client.verbs.me.call` no longer counts as a till's use** of its session (the `idleTimeout` timer),
  whatever the method of the request it stands for. A till kept open only by calls to `me` now locks when idle.
- **Fixed, and a reason to move:** with the kiosk and the onboarding plugins together, a till's framework requests
  other than reads answered `500` from about 15 seconds after each PIN switch.

## 1.0.0-rc.2 to 1.0.0-rc.3

Access 1.0.0-rc.3 ships beside two new Better Auth plugins, `@aventara/better-auth-kiosk` and
`@aventara/better-auth-onboarding` (both 1.0.0-rc.3). It is tested with `better-auth` 1.7.17 and `@aventara/core`
1.0.0-rc.12, audited through `better-auth` 1.7.20, and still works with `better-auth` `~1.7.12` and `@aventara/core`
1.0.0-rc.10 or later.

```sh
npm install --save-exact @aventara/access@1.0.0-rc.3
```

### Kiosk mode moved to `@aventara/better-auth-kiosk`

Only for apps that ran `profile: { kind: "kiosk" }`. There is no shim: `createAccess` refuses the old profile with a
sentence that names the plugin.

1. Install the plugin: `npm install --save-exact @aventara/better-auth-kiosk@1.0.0-rc.3`.
2. Move the profile's keys into `kiosk({ canEnrollDevice, idleTimeout?, insecureLan? })` in `betterAuth.plugins`, and
   set `profile` back to `{ kind: "web" }` (or leave it out).
3. `canEnrollDevice` is now asked with Better Auth's rows, `({ user, session })`, not `({ sub, claims })`: read the role
   from `user` (`user.role === "admin"`), or look it up by `user.id` in your own tables ([Kiosk](/docs/kiosk)).
4. Replace the removed names:

   | 1.0.0-rc.2 | 1.0.0-rc.3 |
   |---|---|
   | `AccessKioskProfile` (from `@aventara/access/auth`) | `KioskOptions` from `@aventara/better-auth-kiosk` |
   | `AccessKiosk` | `KioskOperator` |
   | `AccessKioskDevice` | `KioskDevice` |
   | `AccessProfileOptions<C>` | `AccessProfileOptions` (no type parameter) |
   | `access.kiosk.listDevices()`, `access.kiosk.revokeDevice()` | `kioskOf(access).listDevices()`, `kioskOf(access).revokeDevice()` |
   | `access.api.kioskSetUserPin({ body: { userId, pin } })` | `kioskOf(access).setUserPin(userId, pin)`; the PIN it sets must be changed at the till before it opens a session |

5. The tables are renamed: `accessKioskDevice`, `accessKioskPin`, `accessKioskLockout` and `accessKioskRetiredSecret`
   become `kioskDevice`, `kioskPin`, `kioskLockout` and `kioskRetiredSecret`. Keep your table names with the plugin's
   `schema` option (`schema: { kioskDevice: { modelName: "accessKioskDevice" }, … }`) or rename them. Either way run
   Better Auth's migration: `kioskPin.mustChange`, `kioskDevice.enrollmentCodeId` and the `kioskDeviceEnrollmentCode`
   table are new. Off Prisma's adapter, name the new table in `resources.authTables`.
6. Start Better Auth before your server listens: `await access.api.ok()`. The kiosk now refuses the Better Auth
   options that break a device-bound session when Better Auth builds its context, with `KIOSK_OPTIONS_INVALID`, no
   longer when `createAccess` is called. `serve()` and `avaccess serve` do this themselves and refuse to start.
7. With your own `emailAndPassword.password` hook, give the plugin a `pinHasher` that reads Access's argon2id PIN
   hashes as well as your hook's, or set every PIN again. Without a hook of your own nothing changes.

Enrolled devices keep working: the device cookie, the credentials, the session fields and the routes are the same, and
the framework's `$access` kiosk verbs still reach them through Access.

### Everything else

- **Rules follow Prisma's `where`.** Each rule matches what Prisma's `findMany({ where })` returns for it. In
  1.0.0-rc.2, `can` read `NOT` over a NULL field, and `NOT` over a relation whose row is missing, as matching, while
  Prisma's query (and so `scopeOf`) did not. A grant `{ NOT: { status: "DRAFT" } }` no longer allows a post whose
  `status` is NULL, and a deny with it no longer refuses one. `notIn: []` now matches every row, NULL included. To
  cover NULL, say so: `{ OR: [ …, { status: null }] }`. Run `avaccess generate` again in a service with a generated
  client: `avaccess verify` now refuses a client another Access version wrote.
- **A `null` inside `in`/`notIn`, or an empty condition below a rule's root, is refused.** A pinned registry revision
  that holds one now fails on `avaccess pull`, `generate` and `verify`, and an engine built from it refuses to start.
  Before you upgrade a service, fix the rules where they are authored (`{ OR: [{ status: { in: [ … ] } }, { status:
  null }] }`, or remove the empty condition), push, and pull the new revision.
- **Better Auth.** Access is tested with 1.7.17, and audited through 1.7.20. On Better Auth 1.7.12 to 1.7.15 it still refuses an organization
  plugin without `requireEmailVerificationOnInvitation: true` (Better Auth's advisory GHSA-fmh4-wcc4-5jm3, fixed in
  1.7.16).
- **The registry refuses Better Auth's memory adapter** (and a configuration with no `database`) with
  `ACCESS_OPTIONS_INVALID` when Better Auth starts. Run the registry on a real database. Tables you made by hand need
  the unique indexes the migration creates.
- **Set `transaction: true` on Prisma's or Drizzle's adapter** for an Access server that runs the registry, so a push
  refused partway keeps nothing it had claimed.
- **The audit log has new columns** with `audit: true` (`codeId`, `deviceName`, `approvalId`, `requesterId`, `subject`,
  `expiresAt`, beside `deviceId` and `previousUserId`): run Better Auth's migration (`npx auth@~1.7.27 generate` or
  `npx auth@~1.7.27 migrate`).
- **Revoked and rotated keys** keep a `retired:<row id>` value in place of `null`. Nothing to migrate.
- **The onboarding plugin** is new. Access finds it in `betterAuth.plugins` by its id. Off Prisma's adapter, name its
  tables (`onboardingStep`, `onboardingAttempt`, `onboardingInvite`) in `resources.authTables`
  ([Onboarding](/docs/onboarding)).
- **The agent skill** is written by `npx --no-install avaccess skill` now, not copied out of `node_modules`.

## 1.0.0-rc.1 to 1.0.0-rc.2

Access 1.0.0-rc.2 refuses numeric user ids. An app made with `aventara new` 1.0.0-rc.11 or earlier has `User.id` as an
`Int`, and 1.0.0-rc.1's README told it to set `generateId: "serial"`. Such an app refuses to start
(`ACCESS_OPTIONS_INVALID`) until it moves to string ids:

1. Remove `advanced.database.generateId: "serial"` from the `betterAuth` block.
2. Make `User.id` a `String` (`id String @id @default(cuid())`), with every id and reference to it in Better Auth's
   tables, Access's tables, and your own models (`Note.authorId Int` becomes `String`). `aventara new` 1.0.0-rc.12
   scaffolds it this way already.
3. Map the principal with `id: sub` where it was `id: Number(sub)`, and type it `id: string` where your policies file
   has `id: number`.
4. Migrate the data, not only the schema: each id and foreign-key column becomes text, each row keeping its id as a
   string (`1` becomes `"1"`).
5. With Better Auth's OAuth provider, revoke the refresh tokens it issued while on numeric ids.
6. With kiosk mode on numeric ids, a PostgreSQL `uuid` id column or a MySQL `_ci` collation, have your users set new
   PINs: under those, a PIN's failure counts could be got round.

Two more changes to check:

- **Mount NestJS and Express with the client's address.** `toNodeHandler(access)` alone hands Better Auth no client
  address, so in production its rate limit put every client in one bucket. Add `clientAddressed` before the handler
  ([Hosts](/docs/hosts#nestjs)). On Next.js, run `next start` behind a proxy that overwrites `X-Forwarded-For`; on
  Vercel there is nothing to do. Run production with `NODE_ENV=production`.
- **The `betterAuth` block is copied and frozen** when `createAccess` is called. A change you make to your block
  afterwards no longer reaches Better Auth; make it before.
