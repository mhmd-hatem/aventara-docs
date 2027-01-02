---
title: Changelog
description: User-facing changes in each Aventara release, newest first.
order: 90
section: about
---

# Changelog

`1.0.0-rc.0` was the first release candidate, `1.0.0-rc.1` the second, `1.0.0-rc.2` the third, `1.0.0-rc.3` the fourth, `1.0.0-rc.4` the fifth, `1.0.0-rc.8` the sixth, `1.0.0-rc.9` the seventh, `1.0.0-rc.10` the eighth, `1.0.0-rc.11` the ninth, `1.0.0-rc.12` the tenth, `1.0.0-rc.13` the eleventh, `1.0.0-rc.14` the twelfth, `1.0.0-rc.15` the thirteenth, `1.0.0-rc.16` the fourteenth, `1.0.0-rc.17` the fifteenth, `1.0.0-rc.18` the sixteenth, `1.0.0-rc.19` the seventeenth, `1.0.0-rc.20` the eighteenth, `1.0.0-rc.21` the nineteenth, `1.0.0-rc.22` the twentieth, `1.0.0-rc.23` the twenty-first, `1.0.0-rc.24` the twenty-second, `1.0.0-rc.25` the twenty-third and `1.0.0-rc.26` is the twenty-fourth (`1.0.0-rc.5`, `1.0.0-rc.6` and `1.0.0-rc.7` were never published); the releases before them are pilots, and a pilot's API could change. A release candidate changes the API only to fix what testing finds. Pin exact versions. All `@aventara/*` packages are released together at one version. Each package also ships this history for itself as a `CHANGELOG.md` beside its README.

## 1.0.0-rc.27 (unreleased)

Aventara's products get fixed slots in a new `extensions` key, and the access provider moves there; the server half of cache-first reads; every route derives the caller first. Upgrading from 1.0.0-rc.26: see [Upgrading](/docs/upgrading#from-100-rc26-to-100-rc27).

**Breaking**

- The access provider moves from the root `access` key to `extensions.access`. A root `access` is a type error and is refused at startup (`CONFIG_MOVED_PROPERTY`, "access moved in 1.0.0-rc.27: use extensions.access"); there is no alias. The ClientContract and its hash do not change. Diagnostics about the provider name `extensions.access.…`, and so do the hosts' refusals of a `state` option beside it.

**New**

- `extensions: { access, ward, realtime }` ([Extensions](/docs/extensions)): an access provider (`AvAccessProvider`), an admission provider such as Aventara Ward (`AvAdmissionProvider`: an `observer` that admits and observes, and a `seed` around each request's state) and a realtime provider such as Aventara Realtime (`AvRealtimeProvider`: an `observer` told commits, and its `client` data). Root only and closed. A slot's observer runs after your `observers`, and may not also be listed there. Each slot may hold `bind`, `flush` and `close`; `flush` and `close` take the framework as an optional argument.
- NestJS and Next.js start the slots before the first request (NestJS while it builds the application; Next.js in `ready()` and on every serving path, never during `next build`), seed each request's state through `extensions.ward`'s `seed`, flush after each request on Next.js (through `after()`), and on NestJS quiesce before the HTTP server drains and close after it. A failed start answers `A3000` and is retried after 1 s, doubling up to 30 s.
- `AvExtensionDiagnostic` (`kind: "extension"`): a slot's failed start, flush, close or shutdown quiesce, with the slot and the phase, code `A3000` and no `origin`.
- With `extensions.realtime`, the ClientContract gains a `realtime` section (live reads narrowed to what the client layer advertises), and a generated client carries `AvLive`: live reads (`avLive.<Resource>.find.<variant>(args, { onData })`) and rooms (`avLive.room(type, { id })`). Without it, nothing changes.
- `cachePartition: { secret, identify? }` ([Configuration reference](/docs/config-reference#cachepartition)): the server half of cache-first reads. Each answer names the caller's cache partition in `Aventara-Cache-Partition` and the `__Host-av-cache-partition` cookie ([HTTP protocol](/docs/http-protocol#the-cache-partition)). Inert until clients generated with `cacheFirst` (1.0.0-rc.28) read it; its wire may change before 1.0. `AvProtocol.cookies` and `AvProtocol.headers.cachePartition` name them ([Protocol API reference](/docs/protocol-api-reference#avprotocolcookies)).
- `AvAccessProvider` gains `cacheIdentityOf` and `sessionCookieNames`; `AvDiagnostic` gains the `cache-partition` arm, which carries no `code`.
- A policy engine's `can` is told a live re-run (`within: { kind: "live", subscription }`), and `live: { subscription, audit: true }` marks one for audit.
- `aventara new` and `aventara init` write `app.enableShutdownHooks()` into `main.ts`; the scaffold's `PrismaService` disconnects in `onApplicationShutdown`.

**Changes in behaviour**

- Every route derives the caller before it validates the request: a throwing `principal` answers `A3000` even on an invalid request, and observers see the principal on validation refusals.
- A field's `regex` and named formats run only when the value breaks no bound; a list's `minItems` and `maxItems` are judged before its entries. Refusals carry the bound's issues only.
- `framework.transaction` no longer takes `live` in its type.
- NestJS writes a protocol answer's cookies beside your middleware's, never replacing them; on Fastify a hook's cookie no longer replaces one set on Node's response. Repeated `Cookie` headers are joined with `"; "`.
- Next.js: two `Aventara()` instances each register their `@/aventara/universal` path, keyed by `api`; a second instance whose access provider declares verbs is refused at `ready()`. Under `next build`, a prerendered page's seeded `avClient` call is refused before the framework or its adapter is built (`avClient.all` excepted), and a universal call says it met a prerender.
- Next.js: an `avClient` call whose state fails with neither a refusal nor an `AvError` rejects with the `AvError` of `A3000`, as a route answers it.

**Fixes**

- `uniqueItems` on entries nested thousands of levels deep refuses with `A2004` instead of a `RangeError`.
- Under a policy, a nested to-one `$update` or `$delete` on a compound-identifier target that finds no readable linked row says so in its `A4002` message.
- Prisma 7 adapter: on Vercel, the Prisma major is read from the client instance when `@prisma/client/package.json` is not shipped; a `--client` directory no generator writes to is named first in the existence-gate error.
- Checking a `json` value against `maxJsonDepth` is faster on very deep values.
- The CLI's agent skill shows a to-many relation's page options inside the `include` or `select` list.

## 1.0.0-rc.26

The current release, published under the `rc` dist-tag (install with `@rc`). Every list read now reads one page; three fixes for writes under a policy; operation observers; the MCP endpoint can check a token's audience. Upgrading from 1.0.0-rc.25: see [Upgrading](/docs/upgrading#from-100-rc25-to-100-rc26).

**Security**

- For policy engines you wrote yourself (Aventara Access is not affected): through a `NOT` over a to-one relation, a write could reach a row a read refuses, when the related row's compared field is NULL. Such a scope now holds in every operation. This is the known issue listed under 1.0.0-rc.25. Every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.25, is affected, on SQLite and PostgreSQL.
- Under a policy, a refused upsert, `$connectOrCreate` or nested `$upsert` could tell the caller that a row it may not read exists: a hidden key and a free key the caller may not create were refused with different messages. Such a write now refuses with one message: `The policy does not allow this request on that row.` Where the caller may create there, a free key still succeeds and a hidden key is still refused (see [Upgrading](/docs/upgrading#upsert-and-connectorcreate)).
- Under a policy, a nested to-one `$update` or `$delete` on a related row the caller may not read answers `A2003` whatever its `where` says, as a `where` that matches no row does. Before, `A4002` or `A2003` told the caller what the row held. A relation filter in a nested `$update`'s or `$delete`'s `where` now sees only the rows the caller may read.
- MCP: new option `mcp.authorization.resource` (and `audiences`). With it, a token whose `aud` does not name the endpoint is refused. Without it nothing changes, and the endpoint warns once at startup (`AV_MCP_RESOURCE_UNSET`). `verify` returning `false`, `0` or `""` now refuses the token.

**Changes in behaviour**

- A `find.many` without a `limit` reads a page of `maxListLimit` rows (`250` by default), and a to-many relation in a `select` or `include` without one reads a page of `maxListLimit` related rows per parent row. Before, both read every row that matched. This holds on every layer, server code included. A `limit` above `maxListLimit` is still refused (`A2009` / `V1014`).
- A layer that keeps a to-many relation readable but exempts its pagination is refused at startup (`CONFIG_INVALID_VALUE`).
- A write-side field stage (`compute.create`, `compute.update`, a field pipe, a guard or a validator) on a field hidden at the root is refused at startup (`CONFIG_INVALID_VALUE`). It never ran.
- A caller who writes a relation whose reference field a `compute` stage fills gets `422` (`A2004`, `V1012`), not `500` (`A3004`).
- A pipe's output is held to the `maxListLimit` of the layer the call runs on, not the root's.
- Under a policy: a condition that compares a `json` field with a value deeper than the root's `maxJsonDepth` (default `64`) answers `500` (`A3000`), and the database is not queried. Before, it was sent at any depth. Raise `limits.maxJsonDepth` at the root, or flatten the value in the rule.
- Under a policy: a `NOT` over a to-one relation whose condition has no NULL-safe form is a server error (`A3000`). A list field compared as a list, a field that is never NULL, an empty list (`in: []`, `notIn: []`) and a `Json` field compared whole now work inside `every`, `none` and `NOT`, where some of them were `A3000`.
- The message for a `limit` set to `undefined` reads `limit must not be undefined: leave the key out for the default.`

**Added**

- Operation observers: the root option `observers`, each with any of `admit`, `observe` and `committed`, and `observerHeaders`. New types `AvOperationObserver`, `AvAdmitFacts`, `AvAdmitVerdict`, `AvRateLimitHeaders`, `AvOperationOutcome`, `AvCommitEvent`, `AvCommittedChange` and `AvWithin`. See [Operation observers](/docs/operation-observers).
- An `A2015` answer over HTTP carries `Retry-After` and the `RateLimit` fields when the refusal gives them.
- The execution option `live: { subscription }`, for server code that re-runs a live subscription's read.
- A policy engine's `hosted` is told `limits: { maxBooleanNodes, maxNestingDepth, maxJsonDepth }`, the root's limits, so it can refuse an oversized rule at startup.
- The generated client refuses a `limit` above the client contract's `maxListLimit` before it sends the call. MCP's `find` and `transaction` tools state the page size.
- `verify` gets a second argument, `AvMcpTokenContext` (`{ resource }` when `resource` is set, `{}` otherwise).
- The Prisma 7 adapter reads a paged relation under any number of parent rows, in chunks under the driver's parameter limit.
- `aventara new --skip-git`, and `aventara new` inside a git repository, write Nest's `.gitignore` followed by Aventara's lines.

**Known issues**

- Three remain, all on PostgreSQL only. See [Known issues](/docs/upgrading#known-issues) for each one and its way around.

## 1.0.0-rc.25

Two security fixes in how a policy decides which rows a scope or a field grant covers. Upgrading from 1.0.0-rc.24: see [Upgrading](/docs/upgrading#from-100-rc24-to-100-rc25).

**Security**

Both need a `policy` or an `access` provider in the configuration. Every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.24, is affected, on SQLite and PostgreSQL.

- A row whose field is `NULL` where a scope or a field grant reads that field is now outside that scope or grant, as a row with any other value outside it already was. This is the known issue listed under 1.0.0-rc.24. Before, such a row went through: it could be updated, deleted, linked, unlinked or read, through nested writes, field grants, to-one reads and to-many filters such as `every` and `none`, and through a `Json` path on PostgreSQL.
- With a policy engine you wrote yourself: a scope answered as `{ OR: [] }` (meaning "no row"), or as an `AND` holding one, now keeps that meaning. The database dropped it inside the `AND` that joins a scope to a request's filter, so a filtered read returned every matching row and `update.count({ where: {} })` wrote every row. Aventara Access is not affected: it answers "no row" with `false`.

**Changes in behaviour, under a policy**

- A filter on a field the caller may read on some rows only now matches only the rows where it may read that field. Before, the whole request was refused (`A4002`).
- A scope, a grant or an `exists` question with an empty part inside an `OR` or a `NOT` (`OR: [{}]`, `NOT: {}`, an empty `AND` there) is refused as a server error (`A3000`).
- A to-many condition on a `Json` path or a list field under a `NOT`, or as `every` or `none`, in a scope or grant is refused as a server error (`A3000`). As a plain `some` it still works.
- A row with a `NULL` where the scope or grant reads a field is outside it. To let such rows in, say so: `OR: [{ deskId: { equals: "one" } }, { deskId: null }]`.
- `NOT: { NOT: { OR: [] } }` matches no row.

Each check is still one statement, a filter on a per-row-readable field runs no check before the query, and the entries of one nested write that share a scope are checked together, 200 per statement. A few conditions with no form that is never unknown cost more, and a Resource with no primary identifier or no `find.many` has those checks refused. See [Upgrading](/docs/upgrading#from-100-rc24-to-100-rc25).

**Known issues**

- Security, for policy engines you wrote yourself (Aventara Access is not affected): through a `NOT` over a to-one relation, a write can reach a row a read refuses, when the related row's compared field is NULL. Name the NULL inside the relation filter: `{ NOT: { author: { OR: [{ name: { equals: "ann" } }, { name: null }] } } }`. Fixed in 1.0.0-rc.26.
- A policy condition on a `Json` field inside a to-many `every` or `none`, or under `NOT` (an Access deny included), answers `A3000` on every request to that Resource. It fails closed; nothing leaks. Test a non-`Json` field there, or write the rule as a plain `some`. Fixed in 1.0.0-rc.26 for a whole-value comparison; a `Json` path there stays refused.
- Three more remain, all on PostgreSQL only.
- See [Known issues](/docs/upgrading#known-issues) for each one and its way around.

## 1.0.0-rc.24

Nine security fixes for writes under a policy; with a policy, one request changes a record in one place; a record may mix reference fields and relation links; and a one-to-one link no longer takes its target from another row. Upgrading from 1.0.0-rc.23: see [Upgrading](/docs/upgrading#from-100-rc23-to-100-rc24).

**Security**

All nine need a `policy` or an `access` provider (Aventara Access included) in the configuration. Policies arrived in 1.0.0-rc.4; each fix says which releases it affects.

- **A nested write's filter could reveal a field the caller may not read (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** A top-level `where` on such a field was refused, but the same filter inside a nested `$update` or `$delete` ran, and which rows changed told the caller what the field holds. Repeated, that could read a session token one character at a time. The unique selector of a nested `$connect`, `$disconnect`, `$set`, `$connectOrCreate` or `$upsert` had the same gap. All of them are now held to the caller's read grant.
- **A relink from the parent's side skipped the reference field's write rules (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23, whether the reference field is visible or the root configuration hides it).** With a policy that lets no caller write `Note.campaignId`, updating it directly was refused, but `Campaign.update.unique` with `notes: { $connect: [{ id }] }` moved the note to another campaign. A caller allowed to update rows could move a row, such as a session or an account, to another user this way. Such a link now needs the same write grant as the field itself.
- **A nested `$update` or `$delete` could reach rows outside the caller's scope (1.0.0-rc.10 to 1.0.0-rc.23).** Inside a to-one nested `$update` of a Resource the engine lists in `afterChecks`, a to-many `$update` or `$delete` changed or removed every linked row, rows the caller may not change or read included. In Aventara Access, an ordinary update grant such as `where: { userId: me.id }` is enough.
- **An upsert could run a branch the policy had not checked (1.0.0-rc.23 and earlier, PostgreSQL).** A caller who deleted its own row during the call had the create branch run unchecked, and could move a row it may not read. Only the checked branch is now sent to the database.
- **A nested create could leave a row the policy never checked (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** A caller allowed to update a campaign could store a note it may not create with `notes: { $create: [note], $set: [] }`, or by a `$delete` beside a `$connectOrCreate` of the same key, or through a one-to-one's `$create` whose record holds a `$connectOrCreate`. It could also write fields it may not with a `$connect` and a `$upsert` of one row, and change a row it may not through two `$upsert` entries of one row. A request that changes one record in two places is now refused, and a write whose created rows cannot all be found is rolled back.
- **A nested write could change a row the policy was not asked about (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** An entry that names its row by another unique key (`{ where: { slug } }`, `$connect: [{ email }]`) was checked for the row that had the key before the write. A `$upsert` list that renames two rows, or another request that does, put another row under it, one the caller may not read included. Engines that list the Resource in `afterChecks`, as Aventara Access does for grants with a condition, refused such a list, but not the other request. The write now names each row by the identifier the policy checked.
- **An interceptor that answers for a failed write could save it unchecked (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** With `try { return await next(); } catch { return fallback; }` around a write under a policy, a write that failed after it had changed the row left that change in place. For example: a nested write that fails on the way; on SQLite, an `include` whose filter the database refuses after the update ran; a check after the write that could not be asked. `create.one`, `update.unique`, `update.first` and `upsert.unique` could store a value the policy refuses, with or without nested writes. Now, with a policy, every failure of the write is the call's answer whatever the interceptor returns, a conflict (`A2008`) included, and nothing is saved. This changes what an interceptor can do: with a policy, it can no longer turn a failed write into a success. It still sees the error, and filters still map it. Until you upgrade, rethrow errors of writes in such interceptors.
- **A one-to-one link could unlink another row the policy never checked (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** A link from the side that holds a one-to-one's reference (`badge: { holder: { $connect: { id } } }`, where `holderId` is unique) took the target from the row that held it: Prisma first set that row's `holderId` to `NULL`, and nothing checked whether the caller may change that row, or even read it. A `$connectOrCreate`, and a create that links the same way, did too. Such a link now writes nothing: it answers `A2008` when the caller may read the row that holds the target, and `A4002` when it may not (or `A2008` there too where the reference is required).
- **An `update.first` could store a change the policy refuses (1.0.0-rc.19 to 1.0.0-rc.23).** When its data also held a nested write or a many-to-many link that found no row, the call answered `null`, the checks after the write were skipped, and the rest was saved. A caller allowed to update its own rows could give one to another user. Until you upgrade, hide `update.first` from remote callers on every Resource that offers it, not only those with a condition in their rules, because a parent record can write the restricted one. List it under `client.exemptions.resources` for each Resource. If your `agent` layer has `extends: "application"` or `extends: "root"`, add the same exemptions there too, because it does not inherit the client's. With `exposed: false`, grant `update: ["unique", "many"]` instead. Callers use `update.unique` with the same filter beside the identifier; the contract hash changes, so regenerate your clients. Do not pass a caller's data to `update.first` in your own server code either.

**Known issues**

- Five issues are known in this release, two of them security issues under a policy: a row whose field is `NULL` where a scope or per-row grant tests it, and a policy engine whose `scopeOf` answers `{ OR: [] }` for "no rows" (Aventara Access is not affected). See [Known issues](/docs/upgrading#known-issues) for each one and its way around. 1.0.0-rc.25 fixes the two security issues.

**Breaking, with a policy**

- One request may change a given record in one place. Two nested entries that may change the same record answer `A2004` before anything runs, with the `V1012` issue at the second entry naming the first. Two entries are accepted when the request shows that they change different records: both name their record by the same unique key, with different values. Two `$connectOrCreate` of one new record worked in 1.0.0-rc.23 and are refused now. See [Relations and nested writes](/docs/relations-and-nested-writes#with-a-policy-one-request-one-place-per-record).
- `update.many` and `update.count` take no nested write: use `update.unique` for each row. The Prisma 7 adapter offers none there, so such a call answers `A2004` (`V1006` at the relation) with or without a policy; with an adapter that offers one, a policy refuses it with `A4002`.
- A nested entry that gives its row another primary identifier answers `A4002`, and so does a write that changes a field related records hold in their own primary identifier (a `Line` whose identifier is `[folderId, position]`, beside a nested write of the folder's lines). A write that changes its own row's primary identifier, or another key that rows refer to, beside a nested `$update` of the rows that refer to it through that relation is applied. Change the identifier in a step of its own.

**Policies**

- A reference field the root configuration hides is held to the write rules too. An engine that answers `fieldsOf({ access: "write" })` with a list of names must include such a field for links through its relation to be written.
- Where the caller may write a reference field on no row, a to-one `$create` on the back end of a one-to-one runs when nothing is linked and is refused when anything is. `$connectOrCreate` and `$set` are refused whether or not they would change a row; use `$upsert`.
- A reference field a write sends names its target by that row's fields, so those fields are held to the caller's read grant, except for a Resource the engine lists in `unheld`.
- A bulk create whose records link or create related rows is refused with `A4002`. The Prisma adapter never accepted one.
- A transaction step whose `where` holds a `$ref` no longer fails with `A3001` when the caller may read or write a field it names on some rows only. The step runs when its other conditions keep it within the allowed rows, and is refused with `A4002` otherwise.
- An upsert whose row another request creates or deletes meanwhile answers `A2008` or `A2003`, with nothing written: send it again.
- `update.first` with a nested write checks the one row it updates. If that row is deleted or changed meanwhile, it answers `A2003`, not `null`, except where the data changes only the row's own fields and the many-to-one links it holds itself.

**Writes**

- A record may write one relation through its reference field and another as a relation (`authorId` beside `category: { $connect }`), at create, at update and in nested writes. Aventara writes each reference as a link just before the database call, after guards, pipes and policy checks. Such a record answered `A2004` (`V1012`) when the caller sent it, and `A3004` when a `compute.create` filled the reference. A reference to a row that does not exist answers `A2003` there. The records of one nested `$create` list may mix the two forms as well.
- A reference that cannot be written as a link (a one-to-one on the side that holds it, `null` at create, a field two relations share, part of a composite reference, a record that also sends an autoincrement `id`) is still refused in a mixed record: `A2004` with `V1012` when the caller sent it, `A3004` when a server stage wrote it. The `A3004` diagnostic now says which check failed.
- A one-to-one link from the side that holds the reference (`badge: { holder: { $connect: { id } } }`) no longer takes the target from the row that holds it. It answers `A2008` and writes nothing, as writing `holderId` itself does. Before, the other row's reference was set to `NULL` without a check. Under a policy, a holder the caller may not read answers `A4002`, or `A2008` when the reference is required. Under a policy, a nested `$create` list in which one record links a one-to-one as a relation and another writes a one-to-one's reference field answers `A2004`. See [Relations and nested writes](/docs/relations-and-nested-writes#create-and-link).
- An update that fails because a row is missing no longer leaves part of itself written. `update.unique` on SQLite (1.0.0-rc.13 to 1.0.0-rc.23) kept a related row it had created, and a many-to-many `$connect` or `$set` naming a missing row kept the rest of the write (`update.unique` on SQLite; `update.first` on both databases from 1.0.0-rc.19, which answered `null`). Both now answer `A2003` with nothing written.
- With Prisma 7.10.1, a `$create` on the back end of a one-to-one, in an update, stored the new row without its link when that record held a `$connectOrCreate`. It is linked now; rows stored that way before stay unlinked. Other Prisma 7.10.1 issues and their ways around: [Known Prisma 7.10.1 issues](/docs/relations-and-nested-writes#known-prisma-7101-issues).
- With a policy, a write that changes a key rows refer to now applies a nested `$update` of those rows through that relation. From 1.0.0-rc.10 to 1.0.0-rc.23, where the engine listed the related Resource's update in `afterChecks`, the key change was stored and the nested `$update` was not, with `A1004`. Where the engine lists it, a nested `$update` of rows that refer to the changed key through another relation, or beside a key changed to a value the write does not state, is now refused with `A4002`: change the key in one request and send the nested `$update` in a second one. A few such writes that were stored correctly before are refused too (see [Upgrading](/docs/upgrading#from-100-rc23-to-100-rc24)).
- An empty `select: []` is refused as the caller's error, `A2004` with `V1008`, instead of failing with `A3001` (or, on `update.*` and `upsert.unique` under a policy, writing and answering `{}`). An empty `include` is still accepted.

**CLI and Next.js**

- `aventara new --host next` and `aventara init` in a Next.js project add the files `aventara:prepare` writes to ESLint's `globalIgnores`, so `npm run lint` passes on a new project. When create-next-app picked Biome, `prisma.config.ts` and `src/prisma.ts` are written as Biome formats them, and `!.claude/skills/aventara` is added to `files.includes` in `biome.json`. A config the CLI cannot edit safely, or a workspace root's, is left as it is, and the lines to add are printed.
- The scaffolded route file and `src/aventara/server.ts` say in their comments that the route serves the client layer to any caller, so a check that must hold for those callers belongs in the client layer's guards or the policy.
- `AVENTARA_NEXT_VERSION`, which picks the create-next-app version, is documented ([CLI reference](/docs/cli-reference#aventara-new---host-next)).

**Agent skills**

- The skills are corrected: `include` takes a list and never goes with `select`, a Next.js app imports the named export `avClient`, a compound unique key is written flat, and a Resource's `fields` exemption takes `"read"` or an object. The server skill names the one-place rule and what an interceptor cannot answer for.
- New recipes: one after hook shared by two operations, a value only the server writes, an idempotent create, checks that hold on every call in Next.js, a browser that sends no cookies, scripts in a Next.js app, and two apps over one Prisma schema.

## 1.0.0-rc.23

The discovery artifact and `config-facts.generated.ts` each get a types file beside them, so a project with `declaration: true` builds at any schema size; SQLite's busy error through better-sqlite3 answers `A2013`; and a `ctx` write whose outcome is unknown costs the request its `A2013`. Upgrading from 1.0.0-rc.22: see [Upgrading](/docs/upgrading#from-100-rc22-to-100-rc23).

**Generated files**

- The discovery artifact now builds with `declaration: true` (the NestJS scaffold's setting) at any schema size. A large schema (81 models, a 1.47 MB artifact) failed `tsc` and `nest build` with TS7056 at `discoveredModel`. The generate step now writes each part's type out, into a second file beside the artifact: `<name>.types.ts` (`discovery.artifact.types.ts` in a scaffolded project). The artifact imports it with `import type`, so tools that run TypeScript directly (jiti under `aventara:prepare`, tsx, Node's type stripping) never read it, and loading the artifact takes as long as before. `AvModel` is still exported by the artifact, with the same type; the other names in the types file are internal to the two files. Commit or ignore the two files together. An artifact written by the previous version still loads; run `aventara:prepare` to rewrite it.
- The generate step refuses to write the types file over a file it did not write (one without its generated banner), naming it; its own file checked out with CRLF line endings (`core.autocrlf=true`) is still its own and is rewritten. For `@aventara/prisma7-adapter/generate`: `PrismaGenerateResult` gains `typesFile` and `typesSource`, and a custom `PrismaGenerateToolchain.writeArtifact` is called for both files, the types file first.
- `config-facts.generated.ts` builds with `declaration: true` at any size too: `aventara-build` writes its type, and `AvConfigFacts`, into `config-facts.types.generated.ts` beside it, which it imports with `import type` and re-exports `AvConfigFacts` from. `AvConfigFacts` is unchanged under `strictNullChecks`. `aventara-build --check` checks both files, names both when they are up to date, and fails until `aventara:prepare` runs once after the upgrade.
- A reason written into a generated file's comment ("Not read: …") no longer ends the comment early when it holds a carriage return, U+2028 or U+2029.

**Errors and transactions**

- Apps on SQLite through better-sqlite3 (`@prisma/adapter-better-sqlite3`) now get `A2013` (409, "retry") for a busy database where they got `A3001` (500): a statement that waited for another connection's write lock past the driver's busy timeout never ran, so nothing was saved. The adapter reads Prisma's `P1008` (`P2010` for a raw `$sql` statement) with an `originalCode` starting `SQLITE_BUSY`, so a filter needs no `SQLITE_BUSY` rule of its own. A bare `P1008`, PostgreSQL's socket timeout and a closed connection (`P1017`) stay `A3001`, because their write may have committed. On D1 a busy error is not read and stays `A3001`.
- A write a stage makes through `ctx` outside any transaction now counts as saved when it fails in a way that may have saved it: a `ctx` call or `ctx.$sql` statement outside any transaction that fails `A3001` or `A3002` (counted even when it wrote nothing), or a `ctx.$transaction` whose `COMMIT` fails (`A3002`) after its work resolved. Before, a stage that caught such a failure and carried on left the request free to answer `A2013` ("nothing was saved") when a later write conflicted, though the first write may have been saved with only the reply lost. A refusal the Adapter classified (such as `A2008`), a `ctx.$transaction` whose work threw and one that never opened still leave `A2013` open. The error catalog's `A2013` entry says so ([Error codes](/docs/error-codes#a2013)).
- `AvCause.details` documents what is sent: plain JSON data of at most 1,000 characters and 16 levels. Anything else drops the whole value, and only the `diagnostics` sink is told, so send an amount as a string. Behaviour is unchanged.
- The Prisma adapter's README says which failures a filter may answer as a busy database with `A2013`: `P2034` and PostgreSQL's `40001`, `40P01` and `55P03`, never `P1008` or the `SocketTimeout` kind.

**Agent skills**

- The agent skill and the client skill say where a list's `limit` cap comes from: the client layer's `maxListLimit` for a client call, the agent layer's own (else the one of the layer it `extends`) for an MCP agent; the cap holds on a to-many relation in a `select` or `include` too, and bounds only a `limit` you send.
- The stages reference says where each stage runs in a transaction, how to check an approval that depends on an amount the server recomputes (consume it inside the transaction with a compare-and-set write), and that a Resource transaction interceptor calling `next()` twice answers `A3002`. The CLI's README and skill list the two new generated files.

**Internal**

- Duplicated constants and guards inside a package now have one copy, and internal modules export less. No change in behaviour or public API; every entry point exports what it did, and the generated client is byte for byte the same.

## 1.0.0-rc.22

A `ctx` call made after its request was answered is refused, `$access` offers the verbs your access provider declares, and `aventara-build` refuses an `@aventara/core` of another version. Upgrading from 1.0.0-rc.21: see [Upgrading](/docs/upgrading#from-100-rc21-to-100-rc22).

**Stages**

- A stage's `ctx` belongs to its request. A `ctx` call (`ctx.<Resource>.<family>.<variant>()`, `ctx.$sql` or `ctx.$transaction`) made after its request has been answered is refused: it runs nothing, code that awaits it gets `AvInternalError` (`A3000`), and the diagnostics sink gets the reason. The framework's own refused promise is marked handled, so a bare call nobody awaits raises no unhandled rejection. The `tx` a `ctx.$transaction` hands its work is refused the same way once that work has settled. Before, such a call ran on its own: under `forceTransaction` it no longer had the operation's transaction, and outside one it could save a row after the request had answered `A2013`.
- A `ctx` call already under way when the answer is fixed runs on (a `ctx.$transaction` runs its work to its end and commits) and counts as a write that may still be saved, so the request answers `A3001`, not `A2013`. An `A2013` now always means that nothing of the request was saved, or ever will be. A fire-and-forget audit through `ctx` that awaits anything before its write no longer writes: await it in the `after` hook, or make it through `framework.application`.
- When a stage's own `ctx.$transaction` fails and rolls back, the stage's filters get the database's own error instead of the generic `A3001` one, when the rollback left nothing of the request saved: in a guard, or a stage of an operation without `forceTransaction`. A filter that answers a busy database with `A2013` now answers it for a stage's own transaction too.

**Access**

- `$access` offers the verbs your access provider declares in `access.client.verbs` (`{ method, path, args?, result?, call }`), under any name; the framework itself names only `can` and `me`. The generated client, `framework.serverClient` and Next's `avClient` offer exactly the declared verbs, in name order, typed from the declaration. A verb without `result` resolves nothing. State a provider with `satisfies AvAccessProvider`, not as an annotation. `AvAccessVerbs`'s third type parameter now maps each verb to `{ args?, result? }`.
- Declarations are checked when the Framework is built, each refusal a `CONFIG_*` diagnostic at the provider's path, and the client generator checks every ClientContract it reads the same way: the verb name, route and schema rules, at most 32 verbs. A malformed name is now `CONFIG_INVALID_VALUE`, not `CONFIG_UNKNOWN_PROPERTY`.
- Arguments are closed, and refused before anything is sent (`A2004`). An answer is projected onto its result schema on every client; one that does not fit is refused, as `A3000` on the server (it was a `TypeError`) and `AvTransportError` in the generated client, and reported to `diagnostics` as `access-result-mismatch`. Declared `GET` verbs are fetched with `cache: "no-store"`. Declared verbs are not offered to agents.
- The ClientContract hash changes for an application whose provider declares a verb without a result. Apps that use Aventara Access upgrade the framework to 1.0.0-rc.22 and Access to 1.0.0-rc.9 together, in one deploy: Access 1.0.0-rc.9 requires framework 1.0.0-rc.22, and an older Access (1.0.0-rc.8 or earlier) with 1.0.0-rc.22 refuses a two-factor sign-in through `$access.signIn`.

**Configuration and types**

- A resource Json Shape may nest at most 256 levels; a deeper one is refused at its field's `definition` with `CONFIG_INVALID_VALUE`.
- Building an `AvZ` shape whose parts reuse one sub-shape no longer takes time that doubles with each level.

**CLI and build**

- `aventara-build` refuses to run with an `@aventara/core` of another version, in one sentence that names both versions. It reads the `@aventara/core` in the project's own `node_modules` and refuses a project with none there, so a Yarn Plug'n'Play or Deno project is refused; a tsconfig `paths` entry for `@aventara/core` outside the project is refused too. With pnpm, upgrade with `--ignore-scripts` on both `pnpm add` commands, then `pnpm rebuild --pending` and `pnpm run aventara:prepare`.

**Agent skills**

- The stages reference opens with a short guide to picking a stage, lists where `forceTransaction` can be set and how an explicit `false` narrows a wider `true`, warns against a trial `ctx.$transaction` in a guard, states the late `ctx` call rule, and says that `framework.application` is bound by the application layer's limits and that a single `bigint` anywhere in an `AvError`'s `details` drops the whole value.

## 1.0.0-rc.21

The ClientContract hash covers the wire grammars, so every deployment's hash changes once; a `state` that rejects with a 429 answers `429 A2015`; and `A2013` is answered only when nothing of the request was saved. Upgrading from 1.0.0-rc.20: see [Upgrading](/docs/upgrading#from-100-rc20-to-100-rc21).

**Contract hash**

- The ClientContract hash now also covers the wire grammars a generated client decodes by: how a `BigInt`, a `Decimal`, a `DateTime`, bytes and a non-finite `Float` are spelled on the wire. Before, a release could change one of them and keep every hash: in 1.0.0-rc.20 a client generated on 1.0.0-rc.19 kept working, then read a `Float` sent as `"Infinity"` as a string. Now a grammar change moves the hash, and an older client is answered `A2005` and told to regenerate. The ClientContract itself is unchanged, and the protocol version stays 1.
- This changes every deployment's hash once. Upgrade the server first, then `@aventara/client` in every frontend (and `@aventara/build` in a Next.js project), then run `avclient generate` (or `aventara:prepare`) once. A 1.0.0-rc.20 generator computes the old hash, so it refuses a 1.0.0-rc.21 ClientContract with `hash-mismatch`.
- `avclient generate` recomputes the hash with its own grammars. Against a deployment whose release spells the wire differently, it refuses with `hash-mismatch` and says to install the `@aventara/client` that matches the server's `@aventara/core`.

**Errors and retries**

- New error code `A2015`, too many requests, HTTP `429`. A `state` that rejects with an error whose `status` or `statusCode` is the number 429 answers `429 A2015` instead of `500 A3000`; Better Auth's API key plugin rejects this way when a key is over its rate limit or its usage limit. The rule is the same as for 401, 403 and 409: Aventara's own message, nothing from the rejection, not sent to diagnostics, on every protocol route, MCP tool call and in-process call. In process and in the generated client the call throws an `AvConflictError`, so branch on `error.code`: read again and retry on `A2013`, back off before retrying on `A2015`. No `Retry-After` header is sent.
- `409 A2013` tells the caller that nothing was saved and the request can be sent again, and a request no longer answers it once one of its writes has committed outside the transaction its failure rolls back. Before, an operation without `forceTransaction` whose before hook wrote through `ctx`, and whose own write then failed on a busy database, answered a filter's `A2013` though the hook's write was saved; an after hook's failing `framework.transaction([...])` or `ctx` write passed `A2013` through though the operation's own write was saved. Now the failure is answered as it would be without the filter (`500 A3001` for a database failure), with the database's error and a note in the diagnostics sink. The writes counted are an unforced operation's own write and a `ctx` call, `ctx.$sql` statement (a read included) or `ctx.$transaction` run outside any transaction, a guard's or pipe's included; a bulk update or delete that matched no row does not count. Inside a transaction the failure rolls back, `A2013` is still answered: to keep a busy database retryable when your hooks write, set `forceTransaction: true` and write through `ctx`. A write made through `framework.application` or `framework.transaction` is a request of its own and is not counted.
- `AvConflictError`'s description now says what is true of all its codes (`A2008`, `A2013`, `A2015`), for a read as for a write: the operation was not applied, and for a write, without `forceTransaction`, writes made before it may already be saved. Before, it said "nothing was written".
- When a held row changed before a listed update's own write, the refusal message no longer blames only a concurrent write: an earlier write of the same request can also be the cause.
- An `AvError`'s `details` with more than 1,000 values in total (every list, object and scalar counted) are dropped like details whose JSON is over 1,000 characters, and the work stops once that count is passed. Before, details that reused one list at every level could run the process out of memory before they were dropped.

**Configuration and types**

- More `forceTransaction: true` settings that startup refuses are type errors, on the `forceTransaction` key: at the root, on a root Resource or on a root operation when only one layer that runs it (`application`, `client`, or a stated `agent`) has `transactionsStyle: "none"`, and in `application` or `client` when an `agent` that extends that layer has `"none"`. The message names the layer. The types leave to startup what they cannot see: a `forceTransaction: false` beside the `"none"`, `exemptions` or `exposed: false`, a Resource with no write operation or `managedElsewhere: true`, and a `boolean` rather than `true`. A root force beside a root `"none"` with `exemptions` or `exposed: false`, and a `boolean` force in a `"none"` layer, now compile and are judged at startup.
- When the flag comes from a `defineResource` file, the error is on the `resources` key of the `createFramework` call; when the whole configuration is spread into the call, it is on the argument.

**Prisma 7 adapter**

- The generate step refuses a model field named `AND`, `OR` or `NOT`, required or optional (such as `NOT String?`), and names each one: Prisma's query engine reads that key in the model's `where` as the field, so the filter's `AND`, `OR` or `NOT` was refused and a filter on the field stopped the query. Rename the field; for a scalar field, keep its column with `@map`, for example `andValue Float @map("AND")`. Fields named `some`, `every` or `none` still work.
- The discovery artifact re-exports `AvComputedFields` and `AvConfigFacts` with `export type`, so Babel, which Better Auth's `npx auth generate` loads your configuration with, no longer warns about `AvComputedFields` on every run.
- Through `framework.client`, an issue at a `Bytes` value sent as base64, or at a `BigInt` sent as `"-0"`, keeps its path.

**CLI and build**

- A new NestJS project from `aventara new` passes `npm audit` and `pnpm audit` with no advisories. Where a package pins an exact version of a dependency with a known advisory and no newer release fixes it yet, the scaffold sets an override to a fixed release of the same major, only under that package: `effect` under `@prisma/config` to `^3.22.1` (also set by `aventara init` when it sets up Prisma), `minimatch` under `@nestjs/cli` to `^11.0.10`, and under `@nestjs/mau` `undici` to `^6.29.1` and `inquirer` to `^8.2.7`. npm keeps them in `package.json`'s `overrides`, pnpm in `pnpm-workspace.yaml`'s. In a workspace member the CLI leaves the root's file alone and prints the overrides the root lacks. A value that already pins a fixed release is left alone; an older one, or one the CLI cannot read as fixed, is a conflict like any other. Remove an override once the package that pins the old version releases a fix.
- On Linux and macOS, `aventara new` and `aventara init` hide Prisma's update banner even when `prisma_hide_update_message` is set in lowercase.
- When your `tsconfig.json` extends a file that cannot be found, `aventara-build` says so in one sentence that names the `extends`, instead of a bare "File '…' not found."
- The CLI README says that with `--skip-install`, step 1 is `<pm> install`, and describes the `.env` CORS step.

**Agent skills**

- The skills and the error catalog carry `A2015`, the new `A2005` and `A2013` text and `AvConflictError`'s description, and the client skill points to the aventara skill's "Scope and responsibilities" section.

## 1.0.0-rc.20

`update.unique`, `delete.unique`, `upsert.unique` and `find.unique` take filters beside the identifier, and a `Float` can be `Infinity`, `-Infinity` or `NaN`. Upgrading from rc.19: see [Upgrading](/docs/upgrading#from-100-rc19-to-100-rc20).

**Operations**

- `update.unique`, `delete.unique`, `upsert.unique` and `find.unique` take filters beside the identifier in their `where`, as Prisma's unique `where` does: `where: { id, status: "PENDING", expiresAt: { gt: now } }`. The identifier stays required, with a value for each of its fields. The other keys take the same filters as `update.first`'s `where`, and a field the layer does not filter on is refused the same way. A row the identifier names that does not meet the filters is the unique miss, `AvNotFoundError` `A2003`, so a compare-and-set step inside `framework.transaction([...])` rolls the whole plan back when it loses. An `upsert.unique` whose row misses the filters runs its create branch, as Prisma's does.
- A `__proto__`, `constructor` or `prototype` key beside the identifier is a field name like any other: the Resource has no such field, so the call answers `V1005` before the adapter is reached.
- A `where` that names its identifier with an operator object (`where: { id: { equals: 1 } }`) is refused with `V1007` instead of `V1001`, and the `V1007` message of a unique operation's `where` changed.
- An issue for a filter you sent beside the identifier of a unique `where` keeps its path. For example, `update.unique({ where: { id: 3, amount: "Infinity" }, data: { maybe: "-Infinity" } })` on the Prisma 7 adapter answered the `where.amount` issue with no path; it now has `["arguments", "where", "amount"]`, as `update.first` already gave. This holds for `find.unique`, `update.unique`, `upsert.unique` and `delete.unique`, for a compound identifier, and for filters inside `OR`, `AND` and `NOT` beside the identifier. A value a pipe added or changed there still has no path.

**Floats**

- A `Float` can be `Infinity`, `-Infinity` or `NaN` everywhere. Before, a row holding one could not be read: every read that returned it failed with `500 A3000`. On SQLite a `Float` written as `Number.MAX_VALUE` is stored as `Infinity`, and PostgreSQL stores all three values as given.
- In process (`framework.application`, `framework.client`, transactions, `ctx` calls) and in the generated client such a value is the number. On the wire (HTTP, MCP, `POST /_transactions`) it is the JSON string `"Infinity"`, `"-Infinity"` or `"NaN"`, the way a `BigInt` is its digits; a finite `Float` is still a JSON number. `AvProtocol.scalarFormats.float` is the grammar, and `AvWireScalarForms["float"]` is `number | "Infinity" | "-Infinity" | "NaN"`.
- A `Float` you send may be non-finite too, and it reaches the database as given (`V1004` no longer refuses it), except that the Prisma 7 adapter refuses two different non-finite values in one operation (below). Over the wire, send the name as a string; any other string is refused with `V1003`, and so is a JSON number too large for a double, such as `1e999`, which used to be read as `Infinity`. A non-finite number inside a `Json` value is still refused: JSON has no number for it.
- The database answers as Prisma's own client does. SQLite keeps `NaN` as NULL: a `NaN` for a required column is refused with `422 A2004`, a `NaN` for a nullable column is stored as NULL with no error, and a filter `equals: NaN` or `not: NaN` matches no row. PostgreSQL stores all three values and refuses `Number.MAX_VALUE` with `422 A2004`.
- A value your own code produces is still held to a finite number: a computed field, an after hook's `{ result }`, an interceptor's own answer and a change an interceptor makes to the rows it was handed. An interceptor that copies the rows (`rows.map((row) => ({ ...row }))`) owns their values, so a stored `Infinity` in a copy is an error; return the rows `next()` gave you to keep it. A non-finite one there is a server error (`A3000`, or `A3004` for a hook), reported to your diagnostics.
- Prisma 7 cannot carry two different non-finite `Float` values (`Infinity`, `-Infinity`, `NaN`) in one operation: it sends every one of them as the first, with no error. The Prisma 7 adapter now refuses such an operation before it runs: `422 A2004`, with the message "The data source cannot carry different non-finite Float values (Infinity, -Infinity, NaN) in one operation." and a `V1004` issue per clashing value, at its path where your own arguments hold that value. It covers writes (`create`, `create.many` rows, `update`, `upsert`, nested writes) and filters (`OR`, `AND`, `NOT`, `gt` beside `lt`, a filter beside the identifier of a unique `where`, relation filters). One non-finite value, the same value repeated, and one `in` list holding several still work. Send different ones in separate operations or plan steps.
- A `Float[]` list (PostgreSQL) holding `Infinity`, `-Infinity` or `NaN` can be written on create, `create.many`, update, upsert and nested writes. Before, the write failed with `500 A3001`.
- `framework.client` takes wire values, so it refuses a JavaScript `Infinity` number with `V1003`; send `"Infinity"` there, or use `framework.application`.
- The generated client refuses a non-finite number it cannot send with `AvValidationError` (`A2004`) before anything is sent, with the server's code: `V1004` "JSON numbers must be finite." inside a `Json` value, `V1001` in an `Int`, a `BigInt` or a `limit`. Before, it threw a plain `TypeError`. Regenerate the client.
- When a refusal's issue points at a value the caller did not send (one a pipe, a hook, a `ctx` call or a policy scope supplied, or one a pipe changed), the issue no longer carries that path. A failed `ctx.<Resource>` call's issue paths point into that call's own arguments, so a stage that rethrows its error shows no path against the outer caller's arguments.
- A `NaN` sent for a required `Float` on SQLite is explained as a value the database stores as nothing, not as a division by zero.
- `avDehydrate` (Next.js) tags a non-finite number as `{ "$av": "float", "v": "Infinity" }`, and `avHydrate` turns it back into the number.

**Filters, hooks and diagnostics**

- When a `ctx.<Resource>` call or a `ctx.$sql` statement inside a hook fails on a database error, and the hook runs in a transaction that this failure rolls back (an operation with `forceTransaction`, a step of a transaction plan, or a Resource's transaction stage), a filter now sees the database's own error, the same error it sees when the operation's own write fails that way. Before, the filter only got the `A3001` "Adapter execution failed." error with nothing of the cause, so a filter that answers a lock wait or a busy SQLite database as a retryable `409 A2013` worked for the operation's own write and not for a write made in a hook. Outside such a transaction nothing changes: the operation's own write may already be saved, so the filter still gets the `A3001` error and should not answer "nothing was saved". The hook itself always gets the `A3001` `AvError`, and an error no filter handles is still answered `500 A3001`.
- When an `AvError`'s `details` are not sent to the caller (over 1,000 characters as JSON, nested deeper than 16 levels, or not plain JSON data), the diagnostics sink gets an `Error` that says the details were dropped, why, and shows the value as readable, truncated text (at most 300 characters, 20 entries per object or array, 4 levels and 80 characters per string). Before, it got the bare object, which a sink printed as `[object Object]`.

**Configuration and types**

- `forceTransaction: true` under a `transactionsStyle` of `"none"` is a type error on the `forceTransaction` key, with a message saying what to change. In a spread configuration, every key of the configuration used to be marked `never`.
- `AvFilteredUniqueWhereInput` is exported: the `where` of a unique operation, an identifier with filters beside it.
- Releases are named in full, such as `1.0.0-rc.11` instead of `rc.11`, in the package READMEs, `ERRORS.md`, the agent and client skills, the type declarations' comments and the generated client's comments. The `CONFIG_MOVED_PROPERTY` messages say "moved in 1.0.0-rc.1", for example "entrypoint moved in 1.0.0-rc.1: use api", and the code's description reads "A configuration key moved in 1.0.0-rc.1."

**Agent skills**

- The agent skill says that `forceTransaction` can be set on a layer and on a Resource and that the narrower setting wins, shows how to run a sum or group-by report with a `$sql` step until core has aggregate operations, says how a script or backfill builds the Framework without a host, and says that a row the caller needs in the answer is a nested `$create` or a transaction plan step, never an `after` hook. Both skills show the compare-and-set plan form with a filtered unique `where`.

## 1.0.0-rc.19

`A2014` is retired: a compare-and-set that loses a race answers the ordinary miss. A host's `state` is told whether the request only reads, `forceTransaction` can be set on a layer and a Resource, an `AvError` can carry structured `details`, and `AvZ.uniqueItems()` checks a Json array. Upgrading from rc.18: see [Upgrading](/docs/upgrading#from-100-rc18-to-100-rc19).

**Operations and errors**

- A compare-and-set through `update.first` or `delete.first` (`where: { id, version: expected }`) that loses a race to a concurrent writer answers the ordinary miss, `A1001` with `data: null`, as when no row matched. It no longer answers `A2014` or `A2013` depending on timing. Nothing is written either way. Under `RepeatableRead` or `Serializable` isolation the database may still refuse the losing write, which stays `A2013`. **`A2014` is no longer produced** and is gone from `AvOperationCode`, the HTTP status table and `AvConflictError`'s codes. Inside a transaction plan the losing step answers the miss and the plan goes on; before, `A2014` rolled the plan back.
- An `update.first` that carries a nested write (a `$update` or `$delete` of a related row) and loses its row to a concurrent writer answers the miss too. Before, the nested write's own "not found" was answered.
- A refusal can carry structured data. `new AvError("A4002", { message, details })` sends `details` to the caller as written, in `cause.details`, and the generated client types it on `AvCause` as a JSON value. Only plain data is sent, at most 1,000 characters of JSON and 16 levels deep; anything else is dropped and reported to `diagnostics`. It is never sent for an `A3xxx` code or when an adapter threw the error.
- An update a policy's after check refuses (`A4002`) says that the changed row does not meet the condition its update grant sets, or changes a field no grant covering it may write.

**Hosts and state**

- A host's `state` is told whether the request it seeds only reads. `AventaraModule`'s `state` gets `{ readOnly }` as a second argument, an access provider's `state` input gains `readOnly?: boolean`, and on a route call `@aventara/next`'s `state` gets `readOnly` in `AvNextStateContext`. It is `true` when every operation is a `find` and for `POST /_access/can`, and `false` for any write, a transaction plan or an MCP call. It is worked out from the decoded request, never from a header or body the client sent. A `state` that takes no argument works as before.
- `handleEndpoint` in `@aventara/mcp` calls `state` with `{ readOnly: false }` on every tool call.

**Configuration and types**

- `forceTransaction` can be set on a layer and on a Resource, besides a family or a variant. `forceTransaction: true` at the layer root forces every write of the layer into a one-step transaction, and `resources.<Resource>.forceTransaction` does the same for that Resource's writes; a read is never forced this way. An explicit value wins like `limits` and `transactionsStyle` do, so `false` turns a wider `true` off. A family's or variant's `true` is still never turned off. Where the layer's `transactionsStyle` is `"none"`, `true` is refused at startup and in the types.
- `AvZ.uniqueItems()` checks that a Json array repeats no entry: `AvZ.array(AvZ.string()).check(AvZ.uniqueItems())`. Entries are equal when their JSON is. A repeat answers `V1004` at the array's path with `check: "unique_items"`, and the generated client refuses it before sending.
- `AvReads<Model>` is exported: the read-only view a compute stage's `ctx` has. A stage's full `ctx` and `framework.application` both satisfy it.
- `COMPILER_HIDDEN_REQUIRED_FIELD` names the chain that still creates a Resource nested when the parent has no create of its own in that layer.

**Policies**

- Two policy writes no longer fail with `403 A4002` when the caller's grant allows them: an update whose `afterChecks` row was changed by a before hook's `ctx` update of the same row in the update's transaction (a stage's `ctx` `update.unique` or `update.many` of those rows is now taken in), and a write that sends a `VIRTUAL` input once the engine answers its write fields as a list. A `VIRTUAL` input has no column, so one the answer leaves out is written like a field the engine does not govern; a governed one is held to what the answer says. A `compute` stage that fills a governed field from an ungoverned `VIRTUAL` input lets anyone who may write the row set that field, so govern the input too or check it in the stage.

**Access and client**

- A same-origin browser client takes Access's path (`"/api/auth"`). `aventara-build --client` now explains why it refuses an absolute Aventara Access URL, and an access provider whose Access is on the API's own origin states `client.url` as its path, so the client contract hash names no address and a client generated at one address keeps working at another.

**CLI and tooling**

- `aventara-build` resolves the `paths` aliases of the project's `tsconfig.json` (Next.js's `@/*`) in the configuration and adapter modules it runs.
- `aventara new` inside a pnpm workspace whose root pins `packageManager` no longer leaves the generator's own `packageManager` field in the new project's `package.json`, and leaves out the `biome.json` the generator wrote beside a workspace-root Biome configuration. Each is reported on stderr.
- On Windows, a `PRISMA_HIDE_UPDATE_MESSAGE` set in any letter case is kept as set.
- The agent and client skills say that a `limit` above `limits.maxListLimit` (default 250) is refused at run time (`A2009` / `V1014`) and show how to read a long list in pages, that `avClient.transaction` and `avClient.tx` exist only with client transactions on, what `ctx.$args` and `ctx.$operation` are in a compute stage run for a raw `ctx` write, and what each package owns.

## 1.0.0-rc.18

`AventaraModule` works in a Nest application context, and writes to a Resource with a `VIRTUAL` field no longer fail under a policy. Upgrading from rc.17: see [Upgrading](/docs/upgrading#from-100-rc17-to-100-rc18).

**NestJS**

- `AventaraModule` works in a Nest application context (`NestFactory.createApplicationContext`, a microservice, a CLI or a worker). With no HTTP platform it builds the Framework, provides it as `AVENTARA_FRAMEWORK`, mounts no protocol or MCP routes and logs one line through Nest's `Logger` saying so. Before, startup failed with "this application's platform is `none`". Express and Fastify behave as before, and any other HTTP platform is still refused.

**Policies and fields**

- With a `policy` or `access` configured, writes to a Resource that has a `VIRTUAL` field no longer fail with `500 A3001`. The policy reads an update's rows, and the rows a create with a nested `$create` made, back from the database, and that read asked for every selectable field, `VIRTUAL` ones included; a `VIRTUAL` field has no column, so the ORM refused the query. The read now asks only for stored fields, and a `VIRTUAL` field's value in the answer still comes from its `compute.read` stage.

**CLI and tooling**

- `aventara new` and `aventara init` no longer print Prisma's "major update available" banner while they install and run `prisma generate`: the CLI sets `PRISMA_HIDE_UPDATE_MESSAGE=1` for them unless you set it yourself. Your own scripts and `prisma` commands are unchanged.
- `aventara init` in a project with no lockfile names the package manager you chose in the command it prints: when Next.js is below the supported release, the upgrade hint reads `pnpm add next@^16.4.5` after `--package-manager pnpm` (or when `pnpm` launched the command) instead of always `npm install next@^16.4.5`. A project with a lockfile still gets that lockfile's package manager.
- `aventara-prisma7-generate` no longer prints an `exempt (json-null-is-a-value) ...` line on every run when the schema has a required `Json` field; a successful run prints the artifact, its resources and any excluded entities, and nothing else.

## 1.0.0-rc.17

An `after` hook can answer the values it changed, a write aimed at a row outside the caller's scopes answers its miss before any hook runs, and `@aventara/next` needs a Next.js with the security fixes. Upgrading from rc.16: see [Upgrading](/docs/upgrading#from-100-rc16-to-100-rc17).

**Pipeline and policies**

- An `after` hook on `create.one`, `update.first`, `update.unique` or `upsert.unique` may return `{ result: { ... } }`: the values it changed, merged into the caller's answer through relations, projected to the caller's `select` or `include` and the layer's exposure, with read compute run on the merged row. Anything else an `after` hook returns now answers `A3004`.
- The rows inside a `$count` relation (`{ data, count }`) go through read compute and the projection, as a plain list's rows do.
- With a policy, an `update.unique`, `update.first`, `delete.unique` or `delete.first` aimed at a row outside the caller's scopes answers its miss (`A2003`, `A4002` or `A1001`) right after the guards, before write compute, interceptors and hooks; an `upsert.unique` whose row exists outside the scopes answers `A4002`. A transaction's steps are checked the same way ahead of its interceptors and `before` hooks. A plan that moves a row into the scopes and then edits it, a hook that creates the row the write then changes, and a plan that names a database-generated string identifier in a later step answer a miss: send two plans, or use an `upsert`.

**Fields and types**

- A `VIRTUAL` field of scalar `json` takes a `json` shape built with `AvZ`, checked with the field validators and typed in the application, the client, a stage's `ctx.$args`, a compute stage's return and the generated client. Any other `VIRTUAL` type takes none (`COMPILER_INVALID_JSON_SHAPE`).
- A `VIRTUAL` field takes any built-in scalar whatever the schema stores; a name that is not a built-in scalar is refused. Fields named after inherited object members (`toString`, `constructor`, `hasOwnProperty`) are supported, and their values shadow the row's methods.

**Next.js**

- `@aventara/next` requires `next` `>=16.4.5 <17`, which fixes seven security advisories in Next.js 16.0 through 16.4.4. `aventara init` refuses a Next.js project below 16.4.5, names the version and prints the upgrade command; nothing is written.
- `avApp` and `avClient` hold exactly the keys their layer's Contract has once the framework is built: a Resource, family or variant the layer hides is absent.

## 1.0.0-rc.16

A stage's `ctx` names the pipeline's values apart, an operation a layer removes is absent from its objects, and several calls that answered `500` now answer a precise code. Upgrading from rc.15: see [Upgrading](/docs/upgrading#from-100-rc15-to-100-rc16).

**Pipeline**

- A stage's `ctx` has `ctx.$args` (the call as the caller sent it and the pipes shaped it, in every stage), `ctx.$write` (what a create, an update or an upsert writes), `ctx.$written` (the written row's identifiers, in the `after` hooks of the single-row writes) and, in a Resource transaction stage, `ctx.$plan`. In interceptors, hooks, filters and `compute.read`, `ctx.$args` no longer holds what write compute filled.
- A `before` hook on `create.one`, `update.first` or `update.unique` may return `{ data: { ... } }`: values for the row's own fields, merged into what is written. A `before` hook that returns another value, or any value on another operation, answers `A3004`. With a policy, the write check runs again after the hooks when they changed the write.
- A function typed `Parameters<AvGuard>[0]` no longer accepts a hook's `ctx`; type it `AvContext`.

**Calls and errors**

- An operation a layer's exposure removes is absent from that layer's objects at run time: `framework.application`, `appTx`, `client`, `serverClient`, `clientTx` and `serverClientTx` follow their Contract. A call in process throws a `TypeError`; a raw request through `framework.execute`, HTTP or MCP still answers `A2002`.
- `V1022` ("Database limit exceeded"): a call that needs more query parameters than the database takes in one query answers `422 A2009`, not `500 A3001`.
- A nested `$create` list that writes references through a relation in one record and a reference field in another answers `422 A2004` with a `V1012` issue, not `500 A3001`.
- A `state` that rejects with a `409` status answers `409 A2013`, not `500 A3000`, on every route, MCP tool call and in-process call; in process it rejects with an `AvConflictError`.
- An `A2004` issue thrown at a field the caller left out keeps its `path`. A `Bytes` value of about 3 MiB and more reaches its validators instead of answering `500 A3000`, in the server and in the generated client.

**Types, client and testing**

- A relation entry in `select` or `include` refuses in the types each argument its edge does not offer in that layer.
- A cached read in the generated client takes `{ fresh: true }`: the `GET` is sent with `cache: "no-store"`, so a read right after your own write is not answered from the browser's cache.
- `@aventara/testing` adds `withStageContext` and `createFaultyAdapter`.

**Tooling and agent skills**

- `aventara:prepare` converges in one run after a Json field's shape changes or a field is added.
- `aventara new` and `aventara init` fit a pnpm workspace with a Biome root configuration or a `turbo.json` `typecheck` or `check-types` task.
- The agent skill and the error catalog cover the to-one forms of a nested `$update`, `$upsert` and `$delete`, a nested `limit`'s `pagination` capability, `delete.count` and `update.count` in a plan step, and `A3002`'s connection wait.

## 1.0.0-rc.15

Published under the `rc` dist-tag before rc.16. A compute stage's return is type-checked, stage types read the root's field definitions, and every generated file passes a default `biome check`. No Contract changes. Run the generate steps once after upgrading. Upgrading from rc.14: see [Upgrading](/docs/upgrading#from-100-rc14-to-100-rc15).

**Stage types**

- A compute stage's return is typed by its field, so a wrong return is a type error instead of an `A3000` at run time. A discovered field takes its model type and an added `VIRTUAL` field takes the type in its `definition`, in the root, in overlays, in `defineResource` blocks and inline. A Decimal is an `AvDecimal`, a datetime a `Date`, a list an array, an enum one of its members, and `null` fits only a nullable field. Returning `undefined`, or not returning at all, still keeps the current value. A Json field takes any JSON value, and its shape is still checked at run time; type a Json value with a `type` alias, not an `interface`.
- `AvComputeCreate`, `AvComputeUpdate`, `AvComputeRead`, `AvFieldCompute` and `AvScalarFieldPipeline` take an optional last type argument for the value, `unknown` by default. Code that no longer compiles: a stage that returns one of its `unknown` inputs (`return data.title`), a stage annotated without the field's value type (write `AvComputeCreate<Model, string>`), and a bare enum literal in a `defineResource` block or inline (write `() => "LIVE" as const`). A stage annotated for any model no longer turns off the checks of the other stages beside it.
- `aventara-build` writes `src/generated/aventara/config-facts.generated.ts` after it compiles the Contracts, and the discovery artifact puts it on the model's type. A Json field the root shapes reads as its shape in a stage's `ctx` calls, in `tx` and in compute's read-only `ctx`. A `VIRTUAL` field the root adds is in a variant's typed `ctx.$args`, and a `ctx` create must write a non-null added input it can create. A compute stage on a shaped Json field returns the shape's type.
- A variant's hooks and interceptors are told resolved arguments: their `ctx.$args` holds no `$ref` (`AvTransactionReference`). Guards, pipes and filters still may see one.
- A write takes a shaped Json value read-only, deep, on every surface (`framework.application`, `ctx`, the generated client), so a frozen value, such as a stage's `ctx.$args`, fits as well as a mutable one.
- Pipeline stages type-check faster: on one server application the check fell by about 40 %. A stage's `ctx.<Resource>.<family>` (and compute's `ctx.<Resource>.find`) is now named `AvContextFamilyFacade`, a new export of `@aventara/core`.

**Generated files and build**

- The discovery artifact's format is now 5: regenerate it with `aventara:prepare` (an artifact of format 4 is refused).
- The startup warning `AVENTARA_STALE_GENERATED_TYPES` also names Json shapes and added fields that differ from the ones the generated types were written with. One stale build gives one warning, with a paragraph for each part that is stale, including a facts file it cannot read. `aventara-build --check` fails on a stale file.
- Every file `avclient generate`, `aventara-build` (with `--client`'s `src/aventara/client.ts` and `src/aventara/universal.ts`) and `aventara-prisma7-generate` writes passes a default `biome check` as written, on Biome 2.4.0 and later: it opens with `biome-ignore-all` lines for formatting, lint and import order (`organizeImports`) and ends without a final line break. A file an earlier version wrote is reported stale by `aventara-build --check` and replaced by the next run.
- When a stage does not type-check, `aventara-build` prints the type errors and keeps `computed-fields.generated.ts` as it was, now logged as `kept (configuration does not type-check)` instead of `unchanged`. It still exits 0, so the install completes; fix the errors, then run `aventara:prepare` again.
- `npx --package <@aventara/cli spec or tarball> aventara new` works: the commands `aventara` runs no longer inherit the outer `npx`'s package setting.

**Transactions**

- A transaction plan's references are installed and resolved in time linear in their number. Before, the cost grew with the square of the references in one nested list, so a plan with a few thousand of them took seconds to validate. The plan's answer is unchanged.
- The docs and skills say where a `$ref` works with a Json field: as the field's whole value, from another Json field. Inside a Json value nothing is read as a reference, and a Json value cannot have `$ref` as its own root key (`A2004`). No behaviour changed.

**Agent skills**

- The server skill's `SKILL.md` and `reference/stages.md` cover typed compute returns and the configuration's definitions, and its post recipe no longer returns an `unknown` input. The client skill says the generated files need no exclusion under Biome's default rules, and how to skip them in another linter or formatter.

## 1.0.0-rc.14

Published under the `rc` dist-tag before rc.15. `avDehydrate` and `avHydrate` are typed, the SQLite wait diagnostic names its cause, and the error catalog and agent skills say more. No Contract changes. Upgrading from rc.13: see [Upgrading](/docs/upgrading#from-100-rc13-to-100-rc14).

**Next.js**

- `avDehydrate(data)` (`@aventara/next`) returns an `AvDehydrated<T>` for data of type `T`, and `avHydrate(value)` (`@/aventara/client`) of an `AvDehydrated<T>` returns the `T`, its `Date`, `bigint`, `Uint8Array` and `AvDecimal` values included. Data handed from a Server Component to a Client Component as props keeps its type, with no cast: type an SWR `fallback` prop `AvDehydrated<T>` and pass `avHydrate(fallback)` to `SWRConfig`.
- `AvDehydrated<T>` is new, exported by `@aventara/next` and by the `src/aventara/client.ts` that `aventara-build --client` writes; the two are one type. It is opaque: a plain object, the data itself, or the dehydrated form of another type is a compile error where an `AvDehydrated<T>` is expected.
- A Resource or enum named `AvDehydrated` or `avHydrate` is emitted under a renamed identifier (`AvDehydratedModel`, `avHydrateModel`), with a warning, as other names the generated client owns are.
- Read data you dehydrate through `@/aventara/universal`: `@/aventara/server` types a decimal as core's `AvDecimal`, while `avHydrate` revives it as the browser client's. Pass `avHydrate(fallback)` to `SWRConfig`, never the dehydrated value: SWR's `fallback` is typed `any`, so the compiler cannot catch it.
- `avHydrate` still takes `unknown` and returns `unknown`, and `avDehydrate` of an `unknown` value returns an `AvDehydrated<unknown>`, so TanStack Query's `serializeData: avDehydrate` and `deserializeData: avHydrate` are written as before.

**Prisma 7 adapter**

- On SQLite (`@prisma/adapter-better-sqlite3`), a plain operation or `ctx.$sql` that gives up waiting for the connection another request's transaction holds still answers `A3002`, and its diagnostic now says how many milliseconds it waited, which `maxWait` ran out (the adapter's `transactionOptions.maxWait`, or else the PrismaClient's, 2000 ms unless set) and that it never ran. Before, it said the call's transaction "was no longer open".

**Errors and agent skills**

- The error catalog's `A4000` and `A4001` entries state the whole rule for a `state` that rejects with an authentication library's refusal: the envelope it answers, that nothing of the library's error is sent and nothing goes to `diagnostics`, which shapes are not a refusal (`500 A3000`), and every route, MCP tool call and in-process call it applies to.
- The server skill's stage order in `reference/stages.md` lists every stage: policy admission before the guards, the policy write check after the re-check, output validation before the response, where a nested write's targets run their stages, the check of a value set in a field the caller's layer hides (`A3000`), and the full order under `forceTransaction`.
- The skills show the SWR props pattern typed, with no cast. The frontend skill's refresh line no longer names `npx`, and says a file you edited is kept with a warning naming it, and replaced with `--force`.
- `avclient skill` no longer ends with "the client skill is up to date" after keeping a file you edited: it says the skill is up to date apart from what the warnings above name, as `aventara skill` does. The server skill says what the frontend skill holds: a `SKILL.md` with `reference/client.md`'s content, and `reference/client-setup.md`.

## 1.0.0-rc.13

Published under the `rc` dist-tag before rc.14. A transaction plan's writes get their own limit, field validators judge the caller's values before compute, a `state` that rejects with 401 or 403 answers as such, and `transactionsStyle` takes `"server"`. Every Contract hash changes, so regenerate your clients. Upgrading from rc.12: see [Upgrading](/docs/upgrading#from-100-rc12-to-100-rc13).

**Transactions**

- `limits.maxTransactionWrites` (default `20`) counts the write steps of one transaction plan: each `create`, `update`, `upsert` and `delete` step, and each `appTx.$sql` step, since a statement cannot be classed as a read. A plan with more is refused before anything runs (`422 A2009`, one `V1014` at `["operations"]`). It is set like every other limit and is part of each Contract's `limits`, so every Contract hash moves. It defaults to `20` whatever `maxTransactionOperations` is set to, which still counts every step: raise both. It counts steps, not rows. `POST /_all` is bounded by `maxAll`, not by either plan limit. The MCP `transaction` tool's description states the write limit when it is lower than the step limit.
- `transactionsStyle: "server"`: the server still opens transactions (a forced call, a write the policy checks after it runs, `ctx.$transaction`), and callers send no plans. The layer has no `POST /_transactions` route (a plan sent to it answers `404 A2002`), `framework.transaction` refuses a plan of that origin the same way, the generated client has no `tx` or `transaction`, and an MCP agent layer under it has no `transaction` tool. `forceTransaction` is allowed under it. It needs an adapter with transactions, and a layer that states it gets a new Contract hash.
- `AvProtocol.fingerprint({ resource, family, variant, args })` on `@aventara/core/protocol` computes a plan step's `fingerprint`, so a client written by hand can send a raw `POST /_transactions` plan. It is the function the server checks a step with.

**Validation and exposure**

- Field validators judge every value the caller sent after the guards, the pipes and its field pipes, and before any write compute stage, a field's own included. After compute, only a value compute set or changed is judged. A caller value that broke a compute stage answered `500 A3000` before; it now answers `422 A2004` at the field and no compute stage runs. A bad caller value is refused even when compute would have replaced it; before, it was dropped silently.
- `AvZ.oneOf(["USD", "EUR"])` is a string field validator for a closed set of values, run by the server and by the generated client like any `AvZ.regex`. A refused value answers `V1003` with `Value must be one of "USD", "EUR".` To type the set as a union, use a Prisma `enum`.
- An exemption takes `"read"`, on a field and on a Resource's `fields`: every read capability of the field. Under `exposed: false` it exposes reading and no write (`Category: { operations: { find: true }, fields: "read" }`); under `exposed: true` it hides reading and keeps the writes (`passwordHash: "read"`). It compiles to the same Contracts as the capability lists it stands for, hash included.
- Read-only means no nested write: a relation takes no `$create`, `$connectOrCreate`, `$upsert`, `$update` or `$delete` into a Resource its layer cannot create, update or delete. Under `exposed: true` they are dropped and the ClientContract hash changes; under `exposed: false` a grant of one fails at startup with `COMPILER_READ_ONLY_NESTED_WRITE`. `$connect`, `$disconnect` and `$set` stay.
- A field the configuration adds (`lifecycle: ["VIRTUAL"]`) with `nullable: false` is a create requirement where a caller can write it at create and no `compute.create` fills it (`422 A2004`, `V1000`), and the types require it. The Client Contract hash changes for such a configuration.
- A stage's `ctx` create no longer has to write a field the root's or the `application` overlay's `compute.create` fills. A field only the `client` or `agent` overlay computes is still required.

**Hosts and state**

- A `state` (the host's `state` option or the `access` provider's) that rejects with an object whose `status` or `statusCode` is the number 401 or 403 answers `401 A4000` or `403 A4001` instead of `500 A3000`, on every protocol route that seeds state and on MCP tool calls. Nothing of the rejection reaches the caller or `diagnostics`. In process, an `avClient` call in a Next.js Server Component or Server Action, and `framework.serverClient.$access.can` given `headers`, reject with an `AvAuthError`. Numbers in `status` and `statusCode` that disagree are not a refusal (`500 A3000`).

**Prisma 7 adapter**

- With SQLite through `@prisma/adapter-better-sqlite3`, an operation or `ctx.$sql` outside a transaction no longer runs inside another request's open transaction: it runs in a transaction of its own and waits until the open one ends. `transactionOptions` apply (`maxWait` answers `A3002`; `timeout` limits a single plain operation). A plain call from inside a transaction's own async context joins it and warns `AVENTARA_PRISMA_SQLITE_TRANSACTION_JOINED`. PostgreSQL and D1 run as before.
- `createPrismaAdapter` throws when the Prisma client was built with another driver adapter than the declared `driver`, and names the supported set.

**CLI, build and client**

- `aventara new` and `aventara init` work inside a monorepo: no `.git` of the project's own inside a git repository, and under a pnpm workspace the scaffold's `allowBuilds` go into the root's `pnpm-workspace.yaml` and the install runs at the root. `aventara new --skip-lint` leaves out `nest new`'s oxlint and prettier.
- They print the Aventara version they pin, and a newer `rc` or `latest` version with a command that takes it. The frontend's next step names `@aventara/client` at the CLI's exact version.
- They add a `typecheck` script (`tsc --noEmit`, or `next typegen && tsc --noEmit` in a Next.js project); one the project already has is kept.
- The agent skill spells its commands for the project's package manager (npm or pnpm), and covers more of what agents got wrong: rules that read the database, Nest guards on Aventara routes, scalars, server surfaces, testing, deploying and the full stage order.
- `aventara-build` no longer leaves `Type 'AvModel' does not satisfy the constraint 'AvAdapterModel'` in every Resource file. A failed or interrupted run changes no generated file, and a second run on the same project while one is writing is refused.
- `avclient init` writes a client-only agent skill, `.claude/skills/aventara-client/SKILL.md`; `avclient skill` refreshes it. The generated client still needs no `@aventara/client` at run time.

## 1.0.0-rc.12

Published under the `rc` dist-tag before rc.13. A unique field a layer may not filter on stops being a lookup key, and the scaffold writes String ids and Prisma ranges. Upgrading from rc.11: see [Upgrading](/docs/upgrading#from-100-rc11-to-100-rc12).

**Lookup keys**

- A unique field a layer may not filter on is no longer an identifier of that layer: a write-only field (`["select", "filter", "order"]`), one with `filter` exempted (`["filter"]`), or a Pick that leaves `filter` out. Before, `find.unique`, `update.unique`, `upsert.unique`, `delete.unique` and a nested `$connect` or `$connectOrCreate` still looked a record up by it, over every route including `/_all` and `/_transactions`. Such a selector is now refused `V1007` before the adapter is called, a compound identifier goes with any one of its fields, and the generated client and the server façades no longer offer it.
- A layer that keeps a unique operation with no filterable identifier left fails at startup with `COMPILER_MISSING_IDENTIFIER`. Under `exposed: false`, pick `id: ["select", "filter"]`, not `id: ["select"]`, to keep `find.unique`. The agent skill's Pick example says so.

**Scaffold**

- `aventara new` and `aventara init` (with no ORM yet) write the starter model as `User { id String @id @default(cuid()) }` instead of an `Int` autoincrement id. `cuid()` works on every database the CLI offers. A project already scaffolded with `Int` keeps its schema. The agent skill's examples no longer assume a numeric `User` id.
- `aventara new` and `aventara init` write Prisma, `@prisma/client` and the driver adapter at the adapter's range `^7.10.1` instead of its lowest version, so a new project installs the newest Prisma 7 and never Prisma 8. `aventara init` on a project that already uses Prisma leaves its Prisma versions as they are.
- `aventara init` adds `.env` to `.gitignore` whenever it writes to `.env`. Before, it ignored `.env` only when the ORM scaffold created or filled it, so appending `CORS_ORIGINS` to your own `.env` could leave its secrets committable. A `.env` the CLI leaves untouched leaves `.gitignore` as it was.

**Hosts and client**

- `@aventara/nest` is built and tested against NestJS 12.3.2. The peer range stays `^12.0.0`.
- `avclient generate` no longer renames a Resource named `all` to `allModel`; the server already refuses such a Resource in the Client Contract.

## 1.0.0-rc.11

Published under the `rc` dist-tag before rc.12. It adds Operation Sets (several calls in one request), cached `GET` reads, and a stricter `avLazy`, and it moves the docs. Every ClientContract hash changes, so regenerate your clients. Upgrading from rc.8: see [Upgrading](/docs/upgrading#from-100-rc8-to-100-rc11).

**Operation Sets**

- `POST {api}/_all` answers an Operation Set: several independent operations in one request, under keys the caller names (`{ operations: { <key>: { resource, family, variant, args } } }`). Every entry runs concurrently and exactly as it would through its own route. The answer is `200 A1000` with each key holding that entry's own envelope. With `Accept: application/x-ndjson` it answers one line per entry as each settles, with `Cache-Control: no-store`, and a client that disconnects stops the entries not yet started. The state is seeded once and the principal derived once for the whole request.
- `limits.maxAll` (default 10) bounds the entries in one set and `limits.maxAllConcurrency` (default 4) caps how many run at once, at the root and per layer. Both are part of the ClientContract's limits, so its hash moves. `AvOperationDiagnostic.key` names the entry a failure met.
- The generated client groups the calls made in one tick into one `/_all`, split at `maxAll`. A call still runs when it is made, like `fetch`; new `avLazy(() => call)` makes one only when it is first awaited. A call with `headers` or a `requestId`, a transaction, and any call made with `grouping: false` (per call, or `new AvClient({ grouping: false })`) goes alone. A server without `/_all` gets the calls one by one. A call's `signal` aborts that call only.
- `avClient.all({ ... })` awaits an object of calls: strict by default, or `{ settle: true }` for one settled entry per key. A Resource named `all` is refused at construction (`COMPILER_RESERVED_RESOURCE_NAME`); rename the model or keep it out of the Client Contract.
- On the server, `framework.serverClient.all(entries, { settle?, signal? })` is `avClient.all` in process. `avLazy` is exported from `@aventara/core`; `all` starts its `avLazy` entries itself, at most `maxAllConcurrency` at once. `serverClient` calls stay eager. See [Several operations in one round trip](/docs/operation-sets).
- `@/aventara/universal` in a Next.js app now returns the generated client's own calls, so `signal`, `avClient.all` and `avLazy` reach it. In the browser it groups as before; on the server it groups nothing, and each call is sent from the async context of the code that made it. Before, one queue served every request, so calls from two concurrent requests could share a flush and run with the first one's headers and `state`.
- `avLazy` keeps no answer across requests on a server. The generated client's keeps its answer in a page and none on a server; `@aventara/core`'s keeps none; `@/aventara/universal` exports its own, which keeps one answer per request inside a React render. Before, an `avLazy` made at module scope handed the first request's answer to every request after it.

**Cached reads**

- A `cache({ for, maxAge })` stage (from `@aventara/core`) at `pipelines.cache` of the root or client layer, a Resource, the `find` family or one `find` variant serves those reads as `GET /_resources/<R>/find/<variant>?q=<arguments>&v=<contract hash>` beside their POST. The most specific level wins. A write, a transaction, or the application or agent layer refuses it (`CONFIG_INVALID_VALUE`).
- `for` says who may share one answer: `"user"` (`Cache-Control: private`), `"anonymous"` (`public` for an anonymous caller, `private` for a signed-in one) or `"everyone"` (`public`). Write `for` every time. A `200` carries an `ETag` and `Referrer-Policy: no-referrer`, and a matching `If-None-Match` is `304`. A `q` over `limits.maxRequestBytes` is `413 A2010`, and a `v` that is not the ClientContract's hash is `409 A2005`. Every answer to a `GET`, `/_contract` included, carries `X-Content-Type-Options: nosniff`.
- The ClientContract marks each cached read, so its hash moves. The generated client sends a cached read as a `GET`, alone and never grouped; a URL over 4096 characters is `POST`ed instead. `ctx.$transport.method` is `"POST" | "GET"`. See [Caching reads](/docs/caching-reads).

**Docs and types**

- The docs moved to https://aventara.razor34.dev/framework. Every `docs` link in the error catalog, and every docs link `aventara new`, `aventara init` and `aventara skill` write, now points there.
- `@aventara/core`'s declarations name no platform global: a `signal` is typed by the members core reads, so a project with neither DOM's lib nor Node's types type-checks against it.
- The agent skill's error reference names `all` as a reserved name.

## 1.0.0-rc.10

Published under the `rc` dist-tag before rc.11. It fixes a policy bypass through nested relinks, adds the `/_access/can` route and `$access` on `serverClient`, adds `managedElsewhere`, and tightens policy and startup checks. It raises the Node and Prisma floors. Upgrading from rc.8: see [Upgrading](/docs/upgrading#from-100-rc8-to-100-rc11).

**Security**

- A nested to-one relink could bypass a policy's update scope. In rc.9 and earlier, a to-one `$update` or `$upsert` beside `$connect`, `$connectOrCreate`, `$create`, `$set` or `$disconnect` on the same relation ran the relink first and then wrote the newly linked row, while the update scope, field grants, `grantsOf` and the after check had been asked about the row linked before the call. rc.10 refuses the combination for every caller (`A2004`, one `V1012` issue at the relation) before anything runs, and the argument types reject it. To relink and update, use two writes. A to-many operand may still combine them.
- `@aventara/mcp` pins `@modelcontextprotocol/sdk` 1.32.2 and `zod` `^4.6.7`, which clears six advisories (two high in the SDK, one high in `zod`, three moderate). No MCP API changes.
- An MCP endpoint without `authorization` also requires a loopback `Host` header (`localhost`, `127.x.x.x` or `[::1]`); any other `Host`, or none, is `403`. This closes DNS rebinding.
- An access section's `url` and each verb's `path` refuse control characters, `.`/`..` segments and a bare `/`, so `"/\t/evil.example"` no longer resolves to another host.

**Runtime floors**

- `engines.node` is `^22.23.4 || >=24.22.1`, the Node security releases of 2026-10-20. The bins refuse an older Node in one sentence naming that range.
- The Prisma 7 adapter's peer floor is `^7.10.1`. `aventara new` and `aventara init` install Prisma at the floor, and `aventara init` refuses a project whose Prisma is below it.

**Access seam**

- With `access` configured, `POST {api}/_access/can` answers a page's questions about all of its buttons in one request: one boolean per question, in order. It never answers `403`; it refuses malformed input only. `AvProtocol.bind(framework).handleCan` answers it, and the host mounts it on Express and Fastify. The ClientContract carries an `access` section exactly when `access` is configured.
- `framework.serverClient.$access` exists exactly when `access` is configured: `can(questions)` in process, and `me()` and the provider's other verbs. `AvAccessProvider.client` states where Access is mounted and the verbs it offers. The generated client gets `$access`, and the MCP server a `me` tool.
- A policy engine may answer `grantsOf` and receive `before` in its after check, state typed literals in their wire form, list `unheld` Resources and take `hosted({ held })`.

**Policy and startup checks**

- Writing a reference field itself (`authorId: "u2"`) is held to the target's read scope, as `$connect` is: a row the caller may not read is refused (`A4002`). A row a write names to link that is not there is refused the same way (`A4002`) wherever the target has a scope; before, it answered `A2008` or `A2003`. Without a scope the codes are unchanged. See [A policy engine](https://www.npmjs.com/package/@aventara/core#a-policy-engine) (the `@aventara/core` README).
- A listed update (`afterChecks`) holds a to-one nested `$update` to its row as it was read, and a listed `update.many` or `update.count` that changes fewer rows than it read is refused (`A4002`) and rolled back.
- A model whose table another service owns can be marked `resources.<R>.managedElsewhere: true`: Aventara reads and joins it, and no standard operation writes it. The client and agent Contracts leave it out. A `client.resources` or `agent.resources` entry for it is refused (`COMPILER_UNKNOWN_RESOURCE`).
- The Prisma 7 generate step reads multiSchema's `@@schema("auth")`.
- `mcp.authorization.servers` accepts `http://127.0.0.1:4000` and `http://[::1]:4000` for local development. `localhost` is refused with the address to use, and every server is refused with a query, a fragment, an empty path segment or port 0.
- On PostgreSQL, a listed update no longer refuses an unchanged row, and a scalar list a create left out (stored as `NULL`) answers every list filter as `[]` does. `Bytes[]` columns no longer offer `equals`, `hasEvery` and `hasSome`.
- `aventara-build` reads the project's `.env` files before it runs the configuration, and prints a defect as `String(error)` when its stack is empty. The Next.js scaffold keeps one PrismaClient per generated schema, so `next dev` needs no restart.

## 1.0.0-rc.9

Published under the `rc` dist-tag before rc.10. It adds the Next.js host to the scaffold, `framework.serverClient`, and the access provider. Upgrading from rc.8: see [Upgrading](/docs/upgrading#from-100-rc8-to-100-rc11).

- `aventara new <name> --host next` runs `create-next-app@latest`, then the same `init` steps. `aventara init` tells the host by `package.json` (NestJS 12 or Next.js 16) and refuses a project that depends on both or neither. A Next.js app gets `src/aventara/` (config, adapter, server), an API route, `src/instrumentation.ts` and `src/prisma.ts`, and `serverExternalPackages` in `next.config.ts` so one core and one Prisma client serve every route. `aventara-build --client` writes the browser client with no running server. See [Next.js host](/docs/nextjs-host).
- `framework.serverClient` and `framework.serverClientTx` are the client layer for server code, called with application values (`Date`, `bigint`, `AvDecimal`, `Uint8Array`). Each call runs the same client pipelines, validation, exposure and policy as `framework.client`, with the same answers and errors.
- `createFramework` takes `access`, an access provider: the policy engine and the request state from one object (`policy` and `state({ headers, request })`). `access` together with `policy` is refused at startup. `AventaraModule` seeds each request's `ctx.$state` from the provider's `state`; its own `state` option beside `access` is refused.
- Values and errors from `@aventara/core` are recognized across duplicate copies of the package in one process (Next.js layers, a monorepo): `AvDecimal` and every `AvError` class pass `instanceof`, and the `diagnostics` sink receives reports raised through another copy. A `find.many` selecting a decimal no longer answers `500 A3003` there.
- The agent skill has a section "Calling the API over HTTP", with a working curl example. Run `aventara skill` to refresh it.

## 1.0.0-rc.8

Published under the `rc` dist-tag before rc.9. `1.0.0-rc.5`, `1.0.0-rc.6` and `1.0.0-rc.7` were never published; everything planned for them is in this release, plus the fixes their checks found. It adds two things for people who write a policy engine, fixes what testing a policy engine over HTTP and MCP found, and makes helpers that take or return a call's arguments compile in projects that emit declarations. A project with no `policy` serves the same Contracts and hashes as rc.4, so a client generated against rc.4 keeps working. Upgrading from rc.4: see [Upgrading](/docs/upgrading#from-100-rc4-to-100-rc8).

**Policy engines**

- An engine can check a create whose row reaches another Resource through a relation. Discovery now records, on the end of a relation that holds the reference, which of the target's fields its reference fields name (`Note.campaign`: `referenceFields: ["campaignId"]`, `references: ["id"]`). The engine reads them from the model it is built from or from `framework.contracts.core`, and asks one `exists` about the row they name, such as "a player creates a note only in a campaign they play in". The served Contracts, `/_contract`, the MCP tools and every ClientContract hash are unchanged.
- `fieldsOf({ access: "write" })` also names the action that writes the record, `action: "create" | "update"`, so an engine can lock a field on update and still let a create write it. A read question names none, and an engine that ignores it keeps working.
- `policy.principal` may answer with a promise. A rejection answers `A3000`, as a throw does.

**Fixes**

- A cursor on a row the caller cannot read is answered exactly as a cursor on a row that does not exist, at the root and in a to-many relation. Before, the page started at the hidden row, which told the caller the row exists and where its values sort. On the Prisma adapter a scoped cursor costs one extra lookup.
- A unique update with a nested write (`$create`, `$connect` and the rest) on a row the caller can read but not change answers `A4002`, as the same update without one does. It answered `A2003`. A row the caller cannot read still answers `A2003`.
- The `exists` questions a policy engine is asked select the Resource's primary identifier, never another unique field such as a governed `email`.
- Helpers that read the Core Contract compile in projects that emit declarations. A function returning a Resource or a field of `framework.contracts.core` without a return type, such as `core.resources[resource]?.fields[relation]`, failed `nest build` and `tsc` with `"declaration": true` (`TS2883`, or `TS2742` on TypeScript 5.9). `@aventara/core` now exports the types the Core Contract is written with: `AvCoreResource` (a Resource), `AvCoreField` (one of its fields) and `AvCoreRelationField` (a relation field, with the target fields its reference names in `references`).
- A policy's startup check states the path once: `CONFIG_INVALID_VALUE at policy.engine.governed.Nope: "Nope" is no Resource of the Core Contract`. Each diagnostic's `message` no longer starts with its `path`; read the path from `path`.
- Typed policy engines compile in projects that emit declarations. An engine written `as const satisfies AvPolicyEngine` failed `nest build` and `tsc` with `"declaration": true` (`TS2883`, or `TS2742` on TypeScript 5.9). A read question's `action` is now typed `undefined`, so an engine can write `fieldsOf({ resource, access, action })` for either question.
- `AvConstructionError.message` names the first problem and how many more there are, for example `Aventara framework configuration validation failed: CONFIG_INVALID_TYPE at adapter.execute: adapter.execute must be a function (+2 more)`. `stage` and `diagnostics` are unchanged; code that compares the message to the old sentence should compare `error.stage`.

**Declarations and types**

- Helpers typed off the façades compile in projects that emit declarations. A function that took `Parameters<AppFramework["application"]["Post"]["find"]["many"]>[0]` and returned its `where`, or built a new one from it, without a return type failed `nest build` and `tsc` with `"declaration": true` (`TS4023`: `has or is using name 'ScalarFilterOperands' … but cannot be named`, usually beside `TS7056`). A nested write's data could fail the same way, and a nested `$update`'s `where` was written into the `.d.ts` as `any`. The declaration now names the argument types `@aventara/core` exports (`AvWhereInput`, `AvCreateDataInput`, `AvUpdateDataInput`). See [Server-side usage](/docs/server-side-usage#a-helper-that-takes-or-returns-arguments).
- New exports from `@aventara/core`: `AvScalarFilterOperands` (one field's filter operators), `AvScalarWhereInput` (the `where` of a nested `$update` or `$delete` that takes plain fields only), `AvNoAdvertisedMember` (a write member that advertises nothing; it takes `{}`), and `AvSqlStatementBuilder` and `AvSqlStatementValue` (the type of `framework.appTx.$sql` and the values it binds). A method returning `framework.appTx.$sql` failed with `TS2883` (`TS2742` on TypeScript 5.9) before.
- `framework.execute` and `framework.executeTransaction` take request types exported from `@aventara/core`: `AvOperationRequest` and `AvTransactionRequest`, each with an application, client and agent member (`AvApplicationOperationRequest`, `AvClientOperationRequest`, `AvAgentOperationRequest`, and the three `…TransactionRequest`), and `AvRequestProtocol` for a remote request's `protocol`. They were named from `@aventara/core/internal` (`FrameworkOperationRequest`, `FrameworkTransactionRequest`, `ClientProtocolIdentity`, ...) and are gone from there; change the import.
- Reading a projecting variant's argument type (`Parameters<…["find"]["many"]>[0]`) type-checks faster: about 6,000 type instantiations over a three-field model, where rc.7's build took about 29,000. The part of the argument other than `select` and `include` is marked `NoInfer` in the call's parameter, so an editor shows it as `NoInfer<Omit<…>> & …`. What a call accepts is unchanged.
- A create's `data` type states each required field once, as a required member (`Readonly<{ title: string; } & { body?: … }>` in an editor's expanded hover). Before, a required field appeared as an optional member beside a separate `{ readonly title: WrittenValue }`. What a create accepts and refuses is unchanged.

**Discovery artifact and build**

- The discovery artifact's `referentialActions.<Resource>.owningEdges[]` call the fields that hold the reference `referenceFields`; they were `references`, which a model's relation fields use for the target's fields. Regenerate the artifact (`npm run aventara:prepare`). Only those keys change: the model hash and the prebuilt Contracts file are the same. See [Upgrading](/docs/upgrading#5-the-discovery-artifacts-referencefields).
- `aventara-build --check` says what changed when a file is stale, in the words of the `AVENTARA_PREBUILT_STALE` warning at startup: the `@aventara/core` version that wrote it against the installed one, a file format or protocol version that differs, the Resources that changed, are new or are gone, the configuration or model outside the Resources, or a file that no longer reads as a prebuilt Contracts file. See [CLI reference](/docs/cli-reference#aventara-build).

**Rebuild**

- The discovery artifact's model hash changes, and so does the fingerprint of a prebuilt Contracts file. Run your generate step and `aventara-build` again (`npm run aventara:prepare` in the scaffold; `pnpm run aventara:prepare` with pnpm, `yarn aventara:prepare` with yarn). Until you do, the prebuilt file reads as stale (`AVENTARA_PREBUILT_STALE`) and the Contracts compile at startup.

## 1.0.0-rc.4

Published under the `rc` dist-tag before rc.8. It adds `@aventara/build`, a build step for serverless and edge starts, changes the scaffold's configuration shape, and adds a policy seam for access rules. A project with no `policy` keeps the Contracts and hashes it had in rc.3, so a client generated against rc.3 keeps working. Upgrading from rc.3: see [Upgrading](/docs/upgrading#from-100-rc3-to-100-rc4).

**Build-time Contracts**

- New package `@aventara/build`, a development dependency with the bin `aventara-build`. It runs `src/aventara.config.ts` and `src/aventara.adapter.ts` without a database client, compiles the Contracts with your `@aventara/core` and writes `contracts.generated.ts` (`aventaraContracts`). A serverless or edge entry passes it to `createFramework` as `prebuilt`, so a cold start loads the Contracts instead of compiling them. A configuration that startup would refuse fails the build with the same diagnostics, and `aventara-build --check` writes nothing and exits 1 when a generated file is missing or stale. A file that does not match the running framework is ignored whole: the framework compiles at startup as it did before and warns once with `AVENTARA_PREBUILT_STALE`. See [Deploying](/docs/deploying#build-time-contracts) and [CLI reference](/docs/cli-reference#aventara-build).
- `aventara-build` also writes `resources.generated.ts`, the tree of your `defineResource` results from `src/resources/**/*.resource.ts`, and `computed-fields.generated.ts`, which fields your write compute fills. The scaffold takes its Resources from the tree (`resources: aventaraResources.root`), so a new Resource file needs no configuration edit, and two definitions of one Resource stop the build. See [Configuration](/docs/configuration#the-generated-resource-tree).
- The scaffold's `src/aventara.config.ts` is now a plain `export const aventaraConfig = { … } as const` with no adapter. A new `src/aventara.adapter.ts` default-exports `describePrismaAdapter({ discovery, provider, driver })`, and `app.module.ts` joins them with `createPrismaAdapter({ ...adapter, client: prisma })`. `aventara:prepare` ends with `&& aventara-build`.
- `aventara-prisma7-generate` no longer reads your configuration. With `--config`, the discovery artifact imports the computed fields from the file `aventara-build` writes. `readConfigComputedFields`, `AvPrismaConfigReaderError` and `ConfigComputedFieldsReading` are removed from `@aventara/prisma7-adapter/generate`.
- All of Aventara's generated files sit in one directory. In a project whose Prisma client is generated into `src/generated`, `prisma generate` used to delete the files `aventara-build` wrote there; they now go beside the configuration's `aventaraResources` import, and `.gitignore` gets one `/src/aventara/` line for all four files.

**Access policies**

- `createFramework` takes an optional root `policy: { engine, principal }`. The engine answers three questions (`can`, `scopeOf`, `fieldsOf`, each now or as a promise), and `principal` derives the caller from `ctx.$state`. Core never imports an engine; any object with that shape works.
- Client and agent requests are checked, and an application call is checked when it names a principal: `framework.application.Note.find.many(args, { as: user })`. A refusal is `403` `A4002`. The read scope is added to the root `where`, every to-many include and its count, and every relation filter. A to-one include of a row out of scope refuses the request instead of returning `null`.
- Fields the engine marks as governed are left out of every default projection and carry `governed: true` in the Contracts. Name one to get it: `select: ["$defaults", "email"]`, where `$defaults` is the level's default projection. A filter or sort by a governed field is checked before the query runs.
- Writes are checked too, nested writes included. The fields a write sends must be within the caller's write grant. An update or delete acts only on rows the caller may both read and change. An update that moves a row out of what the caller reads, or fails an `after` condition, is rolled back with `A4002`. One failed check in a nested write rolls the whole write back.
- A single-row update or delete of a row the caller cannot read answers `A2003`, the same as a row that does not exist, and a unique read of a row outside the read scope is a miss in the same way. A row the caller can read but not change answers `A4002`. See [Error codes](/docs/error-codes#a4002).
- A checked write costs few round trips. On PostgreSQL: `create.one` 1 (was 3), `delete.unique` 1 (was 4), `update.unique` 3 (was 5), `update.many` 3 (was 4), `update.count` 3 (was 5). Reads, and a framework without a `policy`, are unchanged.
- `policy` and `prebuilt` are root-only. A `policy` that names a governed field or path the Core Contract does not have is refused at startup, with a `CONFIG_…` code that names the rule.

**Types**

- A service method can return any façade node or variant without a return type. Under `declaration: true` (a Nest build) the declaration file now writes a short reference, under half a kilobyte per method, where it wrote the whole Contract view (about 440 KB per method over 50 Resources). A method that returns a variant such as `this.framework.application.Post.find.many` no longer needs an annotation, and one that returns a transaction variant no longer runs the compiler out of memory. An annotation you wrote keeps working. See [Server-side usage](/docs/server-side-usage).

**Performance**

- Reads are faster: the read-only copies that computed fields and hooks are given cost about half what they did, a row whose computed field returns a value at once no longer waits a turn per row, and the MCP endpoint builds its JSON Schema validator once instead of on every request. What stages are told, the order they run in and what a request answers are unchanged.

## 1.0.0-rc.3

Published under the `rc` dist-tag before rc.4. Fixes found while testing rc.2: no configuration key moves, nothing is renamed, and the contract hash does not change. Upgrading from rc.2: see [Upgrading](/docs/upgrading#from-100-rc2-to-100-rc3).

**Writes**

- An empty boolean node in the `where` of a write is refused, as an `undefined` there is, and nothing runs. In `update.many`, `update.count`, `update.first`, `delete.count`, `delete.first` and a to-many `$update` or `$delete`, an empty `NOT: {}`, `AND: {}` or `[]`, `OR: []`, or an `AND`/`OR` entry `{}`, at any depth, answers `422` `A2004` with a `V1001` issue at the node. Before, the ORM read it as no condition: `delete.count({ where: { NOT: {} } })` deleted every row, and `delete.first` with one deleted an arbitrary row. A `where` that is `{}` itself still means every row, reads pass empty nodes through as before, and a to-one relation's `{ author: {} }` still matches the rows that have a related row. See [Filtering](/docs/filtering-sorting-paging#and-or-not).
- An issue inside one entry of a to-many directive's array names the entry's index, such as `["arguments","data","posts","$update",1,"data","category"]`. This holds for `$create`, `$connect`, `$connectOrCreate`, `$update`, `$delete`, `$upsert`, `$set` and `$disconnect`.
- On PostgreSQL, a `@unique` value too long for its index is answered `422` `A2004` with one `V1004` issue at `["arguments"]`, instead of `500` `A3001`. The issue's message for a value too long now reads `The database refused this value: it is longer than the database can hold for its column.`

**Computed values**

- A value a compute stage writes to a field the caller's layer hides is judged by the root's validators and Json shape. A value they refuse answers `500` `A3000`, with an `AvComputedValueError` in the `diagnostics` sink and nothing of the hidden field in the answer. Before, a hidden shaped Json field was not judged at all, and a hidden field's own validators answered the caller `A2004` at the hidden field's path. See [Field validators](/docs/field-validators#where-they-run).

**Types**

- A `client` or `agent` list entry that names what its parent hid now names the sentence when written inline in `createFramework` or `AventaraModule.forRoot` too, where it read `Type 'string' is not assignable to type 'never'`. Inline or not, the error ends at `Property '"Error: client cannot expose 'User.internalNotes': hidden by root"' is missing in type …`.

**Generate step and CLI**

- `aventara-prisma7-generate` refuses a `--provider` that the schema's `datasource` block contradicts, naming the flag to pass; PSL's `postgres` counts as `postgresql`. Before, a wrong flag wrote the wrong provider into the artifact and the wrong filter modes into the contract.
- When the file system refuses the artifact file (`--out`), the generate step says so in one sentence naming the file and why, and leaves no staged file behind. Before, it printed a stack trace.
- A refusal from `aventara` that quotes a failed command's output (`npm install`, `nest new`) ends with that output as written, without an extra period.
- The error catalog (`AvErrorCatalog`, `ERRORS.md`) now describes `A2004`, `V1001` and `V1004` as the code answers them. See [Error codes](/docs/error-codes).

## 1.0.0-rc.2

Published under the `rc` dist-tag before rc.3. Upgrading from rc.1: see [Upgrading](/docs/upgrading#from-100-rc1-to-100-rc2).

**Smaller declarations**

- The discovery artifact exports the model's type by name, `AvModel`, and declares `model` with it. A project that emits declarations (Nest's default) writes the name instead of the whole model: over 50 models, the scaffold's `aventara.config.d.ts` goes from about 485 KB to under 1 KB, and a `buildFramework` / `AppFramework` module from about 930 KB to under 1 KB. Run `aventara:prepare` to regenerate the artifact.

**Types**

- TypeScript 5.7 is the floor: the Prisma adapter's `typescript` peer is `>=5.7.0 <7` and the client generator's `>=5.7.0`. Under 5.5 and 5.6 a variant's stages written inline in `createFramework` were told `unknown` arguments.
- A variant's guards, pipes and filters run before write compute, so their typed arguments no longer require any field of a create (create data, an upsert's `create`, nested creates): a pipe may return a create without a field `compute.create` fills. Hooks and interceptors keep the requirements.
- A `client` or `agent` layer under `exposed: false` that names what its parent hid is a type error that now ends with a sentence naming the key and who hid it, such as `Error: client cannot expose 'User.internalNotes': hidden by root`.

**Computed values**

- `compute.create` and `compute.update` values must pass the field's validators. One that does not is answered `A2004` at the field, like any refusal; a value of the wrong type stays `A3000`, with the details on an `AvComputedValueError` in the `diagnostics` sink. `compute.read` values are not judged.
- Validators now run after write compute, on every value that is written, so they see the piped and computed value. A call judges once.
- A pipe's output that fails Aventara's own checks (a wrong type, an unknown key, a required field it dropped, a reference written twice) answers `500` `A3004`, and so does a reference a compute stage wrote twice. A compute stage returning a value of the wrong type stays `A3000`.

**`undefined` values**

- An explicit `undefined` in write data counts as not sent, the same as leaving the key out: an optional field is omitted, an update leaves the field untouched, and a required create field is missing (`A2004`, `V1000`). This holds for server-side calls, `ctx` calls, pipe output and transaction steps. Before, it was refused with `V1001`.
- The generated client refuses `undefined` in a filter, a unique selector or a cursor (and a `where`, `cursor`, `limit` or `offset` key set to `undefined`; leaving the key out still means no filter) before anything is sent, with `AvValidationError` `A2004` / `V1001` at the same path the server uses. Before, JSON dropped the value and the request matched every row: `update.many({ where: { id: undefined } })` updated the whole table. Regenerate the client to get the check.
- `undefined` inside a `json` value becomes what JSON makes of it on every surface: a key holding it is left out, and an array element holding it is `null`. In rc.1 server-side calls refused the key with `V1001`, and a hole in an array was dropped, shifting the elements after it. Regenerate the client.

**Writes**

- One scalar action object holds one directive: `{ score: { $increment: 1, $decrement: 2 } }` is a type error and is refused with `A2004` / `V1001` at the field. In rc.1 the ORM refused it with `500` `A3001`.
- A `$divide` by zero is answered `422` `A2004` / `V1004` with the database's reason. In rc.1 it answered `500` `A3001`.
- A Json value whose top level is an object of `$` keys answers `A2004` / `V1006` in a plan step too. Before, it answered `A2007` / `V1016` there.
- A relation written together with its reference field (`V1012`) is refused before any guard, pipe or compute stage runs, and in a plan before the transaction opens. In rc.1 the developer's stages ran first.

**Filters**

- `mode` takes `"default"`, `"sensitive"` or `"insensitive"`, and each field lists the modes it offers in the contract (`filterModes`, `pathFilterModes`). An unoffered mode is a type error and is refused with `A2004` / `V1006` before the database is asked. With Prisma 7: PostgreSQL offers all three (a whole `Json` document not `"insensitive"`, which PostgreSQL could not run and answered `A3001`); SQLite offers `"default"`. Run `aventara:prepare` and regenerate the client.
- `mode`, `isEmpty`, `path` and a `Json` field's `string*` operands of the wrong type (`isEmpty: 3`, `mode: "loud"`, `path: "a.b"`) are refused with `A2004` / `V1001` at the operand. Before, they reached the ORM and answered `A3001`.
- `not` holding operators negates the whole object, with SQL's rule for unknown rows (a `NULL` or missing value matches neither). In rc.1 the Prisma adapter matched every row for a `Json` field's `not` with operators (updates and deletes included), matched no row for `not` with two operators, and answered `500` for `mode` inside `not`.
- Each filter object stands alone: a `mode` or `path` with no operator beside it is refused with `A2004` / `V1001` and is a type error.
- A value the database refuses (out of range, a NUL character in PostgreSQL text, too long for its column, an invalid character) is answered `422` `A2004` with the database's reason instead of `500` `A3001`.
- On D1, a `BigInt` beyond ±(2^53 − 1) (written, compared or in `$increment`) is answered `422` `A2004` / `V1004` at the value, instead of `500` `A3001`.
- `AvProtocol.handleTransaction` copies a parsed plan when it is called, and a `$sql` step never runs a getter inside an object carrying `$ref`.
- A server-side `appTx` builder never runs a getter inside an object carrying `$ref`, and `AvProtocol.handleOperation` copies a parsed body when it is called, as documented.
- Clearer `orderBy` refusals: a `$ref` in `orderBy`, and a malformed null ordering, say what is wrong.
- `AvJsonValue` admits a property holding `undefined`.
- On a `Json?` field, writing `null` stores the database `NULL`, and `field: null` / `equals: null` match every row that reads back `null`. In rc.1 the Prisma adapter stored a JSON `null`, `equals: null` matched only JSON `null`s, and `field: null` answered `500` `A3001`.
- An empty to-one relation filter (`{ author: {} }`) matches the rows that have one. In rc.1 the Prisma adapter matched every row, and its `NOT` did too, so `delete.count({ where: { NOT: { author: {} } } })` deleted every row.
- In a filter, `mode`, `isEmpty` and `path` set to `undefined` are refused (`A2004`, `V1001`), like every other operator. Before, they reached the database as no condition.

**MCP**

- A request with no bearer token, or with another scheme, gets `401` with `WWW-Authenticate: Bearer resource_metadata="..."` and no `error` code. A bad bearer token keeps `error="invalid_token"`.
- A `verify` that throws is answered `401` and reported to the `diagnostics` sink (`kind: "mcp"`).
- With `mcp` configured and `@aventara/mcp` missing, the startup error prints `npm install --save-exact @aventara/mcp@<version>` with your `@aventara/core` version.

**CLI**

- An agent skill for your AI coding agent: `aventara new` and `aventara init` write `.claude/skills/aventara/` (`SKILL.md` and `reference/config.md`, `stages.md`, `recipes.md`, `errors.md`) and a short Aventara section in `AGENTS.md`, between `<!-- aventara:start -->` and `<!-- aventara:end -->`. `CLAUDE.md` is never written.
- `aventara skill` refreshes those files for the `@aventara/core` installed in the project. It keeps a skill file you changed (`--force` replaces it) and replaces only the marked section of `AGENTS.md`.
- The scaffold's `aventara:prepare` script passes `--config src/aventara.config.ts`, so the generated types know which fields your configuration computes.

## 1.0.0-rc.1

Published under the `rc` dist-tag before rc.2. Upgrading from rc.0: see [Upgrading](/docs/upgrading#from-100-rc0-to-100-rc1). Every application's client contract hash changes (the contract now lists `maxJsonDepth`), so regenerate the frontend client.

**Breaking: the configuration has a new shape**

- The mount path's key is `api` (it was `entrypoint`), read back as `framework.api`. `entrypoint` is refused with `CONFIG_MOVED_PROPERTY`. The frontend's `entrypoint` (the server's URL in `framework.client.ts`) keeps its name.
- Every layer (the root, `application` and `client`) holds the same six keys: `exposed`, `exemptions`, `transactionsStyle`, `limits`, `pipelines` and `resources`. Everything about one Resource lives under `resources.<Resource>`: stages per Resource, family and variant, its transaction stages, and its fields with their `definition` and `pipelines`. See [Configuration](/docs/configuration).
- The rc.0 keys are refused at startup with `CONFIG_MOVED_PROPERTY`, naming the new place: `restrictions` (now `exposed` + `exemptions`), `fields` (now `resources.<R>.fields.<f>.definition`), `behaviors` (now `resources.<R>.fields.<f>.pipelines.compute`), `transactions` (now `transactionsStyle`), and `before`/`after` directly in `pipelines` (now `pipelines.hooks`). In a configuration TypeScript checks against your model, each is a type error at the key first, and so is any key that has no place where it is written.
- A field is defined at the root only. A `definition` in `application` or `client` is refused (`CONFIG_FORBIDDEN_IN_OVERLAY`). On a discovered field you may restate the adapter's `type`, `nullable` and `list`, and give a Json field its shape; a configured field's `format` must be one of zod's named string formats.
- `@aventara/core/json` is now `@aventara/core/avz`. `AvZ` is the same.
- `defineFields` is gone. `defineResource<Model>()("Post", rootBlock, { application?, client? })` defines one Resource's configuration in its own module, its root block and its overlay blocks, each typed as it is in place. It returns `{ root, application?, client? }`, to spread as `resources: { ...post.root }` and `client: { resources: { ...post.client } }`.

**Breaking: exposure replaces restrictions**

- `exposed` is a layer's default and `exemptions` lists the entries that are its opposite: with `exposed: true` they are what to hide, with `exposed: false` the only things exposed. A list always means "exempt these" (rc.0's `filter: ["equals"]` meant "keep only `equals`"). See [Exposure](/docs/exposure).
- Overlays only narrow. An overlay can no longer bring back what the root hid; that is refused, and the message names the other overlay to hide it in instead. An overlay that sets `exemptions` must set its own `exposed`.
- Every name in `exemptions` must exist and be offered by the adapter. A unique operation left without an identifier is refused (`COMPILER_MISSING_IDENTIFIER`) instead of disappearing. Where a relation is projected or written is the adapter's and cannot be narrowed.
- `aventara init` and `aventara new` write `exposed: true` into `src/aventara.config.ts`, with a comment linking the exposure page.

**Breaking: required create fields are typed**

- Each Resource's contract states what a create requires (`createRequirements`: `required` fields, `oneOf` required relations with their reference fields, and `parentSupplies` for nested creates), per layer. The generated client, `framework.application`, `framework.client`, the transaction builders and a stage's `ctx` require it: leaving out a required field, or writing a required relation neither way or both ways (`author` and `authorId`), is a type error. The runtime answers what it answered before (`A2004` with `V1000`, or `V1012` for both). See [Relations and nested writes](/docs/relations-and-nested-writes#required-relations-and-fields).
- The Prisma discovery artifact carries the requirements in its model (format 3): regenerate it with `npm run aventara:prepare`. The client contract hash changes for every schema with a required field.
- A field a pipe fills on the server is now required of callers. Give it a `compute.create` stage or a database default, or have callers send it.
- A layer that can still create a Resource can no longer hide a required field (or exempt its `create`), or a required relation together with a field that holds its reference (any one field of a composite reference), unless a `compute.create` stage fills it. Startup refuses it with `COMPILER_HIDDEN_REQUIRED_FIELD`, naming the layer, the Resource and the field. Keep the field exposed, move the pipe's value into a `compute.create` stage, or exempt the create operations. See [Exposure](/docs/exposure#creates-need-what-they-require).
- A `create.many` or `create.count` record cannot write a relation, so each record needs the reference field (`authorId`), in the types and at runtime (`V1000` at `data.<n>.authorId`). A layer that hides `authorId` while it keeps those variants is refused at startup, even with `author` exposed: keep `authorId`, give it a `compute.create`, or exempt `create.many` and `create.count` there. See [Exposure](/docs/exposure#bulk-creates-need-the-reference-field).
- A `compute.create` written inline in `createFramework({ ... })` counts in the create types without annotations, at the root and in an overlay. A `create` or `update` stage's `field` and `data` are keyed by `string`.

**Breaking: `Av` names**

- Every public type and class is `Av` plus what it is: `AvError`, `AvConfig`, `AvFramework`, `AvGuard`, `AvContext`, `AvConstructionError`, `AvDecimal`, `AvContractClient`, ... The generated client's names follow (`AvValidationError`, `AvNotFoundError`, `AvTransportError`, `AvCallOptions`, ...), as do `@aventara/client`'s, `@aventara/testing`'s and the Prisma adapter's. `PipelineContext` is `AvContext`, and `ComputeContext` is `AvComputeContext`, a compute stage's read-only `ctx`. Functions keep their names. No aliases.

**Breaking: server-side calls return data and throw**

- `framework.application`, `framework.client` and `framework.transaction` settle like the generated client: they resolve the data (a committed transaction its steps' results in order) and throw every failure as an `AvError` subclass, `AvValidationError`, `AvNotFoundError`, `AvConflictError`, `AvAuthError`, `AvInternalError`, `AvProtocolError` or `AvContractMismatchError`, now exported from `@aventara/core`, by the same code table as the generated client. A stage's `ctx` calls throw them too. `error.code` and `error.cause` are what the envelope carried. `framework.execute` and `framework.executeTransaction` still answer the envelope. See [Server-side usage](/docs/server-side-usage#errors).

**Breaking: pipelines**

- Every framework member of `ctx` starts with `$`: `ctx.$operation` (`{ resource, family, variant, nested }`), `ctx.$args`, `ctx.$origin`, `ctx.$requestId`, `ctx.$transport`, `ctx.$contract`, and the new `ctx.$state`. A model whose name starts with `$` is refused (`COMPILER_RESERVED_RESOURCE_NAME`).
- One stage order: guards, pipes, validators, interceptors, `before` hooks, the operation, `after` hooks, interceptors unwinding, filters. Every interceptor wraps every hook (in rc.0 every `before` hook ran ahead of every interceptor), and an overlay's `after` hooks run before the root's. A guard, a pipe's output or a validator that refuses a call runs no interceptor and no hook. In a transaction, every step's guards, pipes and validators run before it opens, so a refused step opens nothing. See [Pipelines](/docs/pipelines#order).
- Data is read-only once final. Only a pipe changes the arguments, by returning new ones; changing `args` or `ctx.$args` in place throws a `TypeError`. What the validators checked is what the adapter writes. An `after` hook gets a frozen copy of the result. See [Read-only data](/docs/pipelines#read-only-data).
- Nested writes run the target Resource's own guards and field stages. A nested `$create` of a `Category` under `Post.create` is refused when `Category`'s create guard refuses it (`A4001`).
- A transaction has one origin. A list that mixes `appTx` and `clientTx` steps is a type error, and `framework.transaction` refuses one that gets past the types: `A2004` with the new issue code `V1020`.
- A Json field's shape is one of its validators. It is checked where validators run, after every pipe (in rc.0 it was checked before the pipes), and its issues come in the order the call wrote the fields, with the other validators'. Before the pipes the framework only checks that the value is plain JSON. A field or operation pipe whose Json output breaks the shape is answered `A2004`, not `A3004`.
- A Resource's transaction filters are the transaction's outer layer: an error a step throws that its own filters leave unhandled continues to them before it is answered. A transaction interceptor's `next()` throws the failed step's `AvError` (`AvNotFoundError` for a unique miss), and catching it still rolls back. See [Pipelines](/docs/pipelines#resource-transaction-stages).
- A compute stage receives `{ field, value, data, ctx }` (`record` on read); its `ctx` is read-only (`AvComputeContext`). Compute stages chain across layers (the root's runs first, the overlay's gets its result); `false` no longer turns a stage off. An upsert computes its branches with `compute.create` and `compute.update`.

**New**

- The `agent` layer, for AI agents served over MCP: the six layer keys plus `extends` (`"client"` by default, `"application"` or `"root"`). It narrows that layer's view, its stages run after that layer's, and each stage sees `ctx.$origin === "agent"`. It compiles to `framework.contracts.agent`, with its own hash. `AvProtocol.bind(framework, { origin: "agent" })` runs agent calls through the same validation as HTTP calls. See [The agent layer and MCP](/docs/configuration#the-agent-layer-and-mcp).
- `mcp` turns MCP on: a mount path, or `{ path, authorization: { servers, verify } }` for OAuth. The resolved endpoint is `framework.mcp`. `@aventara/mcp` serves it: install it beside `@aventara/nest`, which mounts it. See [MCP](/docs/mcp).
- Stages at every level: `resources.<R>.pipelines`, `.operations.<family>.pipelines`, `.operations.<family>.<variant>.pipelines`.
- Field stages: [validators](/docs/field-validators), pure field `pipes`, field write `guards` (a relation field's guard covers `$connect` and friends).
- Field validators, written with `AvZ` in zod's check vocabulary (`AvZ.maxLength(80)`, `AvZ.gte(0)`, `AvZ.email()`, `AvZ.maxItems(5)`, ...). They are part of the contract, the server checks them after the guards and pipes, before any interceptor or hook and before a transaction opens, and the generated client checks them before it sends. A failure is `A2004` with `V1003` or `V1004`, and each issue carries `check` and `params`. Json shapes take the same checks: `AvZ.string().check(AvZ.maxLength(80))`.
- Resource transaction stages, `resources.<R>.transactions.pipelines`: once per transaction with a step on R, inside it, seeing the whole plan.
- `forceTransaction` on a family or a variant: a plain call runs as a one-step transaction, so its after hooks commit with the write or not at all.
- `ctx.$state`: one writable object per request, shared by every stage, a transaction's steps and the ctx calls they make. Declare its members by augmenting `AvState`. Seed it with `AventaraModule.forRoot({ state: (req) => ({ user: req.user }) })`, or per call with `{ state }` beside `requestId`. See [The pipeline context](/docs/pipeline-context#request-state).
- `ctx` is the framework's executor: `ctx.<Resource>.<family>.<variant>(args)` (raw, application-origin, joins the current transaction), `ctx.$sql` (outside a transaction, a plain statement with no transaction around it) and `ctx.$transaction(async (tx) => ...)`. See [The pipeline context](/docs/pipeline-context), with an outbox and a likes-counter recipe.
- A stage registered on one operation (`operations.<family>.<variant>.pipelines`) gets `ctx.$args` typed as that operation's arguments, read-only, and a pipe there takes and returns that type. See [Typed arguments](/docs/pipeline-context#typed-arguments).
- `framework.appTx.$sql`, a bound tagged-template SQL step in an application transaction. See [Transactions](/docs/transactions#sql-steps-apptxsql).
- A new limit, `maxJsonDepth` (default 64), for the depth of a Json value: `A2009` with the new code `V1021`.
- A `where` offers each field only the filter operators that field allows, in `framework.client`, `framework.application`, the transaction builders and the generated client.
- A project made by `aventara new` or `aventara init` has a `diagnostics` sink: it logs the raw error of a server failure, with its stack, through Nest's `Logger`.
- A server method that returns a call's result without a return type compiles in a project that emits declarations (Nest's default), Json shapes and transaction handles included. The new type exports `AvZShapedSchema` (`@aventara/core/avz`) and `AvOperationHandle` (`@aventara/core`) are what such a declaration names.

**Fixes and behaviour changes**

- A `$connect` to a record that does not exist answers `404 A2003` (it was `422 A2004`), also inside a transaction. On `update.first` it was `A2014`; a duplicate value through `update.first` is now `409 A2008` (it was `A3001`).
- `A2001` says `The requested Resource is not available.` and `A2002` says `The requested operation is not available on this Resource.` A transaction step with an unknown operation carries the same issue message as a single call.
- A `$ref` with no `fingerprint` is `A2004` / `V1000` (it was `A2007` / `V1017`).
- Operators inside `not` are checked against the field's allowed operators at every depth, and each object `not` counts toward `maxNestingDepth`.
- A forced operation no longer commits a failed step when a transaction interceptor catches the rollback. A transaction interceptor that calls `next()` twice or never rolls back with `A3002`.
- A `compute.read` dependency may be a field the root hides; it is read for the compute and never returned. The renamed compiler codes are `COMPILER_MISSING_READ_COMPUTE` and `COMPILER_INVALID_COMPUTE_DEPENDENCY`.
- Field write guards and field pipes are dispatched from lists planned at startup: a call to a Resource with none does no field-stage work, and a `create.many` reads its records for guards only when a guarded field is registered.

## 1.0.0-rc.0

Upgrading from pilot.4: see [Upgrading](/docs/upgrading#from-010-pilot4-to-100-rc0). The renames and behaviour changes are marked **Breaking** or **Behaviour change**; nothing sent over HTTP changes.

**Breaking**

- `scope` is now `origin`. Where a request came from (`"application"` or `"client"`) is `ctx.origin` in every guard, pipe, hook, interceptor and filter, in the context a computed field's behavior receives, in every diagnostic your `diagnostics` function receives, and in the request objects `framework.execute` and `framework.executeTransaction` take. There is no alias: replace `scope` with `origin`. The deprecated type `OperationScope` is gone; use `RequestOrigin`. The Nest log line for an internal failure now reads `(client origin, request ...)`.
- `@aventara/core` exports fewer names. Every name removed was undocumented, and every documented name is still exported. What Aventara's own packages need moved to `@aventara/core/internal`, which is not public API: it has no stability promise and may change or disappear in any release. Applications import from `@aventara/core`.

**Transactions**

- `$ref` works almost anywhere a value does. A step can use an earlier step's result in `$connect`, `$disconnect`, `$set` and the `where` of `$connectOrCreate`; in a `cursor`; in a unique `where`; in any filter operator at any depth, `AND`, `OR`, `NOT` and relation filters included; and at any depth of nested writes (the data of `$create`, `$update` and `$upsert`, and the `where` of `$update`, `$delete` and `$upsert`). The typed builders and the generated client accept a reference exactly where the server does: of the field's own type, nullable only for an equality on a nullable field, a list field for `in`, `notIn`, `hasEvery` and `hasSome`. An equality with a nullable source matches the rows where the field is unset, which can be many rows; comparison and text operators, unique keys and cursors refuse a nullable source (`A2007` / `V1011`). A reference in an `orderBy` or in a projection's `where` is still refused. See [Transactions with $ref](/docs/transactions-with-ref).

**Typed JSON**

- A `Json` field can have a type. Build a shape with `AvZ` from the new entry `@aventara/core/json` and declare it under `fields`. Server code and the generated client read and write the field as that type, and every write is checked before the database is asked, with one issue per problem at its exact path (`V1000`, `V1001`, `V1002`, `V1004`, `V1005`). Shapes are types only, with closed objects; reads and filters are never checked. The shape is part of the client contract, so declaring one changes the hash: regenerate the client. See [JSON fields](/docs/json-fields).

**Type-checking and validation**

- Pipeline callbacks type-check in an `as const` configuration. A guard, pipe, hook, interceptor or filter annotated with `Guard`, `Pipe`, `BeforeHook`, `AfterHook`, `Interceptor` or `Filter`, with no model type, is accepted wherever one typed for your model is, so the `Pick<PipelineContext, ...>` workaround is no longer needed (it keeps working). See [Pipelines](/docs/pipelines#typing-a-stage).
- A `null` in an operator that cannot take it is a `422`, not a `500`. `gt: null`, `contains: null`, `in: null` and the rest answer `A2004` / `V1001` at that operator, and are type errors. `equals: null` and `not: null` are unchanged.
- A relation filter in a nested `$update` or `$delete` is a `422`. Through a to-many relation on Prisma 7, the nested `where` takes plain fields only; a relation filter there answers `A2004` / `V1006` before the database is asked (it was `500` `A3001`), and is a type error. A to-one relation keeps relation filters. The contract states the limit, so the hash changes for a schema with a to-many relation: regenerate the client.

**Fixes**

- `framework.client` and `framework.application` types follow your restrictions. Hidden fields, turned-off `select`, `filter`, `order`, `create` and `update` capabilities, and disabled operations are now reflected per layer, like the generated client. A field hidden at the root is hidden on `framework.application` too. Filter operator narrowing is still not reflected in types.
- A pipeline stage's issue keeps its path inside a transaction. It arrives at `["operations", i, "args", ...]`.
- Every transaction error path is the literal address in the request body. Argument issues are at `["operations", i, "args", ...]`; a step's own defects are at `["operations", i, "resource"]`, `"family"`, `"variant"`, `"fingerprint"`, an unknown key, or `["operations", i]`. See [Error codes](/docs/error-codes#v-codes).
- An unavailable operation points at `["family"]` or `["variant"]` (`A2002` / `V1006`), never `["operation"]`.
- `deliberate` is readable on every diagnostic your `diagnostics` function receives; only operation diagnostics ever set it.

**Server-side calls**

- Behaviour change: server-side calls copy what you pass. `framework.application`, `framework.client`, `framework.execute`, `framework.executeTransaction` and the `appTx` / `clientTx` builders read your arguments once, when you call them. Changing or revoking your object afterwards (an Immer draft after `produce`) no longer affects the operation; a live Proxy still works. A value that cannot be read or is not plain data (a revoked Proxy, a throwing getter, a class instance, a `Map`) is refused as `422 A2004` / `V1001` at its path, where it used to be `A3000`, a `TypeError` from a builder, or accepted. Inherited, non-enumerable and symbol keys are dropped. See [Server-side usage](/docs/server-side-usage#what-a-server-side-call-accepts).
- A `misuse` hook counts those refusals. The optional root setting `misuse` receives a `FrameworkMisuseEvent` (`kind`, `path`, and the operation's `origin`, `resource`, `family`, `variant` and step), never the value. See [Configuration reference](/docs/config-reference#misuse).
- The generated client guards its arguments too. A value it cannot read is refused with a `TypeError` that names where, before anything is sent.

**Fixes found in testing**

- Root pipelines keep the framework typed. A guard, pipe, hook, interceptor or filter with a bare stage type in the root `pipelines` no longer turns `framework.application`, `framework.client`, `framework.appTx` and `framework.clientTx` into untyped objects.
- A reference field and its relation in one record is a `422`. `authorId` with `author: { $connect: … }` (required or optional relation) answers `A2004` / `V1012`, `Set "authorId" or "author", not both.`, where it used to be `500 A3001`. With Prisma, a record that writes one relation through its field and another directly is refused the same way, and the Contract states it as `referenceWrites: "uniform"`. Regenerate the discovery artifact (`npm run aventara:prepare`) and the client (`avclient generate`): the artifact format is now 2 and the Contract hash of a Prisma-backed application changed.
- Your issue messages reach the caller. A `FrameworkError("A2004", { message, issues })` you throw from a pipeline or computed behavior sends each issue's message as written (non-blank, at most 1,000 characters; the path must name a member of the request's arguments).
- A malformed `framework.execute` request is a `422`. A wrong `requestId`, `origin`, `protocol`, `transport`, `resource`, `family` or `variant` answers `A2004` with one issue per wrong member, and nothing runs; it used to be `A3000` or ran anyway.

**Diagnostics**

- `diagnostics` hears more. It now also receives an `A3xxx` error you threw on purpose (marked `deliberate: true`), a result that does not match its Contract (`OutputValidationError`), a computed field that returns a refused value (`ComputedValueError`), and, in a custom host that mounted only some of `protocol.surface()`, a request for a route it left out (`UnmountedRouteError`). What the caller receives is unchanged. See [Request IDs and diagnostics](/docs/request-ids-and-diagnostics#what-else-reaches-it).
- `FrameworkError` messages. For any code outside `A3xxx` the message reaches the caller exactly as written: keep database text, SQL, stacks, paths and secrets out of it.

**CLI and packages**

- Progress while it works. `aventara new`, `aventara init`, `avclient init` and `avclient generate` show their steps on stderr (a spinner and the seconds so far on a terminal, one plain line per step in a pipe, in CI or with `NO_COLOR`), then a closing line with the total time. `aventara` gains `--verbose` to show the output of `nest new` and the install as it runs. See [CLI reference](/docs/cli-reference#progress-aventara).
- Next steps print last. `aventara new` ends with the next steps, after the commit and the closing line. The scaffold's `prebuild` and `prestart` hooks are unchanged.
- `@aventara/testing` loads under CommonJS, and adds `AvProtocolCorpus` (the corpus's server side, to serve through your own client or host) and the corpus as plain JSON at `@aventara/testing/fixtures/protocol-v1.json`. The corpus gained rows for a transaction whose unique `where` and filter reference an earlier step, and for a reference to a step that does not exist. See [Testing and conformance](/docs/testing-and-conformance).
- Each package ships its `CHANGELOG.md`, beside its README.
- `@aventara/core` depends on `zod`, which only `@aventara/core/json` loads.

## 0.1.0-pilot.4

Published under the `pilot` dist-tag. Upgrading from pilot.3: see [Upgrading](/docs/upgrading#from-010-pilot3-to-010-pilot4).

**Server and CLI**

- The discovery artifact regenerates when you build or start. `aventara new` and `aventara init` add `prebuild`, `prestart`, `prestart:dev` and `prestart:debug` scripts that run `aventara:prepare`. After a change to `schema.prisma`, the next `npm run start:dev` (or `build`, `start`, `start:debug`) regenerates the Prisma client and the artifact before the server compiles; no reinstall needed. npm and pnpm run these hooks; Yarn Berry and pnpm with `enable-pre-post-scripts=false` do not, so run `aventara:prepare` yourself there. On an existing project, `aventara init` keeps a `prebuild` or `prestart*` script you already have unless you confirm or pass `--yes`.
- A clear error for an old artifact. An artifact written by an older adapter now fails the TypeScript build with `Property 'regenerate_with_aventara_prepare' is missing`, and the adapter refuses it at start-up with a message that names `aventara:prepare`. The fix is `npm run aventara:prepare`. See [Troubleshooting](/docs/troubleshooting#build-error-property-regenerate_with_aventara_prepare-is-missing).
- The scaffold's rate-limiting note links to the docs: [Rate limiting](/docs/limits-and-safety#rate-limiting), where it used to carry a placeholder.
- Plainer messages. The generate step's error messages say "the generated client's types" in words, not with Prisma's emoji labels.

**Packages**

- The comments an editor shows on hover, and the READMEs, now describe what each export does, how to use it, what it returns and what it throws. This applies to `@aventara/core`, `@aventara/nest`, `@aventara/prisma7-adapter`, `@aventara/client` and `@aventara/testing`, and to the declarations a generated client copies from `@aventara/core`.
- `@aventara/cli` ships no type declarations: it is a command, run with `npx` or installed globally, and has no API to import.

## 0.1.0-pilot.3

Published under the `pilot` dist-tag. Upgrading from pilot.1 or pilot.2: see [Upgrading](/docs/upgrading#from-010-pilot1-or-pilot2-to-010-pilot3).

**Server and CLI**

- CORS in the scaffold. `aventara new` and `aventara init` turn CORS on in `src/main.ts` for the origins listed in `CORS_ORIGINS` (default `http://localhost:5173,http://localhost:3001`), and write that variable into `.env`, an existing `.env` included. Unset or empty means CORS is off, never open to every origin. A `main.ts` that already configures CORS is left alone, with a warning; one with no `NestFactory.create` line is not edited, and the lines are printed. Before this, a browser frontend on another port got a CORS error. See [Deploying](/docs/deploying#cors-and-browsers).
- Rate limiting. The scaffold's `main.ts` ends with a commented-out platform-level limiter and a note: `@nestjs/throttler` is a Nest guard and does not run on Aventara's routes, `express-rate-limit` does. See [Rate limiting](/docs/limits-and-safety#rate-limiting).
- A first commit. `aventara new` ends with a git commit, `Initial Aventara Scaffold` (never `.env`), unless git is not installed or configured, the directory is already inside a repository, or you pass `--skip-git`.
- `--orm` takes an adapter name, `prisma7`; `--help` lists the values for `--orm`, `--db` and `--package-manager`. `prisma` and `prisma@7` are no longer accepted.

**Frontend**

- `avclient init` refuses a project with no `tsconfig.json` before it writes or installs anything (plain JavaScript is not supported yet).
- `avclient init` adds `.env` to the frontend's `.gitignore`.
- The generated client is type-checked with your project's own TypeScript, so the "typescript could not be resolved" warning appears only in a project without it, and Node's `stripTypeScriptTypes` warning is gone.

## 0.1.0-pilot.2

**Generated client**

- The client fits your project. It is still TypeScript source (`AvClient.ts` and `generated/`), but its imports are now spelled the way your `tsconfig.json` says: extensionless under `bundler` resolution (Next.js with Turbopack or webpack) or CommonJS, `.js` under `nodenext` (NestJS 12), `.ts` where your imports name `.ts` files (Vite's `react-ts`, Node's type stripping). You import it like your own files. Next.js 16 with Turbopack, which could not resolve the pilot.1 client, builds it. See [Client setup](/docs/client-setup#importing-the-client).
- The config loads like `prisma.config`. `avclient init` writes `framework.client.ts`; `.ts`, `.mts`, `.cts`, `.js`, `.mjs` and `.cjs` are read, in ESM or CommonJS syntax. A pilot.1 `framework.client.mts` keeps working. Two config files are refused.
- The client type-checks under `"strict": false`, the `tsconfig` Next.js writes. A project without a `tsconfig.json` is refused.
- `avclient --version` and `-v`; `aventara -v`.

**Server**

- Pipe output is validated. What a pipe returns is checked against the server's own contract before it reaches the database. A refusal is the new internal code `A3004` (`500`) with the generic message `A server pipeline produced invalid arguments.`; the pipe, operation and field go to the server log and your diagnostics sink only. See [Pipelines](/docs/pipelines#what-a-pipe-may-and-may-not-do).
- A create that lacks a required field is `422` `A2004` with a `V1000` issue at the field's path, instead of `500` `A3001`. It covers `create.one`, every row of `create.many`, the create branch of an upsert, nested creates and transaction steps.
- A `BigInt` outside signed 64-bit is `A2004` / `V1004`, instead of `A3001`.
- Orphaning a required child (`$set: []` or `$disconnect` on a to-many whose children require the parent) is `409` `A2008`, instead of `A3001`.
- Internal failures are logged. `A3000` to `A3004` each write one line to Nest's log (code, operation, scope, request id, error class; never the error's message). See [Request IDs and diagnostics](/docs/request-ids-and-diagnostics#internal-failures-in-the-server-log).
- A stale discovery artifact stops the server at startup, with a sentence that names `aventara:prepare`, when the Prisma client has a model or field the artifact lacks. The artifact's format changed, so regenerate it after upgrading.
- `aventara new` and `init` add `.env` to the project's `.gitignore`.

## 0.1.0-pilot.1

Upgrading from pilot.0 needs no code changes; see [Upgrading](/docs/upgrading#from-010-pilot0-to-010-pilot1).

**Frontend setup**

- `avclient init` writes `framework.client.mts`, an ES module that works in CommonJS and ESM projects (a plain `npm init -y` frontend now works without `"type": "module"`). From pilot.2 the default is `framework.client.ts` again, and a `.mts` keeps working.
- TypeScript 7 is supported in the frontend. The generator's `typescript` peer is `>=5.5.0`. Under TypeScript 7 the post-generate check is a syntax and shape check, reported in one warning; the client is still written. The CLI and the Prisma adapter still require TypeScript below 7 (the scaffolded server uses 6).

**Server**

- NestJS logs one startup line from the host: `Aventara mounted <N> operations at /api (+ GET /api/_contract, POST /api/_transactions)`.
- A request without the identity headers answers `400 A2000`, and the message now names the missing header or headers.

**CLI**

- The printed next steps use your package manager's runner (`npx` or `pnpm dlx`) and the `@pilot` dist-tag.
- `aventara new --help`, `aventara init --help`, `avclient init --help` and `avclient generate --help` print that command's usage and exit 0.

**Known cosmetic**

- The first `npx @aventara/client@pilot init` could print a "typescript could not be resolved" warning and Node's experimental-feature warning, even in a project that had TypeScript. Fixed in pilot.3.

## 0.1.0-pilot.0

The first public pilot release.

- `aventara new` and `aventara init` scaffold a NestJS 12 server with Prisma 7 on SQLite or PostgreSQL, or add Aventara to an existing project.
- Contracts compiled from your Prisma schema and configuration into three layers (core, application, client); only the client contract is served, at `GET <entrypoint>/_contract`, with its hash as `ETag`.
- Standard operations for every Resource: `find` (`first`, `unique`, `many`, `count`), `create` (`one`, `many`, `count`), `update` (`first`, `unique`, `many`, `count`), `delete` (`first`, `unique`, `count`) and `upsert.unique`, with filters, relation filters, `select` / `include`, ordering, offset and cursor pagination, `$count` and nested writes.
- Interactive transactions with references between steps (`$ref`), rollback and cascade refusal.
- A stable response envelope with `A` codes for outcomes and `V` codes for validation issues, and a fixed HTTP status per code.
- Configuration: restrictions per layer (hidden Resources and fields, write-only fields, switched-off operations), limits, pipelines (guards, pipes, hooks, interceptors, filters), virtual fields and behaviors, and a diagnostics sink.
- `@aventara/nest` hosts the protocol on Express or Fastify.
- `@aventara/client`: `avclient init` and `avclient generate` produce a standalone typed client with typed errors, `AbortSignal` and custom `fetch` support, and `tx` / `transaction`. The generated client has no runtime dependency on Aventara.
- `@aventara/core/protocol`: the HTTP protocol as plain data and functions, for writing your own host.
- `@aventara/testing`: conformance fixtures for adapters and hosts.
- License: PolyForm Shield 1.0.0 with an additional permission; see [License](/docs/license).

## See also

- [Roadmap](/docs/roadmap), [Installation](/docs/installation)
