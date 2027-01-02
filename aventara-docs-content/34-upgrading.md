---
title: Upgrading
description: Move from 1.0.0-rc.25 to 1.0.0-rc.26 (a list reads one page by default, three policy fixes for writes, startup refusals for a to-many pagination exemption and for write stages on root-hidden fields, operation observers, the MCP token audience), move from 1.0.0-rc.24 to 1.0.0-rc.25 (two security fixes for a NULL field and an empty OR in a policy scope), the known issues of each release, from 1.0.0-rc.23 to 1.0.0-rc.24 (nine security fixes for policies, one request changes a record in one place under a policy, reference fields and relation links in one record, one-to-one links that take no target, an empty select refused), from 1.0.0-rc.22 to 1.0.0-rc.23 (the discovery artifact's and config facts' types files, A2013 for a busy SQLite database, a ctx write of unknown outcome costs A2013), from 1.0.0-rc.21 to 1.0.0-rc.22 (late ctx calls refused, a stage transaction's database error in its filters, aventara-build refuses a core of another version, the open $access verb table), from 1.0.0-rc.20 to 1.0.0-rc.21 (a contract hash that covers the wire grammars, A2015 for a rate-limited state, A2013 only when nothing was saved, more forceTransaction type errors, AND/OR/NOT field names refused, scaffold audit overrides), from 1.0.0-rc.19 to 1.0.0-rc.20 (a unique where that takes filters, a Float that may be Infinity or NaN, adapter errors in filters, details in diagnostics), from 1.0.0-rc.18 to 1.0.0-rc.19 (a retired error code, the lost race answers its miss, state's readOnly, forceTransaction on a layer and a Resource, AvError details, uniqueItems), from 1.0.0-rc.17 to 1.0.0-rc.18 (AventaraModule in a Nest application context, VIRTUAL fields under a policy, the CLI's quieter output), from 1.0.0-rc.16 to 1.0.0-rc.17 (the Next.js floor 16.4.5, key-exact avApp and avClient, the after hook's { result }, the policy's row check ahead of hooks, VIRTUAL Json shapes), from 1.0.0-rc.15 to 1.0.0-rc.16 (the stage ctx's $args, $write, $written and $plan, removed operations absent from in-process objects, V1022 and A2013 answers), from 1.0.0-rc.14 to 1.0.0-rc.15 (typed compute returns, stage types from the configuration's definitions, regenerate once), from 1.0.0-rc.13 to 1.0.0-rc.14 (typed avDehydrate and avHydrate), from 1.0.0-rc.12 to 1.0.0-rc.13 (the transaction write limit, validators before compute, 401 and 403 from state), from 1.0.0-rc.11 to 1.0.0-rc.12 (lookup keys need filter, the scaffold's String ids), from 1.0.0-rc.8 to 1.0.0-rc.11 (Node and Prisma floors, stricter policy checks, grouped client calls, regenerate clients), from 1.0.0-rc.4 to 1.0.0-rc.8 (rebuild after a discovery change, policy additions, request type names), from 1.0.0-rc.3 to 1.0.0-rc.4 (build-time Contracts, the policy seam), from 1.0.0-rc.2 to 1.0.0-rc.3, from 1.0.0-rc.1 to 1.0.0-rc.2, from 1.0.0-rc.0 to 1.0.0-rc.1 (the new configuration shape, Av names, the $ ctx members) and from earlier pilots step by step, and the general flow for upgrading Aventara packages.
order: 34
section: guides
---

# Upgrading

Aventara `1.0.0-rc.26` is the twenty-fourth published release candidate (`1.0.0-rc.5`, `1.0.0-rc.6` and `1.0.0-rc.7` were tagged but never published, and rc.9 and rc.10 sit between rc.8 and rc.11), and the next release follows it; releases before `1.0.0-rc.0` are pilots. This page lists the [known issues](#known-issues), then covers the move to `1.0.0-rc.26` from `1.0.0-rc.25`, the move to `1.0.0-rc.25` from `1.0.0-rc.24`, the move to `1.0.0-rc.24` from `1.0.0-rc.23`, the move to `1.0.0-rc.23` from `1.0.0-rc.22`, the move to `1.0.0-rc.22` from `1.0.0-rc.21`, the move to `1.0.0-rc.21` from `1.0.0-rc.20`, the move to `1.0.0-rc.20` from `1.0.0-rc.19`, the move to `1.0.0-rc.19` from `1.0.0-rc.18`, the move to `1.0.0-rc.18` from `1.0.0-rc.17`, the move to `1.0.0-rc.17` from `1.0.0-rc.16`, the move to `1.0.0-rc.16` from `1.0.0-rc.15`, the move to `1.0.0-rc.15` from `1.0.0-rc.14`, the move to `1.0.0-rc.14` from `1.0.0-rc.13`, the move to `1.0.0-rc.13` from `1.0.0-rc.12`, the move to `1.0.0-rc.12` from `1.0.0-rc.11`, the move to `1.0.0-rc.11` from `1.0.0-rc.8`, the move to `1.0.0-rc.8` from `1.0.0-rc.4`, the move to `1.0.0-rc.4` from `1.0.0-rc.3`, the move to `1.0.0-rc.3` from `1.0.0-rc.2`, to `1.0.0-rc.2` from `1.0.0-rc.1`, to `1.0.0-rc.1` from `1.0.0-rc.0`, then to `1.0.0-rc.0` from `0.1.0-pilot.4`, to `0.1.0-pilot.4` from `0.1.0-pilot.3`, to `0.1.0-pilot.3` from `0.1.0-pilot.1` (or `0.1.0-pilot.2`), and from `0.1.0-pilot.0`, followed by the general flow that applies to every release.

## Known issues

**Known in 1.0.0-rc.26.** These three happen on PostgreSQL only: SQLite runs the two requests one after the other.

**A nested `$update` can miss a row another request changes.** With a policy whose engine lists the Resource's update in `afterChecks`, a to-many nested `$update` matches a row only while every field the policy read still has the value it read. If another request changes one of those rows between that read and the write, the row is left as it is and the write still answers `200`. Way around: where the change must land, read the result back, or update each row with its own `update.unique` in one transaction plan sent as the caller (a client transaction, or `/_transactions`), stating the values you expect beside the identifier. A row that changed then answers `A2003` (`A4002` if it changed after the policy read it), and the transaction rolls back. A step built with `framework.appTx` is not checked by the policy at all, so there only the expected values in its `where` protect it, and they do.

**A `$set` can unlink a row that joins in the meantime.** Under a policy, a to-many `$set` unlinks every row linked when it runs, including a row another request linked after the policy checked the relation, even one outside the caller's update scope, and it answers `200`. Way around: name the rows to unlink with `$disconnect` and the rows to add with `$connect`, instead of `$set`. A row that joins in the meantime is then left alone. This does not close everything: a named row is still checked before the write, as every nested link is, so if another request changes that row's scope fields just before the write, it is still unlinked.

**Under `relationMode = "prisma"`, a key change can carry a row moved in the meantime.** Without foreign keys, when a write changes its row's key beside a nested `$update` of the rows that refer to it, another request may point one of those rows at the new key between the policy's read and the write. The nested `$update` still applies to that row, and the after check is handed the reference it had before. Only rows the nested `$update` already reached are written, and they end under the caller's renamed row. Way around: change the key in one request and send the nested `$update` in a second one. The second request is still exposed to the missed-row issue above.

**Fixed in 1.0.0-rc.26: upgrade.** ([From 1.0.0-rc.25 to 1.0.0-rc.26](#from-100-rc25-to-100-rc26))

**A write could reach a row a read refuses, through a `NOT` over a to-one relation (security, fixed in 1.0.0-rc.26).** This affects policy engines you wrote yourself; Aventara Access is not affected. With a scope such as `{ NOT: { author: { name: { equals: "ann" } } } }`, a row whose author's `name` is NULL is outside the scope, and `find.many` leaves it out. But `update.unique`, `delete.unique`, `update.many`, `update.count` and `delete.count` reached it, on SQLite and PostgreSQL. Every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.25, is affected. A row with no related row at all is inside such a scope, as intended. Until you upgrade: name the NULL inside the relation filter, `{ NOT: { author: { OR: [{ name: { equals: "ann" } }, { name: null }] } } }`. Reads and writes then agree.

**A policy condition on a `Json` field under `NOT`, `every` or `none` answered `A3000` (fixed in 1.0.0-rc.26 for a whole-value comparison).** In 1.0.0-rc.25, a scope or per-row field grant that compares a `Json` field inside a to-many `every` or `none`, or under `NOT` (including an Access deny such as `notes: { some: { meta: "a" } }`), is refused with `A3000` on every request to that Resource. It fails closed; nothing leaks. In 1.0.0-rc.26 a bare value, `equals` with a value and `not` with a value work there. A path inside a `Json` field, and the string, array and ordering operators, stay refused there. On 1.0.0-rc.25: test a non-`Json` field there, or write the rule as a plain `some`.

**Fixed in 1.0.0-rc.25: upgrade.** These two are security issues under a policy, in every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.24 ([From 1.0.0-rc.24 to 1.0.0-rc.25](#from-100-rc24-to-100-rc25)).

**A row whose field is `NULL` could be treated as inside a scope (security, fixed in 1.0.0-rc.25).** Under a policy, a row whose field is `NULL` where a scope or a per-row field grant tests that field could be treated as inside the scope, and be written, unlinked, deleted or returned although the scope should leave it out. A row holding any other value outside the scope is refused as it should be. Until you upgrade: make every field a scope or per-row field grant tests required (`NOT NULL`), including the fields it tests on related rows, and do not test a path inside a `Json` field. A scope that compares against a value that is `null` or `undefined` (a user id that is not set, for example) is refused as a server error (`A3000`).

**A scope answered as `{ OR: [] }` did not mean "no rows" (security, fixed in 1.0.0-rc.25).** In 1.0.0-rc.4 to 1.0.0-rc.24, when a policy engine's `scopeOf` answers `{ OR: [] }`, or an `AND` that contains one, the database ignores the empty `OR`, and a caller could read, update and delete rows outside the scope. Aventara Access is not affected: it answers "no access" with `false`. Until you upgrade, if you wrote your own policy engine: return `false` from `scopeOf` when the caller may reach no rows.

## From 1.0.0-rc.26 to 1.0.0-rc.27

*Unreleased.* One change needs an edit for every app with an access provider: it moves from the root `access` key to `extensions.access`. Everything else needs nothing unless you use what it names.

### 1. Install the new versions, in one go

Upgrade every `@aventara/*` package the project has to the same version at once: `aventara-build` refuses to run with an `@aventara/core` of another version.

```bash
npm install --save-exact @aventara/core@1.0.0-rc.27 @aventara/nest@1.0.0-rc.27 @aventara/prisma7-adapter@1.0.0-rc.27 @aventara/build@1.0.0-rc.27
# add @aventara/mcp@1.0.0-rc.27 and @aventara/testing@1.0.0-rc.27 to the command if you use them
```

With pnpm, `@aventara/build` needs a second command with the dev flag, so it stays in `devDependencies`. Add `--ignore-scripts` to both commands, then run the install scripts they skipped and the generate step once:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --ignore-scripts --save-exact @aventara/core@1.0.0-rc.27 @aventara/nest@1.0.0-rc.27 @aventara/prisma7-adapter@1.0.0-rc.27
pnpm add --ignore-scripts --save-dev --save-exact @aventara/build@1.0.0-rc.27
pnpm rebuild --pending
pnpm run aventara:prepare
```

In a Next.js app, `@aventara/next` takes the place of `@aventara/nest`. Then, in each frontend, move `@aventara/client` to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.27
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.27
```

Next, run the generate step once: on the server `npm run aventara:prepare` (pnpm users ran it above), and in each frontend `npm run avclient:generate`. Last, refresh both agent skills: `npx @aventara/cli@1.0.0-rc.27 skill` on the server, and `npx avclient skill` in each frontend.

### 2. Move `access` to `extensions.access`

The access provider (Aventara Access, or one you wrote) moved into the new `extensions` key, beside the slots for Aventara Ward and Aventara Realtime ([Extensions](/docs/extensions)). The provider itself is unchanged. Only where it goes changes:

```text
// 1.0.0-rc.26
createFramework({ ...aventaraConfig, adapter, access: createAccess(/* … */) })

// 1.0.0-rc.27
createFramework({ ...aventaraConfig, adapter, extensions: { access: createAccess(/* … */) } })
```

The same holds for `Aventara({ ... })` on Next.js and `AventaraModule.forRoot({ config })` on NestJS, and in `src/aventara.config.ts` if the provider is there for [build-time Contracts](/docs/deploying#build-time-contracts).

- **No alias.** A root `access` is a type error, and refused at startup: `CONFIG_MOVED_PROPERTY` at `access`, "access moved in 1.0.0-rc.27: use extensions.access".
- **No Contract changes.** The ClientContract's `access` section and its hash stay as they were, so clients need not be regenerated for the move, and the prebuilt file is current once it is rebuilt with the new version.
- **Messages name the new path.** Diagnostics about the provider say `extensions.access.state`, `extensions.access.client.url`, …, and the hosts' refusal of a `state` option beside it names `extensions.access`. Update tests that match on those messages.
- **NestJS: close your database in `onApplicationShutdown`.** The module now writes out what the slots hold on shutdown, after `onModuleDestroy`. A `PrismaService` that disconnects in `onModuleDestroy` closes the database first. The scaffold's now disconnects in `onApplicationShutdown`; move yours the same way, and keep `app.enableShutdownHooks()` in `main.ts` ([NestJS host](/docs/nestjs-host#shutdown)).
- **Next.js: call `await ready()` in `instrumentation.ts`.** It starts the slots before the first request ([Next.js host](/docs/nextjs-host#startup-instrumentationts)).

### 3. What changed

| Change | What to do |
| --- | --- |
| **`extensions`**, a new root key: `access`, `ward` and `realtime` slots, each with an optional `bind`, `flush` and `close` the host calls. `flush` and `close` take the framework as an optional argument. | See [Extensions](/docs/extensions). A provider you wrote handles `flush()` and `close()` called without the framework by flushing or closing everything it holds. |
| **`AvDiagnostic` gains two arms.** `AvExtensionDiagnostic` (`kind: "extension"`) reports a slot's failed start, flush or close; it names no request, so it has no `origin`. `AvCachePartitionDiagnostic` (`kind: "cache-partition"`) carries no `code`, so `AvDiagnostic["code"]` can be `undefined`. | In a diagnostics sink, rule out `"extension"` before reading `origin`, and narrow on `kind` before reading `code`. An exhaustive `switch` over `kind` needs both cases. `aventara init` and `aventara new` write sinks that do. |
| **The error order.** Every route derives the caller before it validates the request. A request that is both invalid and made by a caller whose `principal` throws or rejects now answers `A3000`, where it answered `A2004` before. A slow `principal` is awaited before validation, and each request the validation refuses pays one derivation it skipped before. Successful requests cost the same. An observer that counts refusals per principal now also sees these `A2004` refusals with their principal. | Nothing, unless a test expects `A2004` from such a request. |
| **`cachePartition`**, a new root key, inert until clients generated with `cacheFirst` (1.0.0-rc.28) read it ([Configuration reference](/docs/config-reference#cachepartition)). | Nothing until you configure it. Then: a secret of at least 32 characters from the environment (the server refuses to start without it; [Troubleshooting](/docs/troubleshooting#a3000-cachepartitionsecret-when-the-server-starts)); `await ready()` in `instrumentation.ts` on Next.js; the tombstone, never a deleted cookie, in every handler that ends a session ([Authentication and guards](/docs/authentication-and-guards#signing-out-with-a-cache-partition)). With Aventara Access and no root `identify`, wait for the Access release that ships `cacheIdentityOf`: an older Access is refused at startup. |
| **NestJS keeps your cookies on protocol routes.** The partition cookie is written beside the cookies your middleware set, one line each ([NestJS host](/docs/nestjs-host#your-cookies-beside-the-cache-partitions)). A server-side `$access` call joins a cookie list with `"; "`. | Nothing. On Fastify, a cookie a plugin writes in its `onSend` hook is still not written on protocol routes. |
| **Next.js under `next build`.** A prerendered page's `avClient` call on a framework with `extensions.access` or `extensions.ward` is refused before the framework or its adapter is built, with a sentence saying to make the page dynamic. A universal call met while pages prerender says so. | Make such a page dynamic. |
| **Next.js: an `avClient` call whose state fails** with neither a refusal nor an `AvError` rejects with the `AvError` of `A3000` (the error is reported to `diagnostics`), as a route answers it. Next's `redirect()`, `notFound()`, `unauthorized()` and `forbidden()` still pass through. | Nothing, unless your code catches that error by its own type. |
| **Next.js: two `Aventara()` instances** each register their `@/aventara/universal` path on `ready()`, keyed by `api`. A second instance whose access provider declares verbs too is refused at its `ready()`. | Declare verbs on one instance. |
| **Field checks.** A field's `regex` and named formats run only when the value breaks no bound, and a list's `minItems` and `maxItems` are judged first. A value that breaks a bound and a pattern is refused with the bound's issues only; a list over its `maxItems` with that one issue. | Regenerate the frontend client. Pair every `regex` with a tight `maxLength`. |
| **`framework.transaction(operations, options)` no longer takes `live`** in its type (it was ignored). | Remove `live` from transaction options. |
| **A policy engine's `can` is told a live re-run**: `within: { kind: "live", subscription }`, and `audit: true` with `live: { subscription, audit: true }`. A `POST /_access/can` body that names `within` is refused (`A2004`). | Nothing. `within` is for recording; the engine answers as it would without it. |
| **The ClientContract gains a `realtime` section** with `extensions.realtime`, and a generated client then carries `AvLive` for live reads and rooms. | Nothing without `extensions.realtime`: the ClientContract, its hash and the generated client are unchanged. |
| **`aventara new` and `aventara init`** write `app.enableShutdownHooks()` into `main.ts`, and the scaffold's `PrismaService` disconnects in `onApplicationShutdown`. | In an existing project, make the same two edits (above). |
| **Prisma 7 adapter.** On Vercel, where `@prisma/client/package.json` is not shipped, the Prisma major is read from the client instance, so the startup check runs instead of warning `AVENTARA_PRISMA_VERSION_UNCHECKED`. A `--client` directory that no generator writes to is named first in the existence-gate error. | Nothing. |

## From 1.0.0-rc.25 to 1.0.0-rc.26

This release makes every list read one page, fixes three issues in writes under a [policy](/docs/policies), and adds [operation observers](/docs/operation-observers). Two changes affect answers (the default page size, and a deep `json` value in a policy rule), and two can stop a configuration that started on 1.0.0-rc.25 from starting. Read [Before you deploy](#before-you-deploy) first.

Security fixes, under a policy:

- **A write could reach a row a read refuses, through a `NOT` over a to-one relation (policy engines you wrote yourself, every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.25).** Aventara Access is not affected. This is the known issue listed under 1.0.0-rc.25. With the scope `{ NOT: { author: { name: { equals: "ann" } } } }` on `Note`, a note whose author's `name` is NULL is outside the scope, and `find.many` left it out. But `update.unique`, `delete.unique`, `update.many`, `update.count` and `delete.count` reached it, on SQLite and PostgreSQL. Such a scope now holds in every operation. A note with no author at all is still inside the scope, as before.
- **A refused upsert could tell the caller that a row it may not read exists.** An upsert, a `$connectOrCreate` and a nested `$upsert` were refused with `A4002` either way, but with two messages: one for a key that names a hidden row, one for a free key the caller may not create. Such a write now refuses with one message, whichever check refused it: `The policy does not allow this request on that row.` See [Upsert and `$connectOrCreate`](#upsert-and-connectorcreate) below for what a free key still tells.
- **A nested to-one `$update` or `$delete` could tell the caller what a row it may not read holds.** It answered `A4002` when its `where` matched that row and `A2003` when it did not. It now answers `A2003` either way, with the same message, as a `where` that matches no row does, and nothing is written.

Without a `policy` or an `access` provider, none of these three applies to you.

### Before you deploy

The first and third change answers, so look for them in your code and rules. The other two refuse to start (`CONFIG_INVALID_VALUE`, naming the path), so you find them on your first start.

1. **A list now reads one page by default.** A `find.many` without a `limit` reads `maxListLimit` rows (`250` by default), and a to-many relation in a `select` or `include` without a `limit` reads `maxListLimit` related rows for each parent row. Before, both read every row that matched. This holds on every layer, server code included (`framework.application`, `framework.serverClient`, `appTx`, `ctx` calls), with no way to turn it off. Look for reads that expect every row: exports, reports, code that loads a whole table, or a post's comments and an order's lines read through a relation. A `limit` over `maxListLimit` is still refused (`A2009` / `V1014`), never cut down. Read those page by page ([Paging](/docs/filtering-sorting-paging#paging)), or raise `maxListLimit` on the layer that makes the call (for server code, `application: { limits: { maxListLimit } }`).
2. **A pagination exemption on a to-many relation is refused at startup.** A layer that keeps a to-many relation readable but takes its pagination away (`pagination: true`, a token list such as `pagination: ["cursor"]`, `"pagination"` in a capability list, or an `exposed: false` layer that grants the relation without it) would serve the first page and no way to the rest. Remove the exemption, or hide the relation itself (`fields: { notes: true }`). This holds on the root, `application`, `client` and `agent` layers.
3. **A policy rule that compares a `json` field with a value deeper than the root's `maxJsonDepth` (default `64`) now answers `500` `A3000`** on every request it covers, and the database is not queried. Before, it was sent at any depth. Raise `limits.maxJsonDepth` at the root, or flatten the value in the rule. A layer's own `limits` never apply to a condition.
4. **A write-side field stage on a field hidden at the root is refused at startup.** `compute.create`, `compute.update`, a field pipe, a guard or a validator on such a field never ran: the field is in no Contract. Hide the field from the `client` and `agent` layers instead, so the stage runs, or remove the stage. A `compute.read` stage there is still accepted.

The startup messages:

```text
client.exemptions.resources.User.fields.notes: the client layer keeps the to-many relation "User.notes" readable and takes its pagination away. ...
resources.Post.fields.updatedAt.pipelines.compute.update: "Post.updatedAt" is hidden at the root (exemptions), so no Contract holds it and this stage never runs; ...
```

### 1. Install the new versions, in one go

Upgrade every `@aventara/*` package the project has to the same version at once: `aventara-build` refuses to run with an `@aventara/core` of another version.

```bash
npm install --save-exact @aventara/core@1.0.0-rc.26 @aventara/nest@1.0.0-rc.26 @aventara/prisma7-adapter@1.0.0-rc.26 @aventara/build@1.0.0-rc.26
# add @aventara/mcp@1.0.0-rc.26 and @aventara/testing@1.0.0-rc.26 to the command if you use them
```

With pnpm, `@aventara/build` needs a second command with the dev flag, so it stays in `devDependencies`. The project's `postinstall` runs `aventara:prepare`, and after the first command it would run the build across two versions. Add `--ignore-scripts` to both commands, then run the install scripts they skipped and the generate step once:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --ignore-scripts --save-exact @aventara/core@1.0.0-rc.26 @aventara/nest@1.0.0-rc.26 @aventara/prisma7-adapter@1.0.0-rc.26
pnpm add --ignore-scripts --save-dev --save-exact @aventara/build@1.0.0-rc.26
pnpm rebuild --pending
pnpm run aventara:prepare
```

`--ignore-scripts` also skips your dependencies' install scripts (a database driver's native build, Prisma's), and `pnpm rebuild --pending` runs only the ones those two commands skipped. In a Next.js app, `@aventara/next` takes the place of `@aventara/nest`. Then, in each frontend, move `@aventara/client` to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.26
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.26
```

Next, run the generate step once: on the server `npm run aventara:prepare` (pnpm users ran it above), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`). The server's run rebuilds the prebuilt Contracts with the new version; until then they read as stale and `aventara-build --check` fails.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.26 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.26 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| **Paging.** `limit` is the page size and `maxListLimit` the largest page. A `find.many` or a to-many relation without a `limit` reads a page of `maxListLimit` rows (per parent row, for a relation), at every depth and in the selection of any operation, the rows a write returns included. A relation named by its name alone (`select: ["posts"]`) reads one page too. A relation selected for its `$count` alone reads no rows, and its `$count` is still the whole relation's. Pipes, `ctx.$args` and observers see the page size as the `limit`. | Read the rest with `offset`, or with `cursor` and the same `orderBy`. A page shorter than the page size is the last one. |
| A pipe's output is now held to the `maxListLimit` of the layer the call runs on, not the root's. A layer that raises `maxListLimit` above the root's no longer answers `A3004` when a pipe returns the arguments it was given. A pipe's own `limit` above the layer's page size is `A3004`. | Nothing, unless a pipe sets a `limit` above its layer's `maxListLimit`. |
| The Prisma 7 adapter reads a paged relation under any number of parent rows. Prisma reads such a relation with one parameter per parent row and refuses a call past the driver's limit (999 on SQLite, 32,766 on PostgreSQL). The adapter then reads the call again with the parents in chunks under the limit. A read that fits in one statement is sent as before. | Nothing. The chunks are separate statements: on PostgreSQL, a parent's page can include rows committed after the first statement. Read in a [transaction](/docs/transactions) where the pages must agree. A write whose returned selection is past the limit still answers `A2009` / `V1022`, and so does a filter list too long for one statement. |
| The generated client refuses a `limit` above the client contract's `maxListLimit` before it sends the call, a relation's included, with the same `AvValidationError` (`A2009`, `V1014`) the server answers. MCP's `find` and `transaction` tools state the page size, and their `args.limit` has the Agent Contract's `maxListLimit` as its `maximum`. | Regenerate the frontend client (`avclient generate`). An older client still works: the server refuses the same `limit` the same way. |
| A caller who writes a relation whose reference field a `compute` stage fills (`owner: { $connect: { id } }` beside a `compute.create` on `ownerId`) gets `422` `A2004`, `V1012` at the relation: `Leave "owner" out: the server sets this reference.` Before, it was a `500` (`A3004`). A pipe that writes both the relation and its reference field is still the server's `A3004`. | Nothing. |
| **Policy: a `NOT` over a to-one relation** holds in writes as in reads (the security fix above). A scope or grant with such a `NOT` whose condition has no NULL-safe form (a path inside a `Json` field, a list field the model allows NULL in, or an operator the policy does not know) is now a server error (`A3000`), where before it was used as written. | Write such a condition without the `NOT` over the relation, or test a scalar field. |
| **Policy: list fields and never-NULL fields.** A list field compared as a list (`has`, `hasSome`, `hasEvery`, `isEmpty`, `equals`) is used as written under a `NOT`, a to-one relation, `every` and `none`. A list column that holds NULL reads as an empty list, and the policy compares it as one. Before, such a condition was `A3000` inside an `every`, a `none` or a `NOT` over a relation. The same holds for any field the model states is never NULL, compared with a value. | Nothing. |
| **Policy: empty lists.** `in: []` matches no row and `notIn: []` matches every row, a row whose field is NULL included, at every position: inside a relation filter, under a `NOT`, and in the checks for nested writes and per-row grants. Before, a NULL field there made the empty list "not known", and rows the rule admits were refused. A scalar field compared with a value and `not: null` in one filter now works inside a relation filter under `NOT`, `every` or `none` (on a `Json` field it is still refused there). | Nothing. A list built from the caller's data (`notIn: user.blockedIds`) that is empty now matches as it reads. |
| **Policy: a `Json` field compared whole** works inside an `every`, a `none`, or a `some` under a `NOT`: a bare value (`{ meta: "a" }`), `equals` with a value, `not` with a value. Before, such a rule was `A3000` on every request it applied to. A path, the string and array operators, `lt`/`lte`/`gt`/`gte`, `mode`, and a `not` holding an operator stay refused there (`A3000`). On a `Json` field that can be NULL, `null` in a condition matches both a database NULL and a stored JSON `null`, so a rule can match fewer rows than plain logic would, never more. | To let a row with a stored JSON `null` in, say so in the condition. |
| **Policy: a nested to-one `$update` or `$delete`** on a related row the caller may not read treats it as no row: `A2003`, whatever its `where` says, nothing written. A related row the caller may read but not change or delete is still `A4002`. A relation filter in a nested `$update`'s or `$delete`'s `where` sees only the related rows the caller may read, as in a read. | Nothing. |
| **Policy: one refusal message** in an upsert, or a write whose data holds a `$connectOrCreate` or `$upsert` at any depth: `The policy does not allow this request on that row.` The code (`A4002`), the status and which requests are refused are unchanged. A refusal of the operation, or of a field the request sends, filters by or returns, keeps its own words. Other writes keep the message that names what was refused. | If your code or tests match on the old messages inside such writes, match on the code instead. |
| **Policy engines: `hosted`'s `limits`.** `hosted` is now told `limits: { maxBooleanNodes, maxNestingDepth, maxJsonDepth }`, the root's limits. Every condition is now held to the root's `maxJsonDepth` too (`A3000`). An engine can refuse an oversized rule at startup by throwing from `hosted` ([Policies](/docs/policies#what-the-engine-answers)). | Nothing. An engine that ignores `limits` works as before. |
| **Operation observers**, a new root option `observers`, and `observerHeaders`. An `A2015` answer over HTTP now carries `Retry-After` and the `RateLimit` fields when the refusal gives them (an observer's verdict, or a `state` rejection with status 429 that has its own `retryAfter` and `headers`). | Nothing. Without `observers`, nothing changes. See [Operation observers](/docs/operation-observers). |
| **MCP: the token's audience.** New options `mcp.authorization.resource` and `mcp.authorization.audiences`. With `resource` set, a token is refused (`401`, `error="invalid_token"`) unless what `verify` returns has an `aud` naming that address or a value in `audiences`. Without it, nothing changes, and the endpoint prints one warning at startup (`AV_MCP_RESOURCE_UNSET`). `verify` gets a second argument (`{ resource }`, or `{}`), and a `verify` that returns `false`, `0` or `""` now refuses the token, as `null` does. | Set `resource` to the endpoint's public address. Make sure `verify` returns an `aud` that matches ([MCP](/docs/mcp#authorization)). `resource` becomes required in 1.0. |
| `aventara new --skip-git`, and `aventara new` inside a git repository, write Nest's own `.gitignore` followed by Aventara's lines. Before, the file held only Aventara's lines, and `dist/` was not ignored. | In a project made that way, add Nest's lines (`/dist`, `/node_modules`, ...) to `.gitignore`. |

### Upsert and `$connectOrCreate`

Under a policy, an upsert (root or nested `$upsert`) and a `$connectOrCreate` pick their branch by whether the row their `where` names exists. Where the caller may create in that Resource, a free key still succeeds and a key that a hidden row holds is still refused. So the answer still tells whether some row holds a key the caller chose. It never tells what that row holds, and nothing is written to it. Treat it as an availability check, the same thing a unique conflict on create tells (`A2008`).

Where that matters:

- Lock `id` against the caller's writes: leave it out of every create and update grant, or out of the layer's exposure.
- Let the server make identifiers: `@default(uuid())` or `@default(cuid(2))` in the schema. A default only fills the value when the caller sends none, so lock the field as well.
- Treat other unique fields a caller can guess (a slug, an email, a sequential id) as public: anyone who may create can learn whether a value is taken.
- To close it on a private Resource, give no caller both create and update on it, or leave `upsert` and the `$connectOrCreate` and `$upsert` directives out of its exposure.

On PostgreSQL, a create branch that runs and is then rolled back still uses up an autoincrement value, which a caller watching later ids could notice. This is slow and noisy, and stays open.

## From 1.0.0-rc.24 to 1.0.0-rc.25

This release fixes two security holes in how a [policy](/docs/policies) decides which rows a scope or a field grant covers. Both need a `policy` or an `access` provider in the configuration; the second concerns a policy engine you wrote yourself, and does not affect Aventara Access. Every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.24, is affected, on SQLite and PostgreSQL. If your configuration has one, upgrade.

- **A row whose field is `NULL` went through a scope or a field grant (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.24).** This is the known issue listed under 1.0.0-rc.24. The database compares in three-valued logic: on a row whose `deskId` is `NULL`, `deskId = 'one'` is neither true nor false, and so is its negation. The policy asked whether a row met a request and not the scope, so such a row was counted neither in nor out, and it went through. With an update scope `{ deskId: { equals: "one" } }` on `Folder`, a folder with no desk could be renamed through a doc's nested `$update`, while a folder on another desk was refused. The same held for a to-one `$delete`, a nested `$upsert`'s update branch, the rows a `$set` unlinks and the row a `$connectOrCreate` links, a field written or read outside its per-row grant, a to-one relation read outside its read scope, and a path inside a `Json` field on PostgreSQL. It held through to-many filters too: under `{ docs: { every: { deskId: { equals: "one" } } } }`, a folder holding a doc on no desk was inside the scope, and `{ docs: { none: { NOT: … } } }` and `{ NOT: { docs: { some: { NOT: … } } } }` behaved the same.
- **A scope answered as `{ OR: [] }` let callers reach rows outside it (1.0.0-rc.4 to 1.0.0-rc.24, with a policy engine you wrote yourself).** The database drops `{ OR: [] }` when it sits inside an `AND`, which is how a scope is joined to a request's own filter. So a filtered read returned every matching row, and `update.count({ where: {} })` wrote every row. Aventara Access is not affected: it answers "no row" with `false`.

Each is now refused with `A4002`, and nothing is stored or returned, with the same answer as for a row outside the scope by another value. Rows within the scopes and grants behave as before, apart from these.

Changes in behaviour, under a policy:

- A filter on a field the caller may read on some rows only now matches only the rows where it may read that field. Before, the whole request was refused (`A4002`).
- A scope, a grant or an `exists` question with an empty part inside an `OR` or a `NOT` (`OR: [{}]`, `NOT: {}`, an empty `AND` there) is refused as a server error (`A3000`).
- A to-many condition on a `Json` path or a list field under a `NOT`, or as `every` or `none`, in a scope or grant is refused as a server error (`A3000`). As a plain `some` it still works.
- A row with a `NULL` where the scope or grant reads a field is outside it. To let such rows in, say so: `OR: [{ deskId: { equals: "one" } }, { deskId: null }]`.
- `NOT: { NOT: { OR: [] } }` matches no row.

The table below says what to do about each, and what the checks cost now.

### 1. Install the new versions, in one go

Upgrade every `@aventara/*` package the project has to the same version at once: `aventara-build` refuses to run with an `@aventara/core` of another version.

```bash
npm install --save-exact @aventara/core@1.0.0-rc.25 @aventara/nest@1.0.0-rc.25 @aventara/prisma7-adapter@1.0.0-rc.25 @aventara/build@1.0.0-rc.25
# add @aventara/mcp@1.0.0-rc.25 and @aventara/testing@1.0.0-rc.25 to the command if you use them
```

With pnpm, `@aventara/build` needs a second command with the dev flag, so it stays in `devDependencies`. The project's `postinstall` runs `aventara:prepare`, and after the first command it would run the build across two versions. Add `--ignore-scripts` to both commands, then run the install scripts they skipped and the generate step once:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --ignore-scripts --save-exact @aventara/core@1.0.0-rc.25 @aventara/nest@1.0.0-rc.25 @aventara/prisma7-adapter@1.0.0-rc.25
pnpm add --ignore-scripts --save-dev --save-exact @aventara/build@1.0.0-rc.25
pnpm rebuild --pending
pnpm run aventara:prepare
```

`--ignore-scripts` also skips your dependencies' install scripts (a database driver's native build, Prisma's), and `pnpm rebuild --pending` runs only the ones those two commands skipped. In a Next.js app, `@aventara/next` takes the place of `@aventara/nest`. Then, in each frontend, move `@aventara/client` to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.25
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.25
```

Next, run the generate step once: on the server `npm run aventara:prepare` (pnpm users ran it above), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`). The server's run rebuilds the prebuilt Contracts with the new version; until then they read as stale and `aventara-build --check` fails.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.25 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.25 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| A row is inside a scope or a field grant only when the whole condition is definitely true. A `NULL` never moves a row into a scope, at any depth: not through `NOT`, not through `OR`, not through a related row. So `every` holds only where every related row definitely meets its condition, and `none` only where every related row definitely does not. | To let rows with a `NULL` in on purpose, say so in the condition: `OR: [{ deskId: { equals: "one" } }, { deskId: null }]`. |
| A filter on a field the caller may read on some rows only now matches only the rows where the caller may read that field. A row outside the grant is left out of the answer, where before the whole request was refused with `A4002`. Sorting or paging by such a field is still refused when any row in the read scope is outside the grant. | Expect fewer rows where such a filter answered `A4002` before. |
| A to-many filter whose condition has no `NULL`-safe form (a `Json` path, a list field) still works as a plain `some`, also inside another plain `some`. Under a `NOT`, or as `every` or `none`, it is a server error (`A3000`). | Write such a condition as a plain `some`, or test a scalar field instead. |
| A scope, a grant or an `exists` question that holds an empty part inside an `OR` or a `NOT` is a server error (`A3000`): `OR: [{}]`, `OR: [{}, …]`, `NOT: {}`, and an `AND` with nothing in it, or only empty parts, in the same place (`OR: [{ AND: [] }, …]`, `NOT: { AND: [{}] }`). The database leaves such a part out, so a check and a read could disagree. Every other empty form keeps its meaning: `OR: []` matches no row, `AND: []` and a `{}` inside an `AND` match every row, and `{}` as a whole means every row. `NOT: { NOT: { OR: [] } }` now matches no row, where the database read it as every row. | Leave empty parts out of your engine's answers. |
| `{ OR: [] }` in a scope keeps its meaning, no row, wherever it is joined. | Nothing. On earlier releases, answer `false` for "no row". |
| Performance. Each check is still one statement: the policy asks for the rows a request reaches where the scope or grant is not true, with an `IS NULL` alternative for every field the condition reads that can be `NULL`. A filter on a field readable on some rows only runs no check before the query: the grant is added to the query's own filter. The entries of one nested write that share a scope are checked together, 200 per statement: 1,000 `$connectOrCreate` entries ran about 2,000 statements more than without a policy, and now run a few. | Nothing. |
| A few conditions cost more. A write of several rows (`update.many`, `update.count`) under a field grant that has no `NULL`-safe form reads the identifier of every row it reaches before it writes. For a condition that has no form that is never unknown (a `Json` path, a list field, or a filter form the policy does not know), the policy reads the identifiers of the rows a request writes, names or returns, then counts how many are within the condition, 500 at a time. A sort, a cursor or a filter on a field whose grant is such a condition is refused. A Resource the adapter cannot read rows of by a primary identifier (no identifier, or no `find.many`, such as a database view with no unique column) has such checks refused whenever the request reaches any of its rows. | Prefer scalar fields in scopes and grants. |
| Two limits stay. A grant that tests a field the caller cannot read tells the caller something about that field: before, through which requests were refused; now, through which rows a filter matches. And the checks trust the adapter's model about which fields can hold `NULL`: a field the model states is never `NULL` gets no `IS NULL` alternative, so a column that holds `NULL` anyway (a database view, a column changed outside the schema) passes. | Grant on fields the caller may read where that matters, and keep the model in step with the database. |

## From 1.0.0-rc.23 to 1.0.0-rc.24

This release fixes nine security holes in how a [policy](/docs/policies) checks writes. All nine need a `policy` or an `access` provider (Aventara Access included) in the configuration: a project with neither is not affected by them. If yours has one, upgrade. Policies arrived in 1.0.0-rc.4, and each fix says which releases it affects.

- **A nested write's filter could reveal a field the caller may not read (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** A top-level `where` on such a field was refused, but the same filter inside a nested `$update` or `$delete` ran, and which rows changed told the caller what the field holds. Repeated, that could read a session token one character at a time. The unique selector of a nested `$connect`, `$disconnect`, `$set`, `$connectOrCreate` or `$upsert` had the same gap. All of them are now held to the caller's read grant.
- **A relink from the parent's side skipped the reference field's write rules (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23, whether the reference field is visible or the root configuration hides it).** With a policy that lets no caller write `Note.campaignId`, updating it directly was refused, but `Campaign.update.unique` with `notes: { $connect: [{ id }] }` moved the note to another campaign. A caller allowed to update rows could move a row, such as a session or an account, to another user this way. Such a link now needs the same write grant as the field itself.
- **A nested `$update` or `$delete` could reach rows outside the caller's scope (1.0.0-rc.10 to 1.0.0-rc.23).** Inside a to-one nested `$update` of a Resource the engine lists in `afterChecks`, a to-many `$update` or `$delete` changed or removed every linked row, rows the caller may not change or read included. In Aventara Access, an ordinary update grant such as `where: { userId: me.id }` is enough.
- **An upsert could run a branch the policy had not checked (1.0.0-rc.23 and earlier, PostgreSQL).** A caller who deleted its own row during the call had the create branch run unchecked, and could move a row it may not read. Only the checked branch is now sent to the database.
- **A nested create could leave a row the policy never checked (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** A caller allowed to update a campaign could store a note it may not create with `notes: { $create: [note], $set: [] }`, or by a `$delete` beside a `$connectOrCreate` of the same key, or through a one-to-one's `$create` whose record holds a `$connectOrCreate`. It could also write fields it may not with a `$connect` and a `$upsert` of one row, and change a row it may not through two `$upsert` entries of one row. A request that changes one record in two places is now refused, and a write whose created rows cannot all be found is rolled back.
- **A nested write could change a row the policy was not asked about (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** An entry that names its row by another unique key (`{ where: { slug } }`, `$connect: [{ email }]`) was checked for the row that had the key before the write. A `$upsert` list that renames two rows, or another request that does, put another row under it, one the caller may not read included. Engines that list the Resource in `afterChecks`, as Aventara Access does for grants with a condition, refused such a list, but not the other request. The write now names each row by the identifier the policy checked.
- **An interceptor that answers for a failed write could save it unchecked (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** With `try { return await next(); } catch { return fallback; }` around a write under a policy, a write that failed after it had changed the row left that change in place. For example: a nested write that fails on the way; on SQLite, an `include` whose filter the database refuses after the update ran; a check after the write that could not be asked. `create.one`, `update.unique`, `update.first` and `upsert.unique` could store a value the policy refuses, with or without nested writes. Now, with a policy, every failure of the write is the call's answer whatever the interceptor returns, a conflict (`A2008`) included, and nothing is saved. This changes what an interceptor can do: with a policy, it can no longer turn a failed write into a success. It still sees the error, and filters still map it. Until you upgrade, rethrow errors of writes in such interceptors.
- **A one-to-one link could unlink another row the policy never checked (every release with a policy, 1.0.0-rc.4 to 1.0.0-rc.23).** A link from the side that holds a one-to-one's reference (`badge: { holder: { $connect: { id } } }`, where `holderId` is unique) took the target from the row that held it: Prisma first set that row's `holderId` to `NULL`, and nothing checked whether the caller may change that row, or even read it. A `$connectOrCreate`, and a create that links the same way, did too. Such a link now writes nothing: it answers `A2008` when the caller may read the row that holds the target, and `A4002` when it may not (or `A2008` there too where the reference is required).
- **An `update.first` could store a change the policy refuses (1.0.0-rc.19 to 1.0.0-rc.23).** When its data also held a nested write or a many-to-many link that found no row, the call answered `null`, the checks after the write were skipped, and the rest was saved. A caller allowed to update its own rows could give one to another user. Until you upgrade, hide `update.first` from remote callers on every Resource that offers it, not only those with a condition in their rules, because a parent record can write the restricted one. List it under `client.exemptions.resources` for each Resource. If your `agent` layer has `extends: "application"` or `extends: "root"`, add the same exemptions there too, because it does not inherit the client's. With `exposed: false`, grant `update: ["unique", "many"]` instead. Callers use `update.unique` with the same filter beside the identifier; the contract hash changes, so regenerate your clients. Do not pass a caller's data to `update.first` in your own server code either.

Until you can upgrade, the `update.first` fix's way around looks like this. List every Resource of your application:

```ts
// src/aventara.config.ts, for an application whose Resources are User, Post and Category
export const aventaraConfig = {
  api: "/api",
  client: {
    exposed: true,
    exemptions: {
      resources: {
        User: { operations: { update: ["first"] } },
        Post: { operations: { update: ["first"] } },
        Category: { operations: { update: ["first"] } },
      },
    },
  },
  // Only when your agent layer has extends: "application" or extends: "root":
  agent: {
    extends: "application",
    exposed: true,
    exemptions: {
      resources: {
        User: { operations: { update: ["first"] } },
        Post: { operations: { update: ["first"] } },
        Category: { operations: { update: ["first"] } },
      },
    },
  },
} as const;
```

**Breaking, with a policy:** one request may now change a given record in one place. A second change to the same record answers `422` `A2004`, with nothing run. Send it as its own step of a transaction ([Relations and nested writes](/docs/relations-and-nested-writes#with-a-policy-one-request-one-place-per-record)).

These changes apply with or without a policy: a record may mix reference fields and relation links, a one-to-one link no longer takes its target from another row, and an update that fails on a missing row no longer leaves part of itself written. The table below says what to do about each change.

### 1. Install the new versions, in one go

Upgrade every `@aventara/*` package the project has to the same version at once: `aventara-build` refuses to run with an `@aventara/core` of another version.

```bash
npm install --save-exact @aventara/core@1.0.0-rc.24 @aventara/nest@1.0.0-rc.24 @aventara/prisma7-adapter@1.0.0-rc.24 @aventara/build@1.0.0-rc.24
# add @aventara/mcp@1.0.0-rc.24 and @aventara/testing@1.0.0-rc.24 to the command if you use them
```

With pnpm, `@aventara/build` needs a second command with the dev flag, so it stays in `devDependencies`. The project's `postinstall` runs `aventara:prepare`, and after the first command it would run the build across two versions. Add `--ignore-scripts` to both commands, then run the install scripts they skipped and the generate step once:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --ignore-scripts --save-exact @aventara/core@1.0.0-rc.24 @aventara/nest@1.0.0-rc.24 @aventara/prisma7-adapter@1.0.0-rc.24
pnpm add --ignore-scripts --save-dev --save-exact @aventara/build@1.0.0-rc.24
pnpm rebuild --pending
pnpm run aventara:prepare
```

`--ignore-scripts` also skips your dependencies' install scripts (a database driver's native build, Prisma's), and `pnpm rebuild --pending` runs only the ones those two commands skipped. In a Next.js app, `@aventara/next` takes the place of `@aventara/nest`. Then, in each frontend, move `@aventara/client` to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.24
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.24
```

Next, run the generate step once: on the server `npm run aventara:prepare` (pnpm users ran it above), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`). The server's run rebuilds the prebuilt Contracts with the new version; until then they read as stale and `aventara-build --check` fails.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.24 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.24 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| **Security.** With a policy, the filters and unique selectors of a nested write are held to `fieldsOf({ access: "read" })`, at any depth and in a transaction step too. A field the caller reads on no row answers `403 A4002` before the write runs. A field it reads on some rows only is checked against every row of that Resource the caller may read and the filter's other conditions match, not only the rows linked through the relation. | Filter nested writes by fields the caller may read. For a field readable on some rows only, add a condition that keeps the filter to those rows. Nested writes that name only readable fields behave as before. |
| **Security.** With a policy, linking or unlinking rows from the side that holds no reference (`$connect`, `$disconnect`, `$set`, `$connectOrCreate` on a to-many relation or the back end of a one-to-one) holds the reference field it rewrites to the linked row's write rules for `update`. A field the caller may write on no row answers `403 A4002` before anything runs, and one it may write on some rows only is checked on every row linked or unlinked. A row created through such a relation has the reference its parent fills held to the rules for `create`. A many-to-many relation is held to its scopes, as before. | Grant the write of the reference field (`campaignId`) to the callers who should relink rows, for `update`, and for `create` where they create rows through the parent. Expect `A4002` where a caller has no such grant. Where the caller may write that field on no row, a to-one `$create` on the back end of a one-to-one runs when nothing is linked and is refused when anything is; `$connectOrCreate` and `$set` are refused there whether or not they would change a row. Use `$upsert`, or create the row from its own side. |
| With a policy, a reference field the root configuration hides is held too: `Session.update.unique` with `user: { $connect: { id } }` wrote a hidden `userId` that the policy refuses. | If your engine answers `fieldsOf({ access: "write" })` with a list of names, add the hidden reference fields that links may write. One the list leaves out is refused, from either end. |
| With a policy, a reference field a write sends (`authorId`, `authorEmail`) names its target by that row's fields, and those are held to the caller's read grant, except for a Resource the engine lists in `unheld`. | Let the caller read the field its references name (usually `id`), or list the Resource in `unheld` if your engine decides no read of it. |
| With a policy, a bulk create (`create.many`, `create.count`) whose records link or create related rows answers `A4002`. | Nothing with the Prisma adapter, which takes no nested write in a bulk create. With another adapter, use `create.one` for those records. |
| A record may write one relation through its reference field and another as a relation (`authorId: 1` beside `category: { $connect: { id: 2 } }`), at create, at update and in nested writes, and so may the records of one nested `$create` list. It answered `A2004` (`V1012`). When a `compute.create` filled `authorId`, every such call failed with `500 A3004`. In such a record, a reference to a row that does not exist answers `404 A2003`, not `409 A2008`. | Remove any workaround that made callers send `categoryId` because the server fills `authorId`. Handle `A2003` for a missing row where a record mixes the two forms. A reference that cannot be written as a link (one-to-one on the side that holds it, `null` at create, a field two relations share, part of a composite reference, a record that also sends an autoincrement `id`) is still refused in a mixed record ([Relations and nested writes](/docs/relations-and-nested-writes#writing-relations)). |
| A one-to-one link from the side that holds the reference (`badge: { holder: { $connect: { id } } }`, `holderId` unique) answers `409 A2008` when another row holds that target, and writes nothing. It used to set the other row's reference to `NULL` without checking it. With a policy, a holder the caller may not read answers `403 A4002`, or `409 A2008` when the reference is required. Without one, such a `$connect` by the target's id to a row that does not exist answers `A2008`, not `A2003`, when the record links no other relation. | If you relied on the link moving the target, unlink the other row first, in one [transaction](/docs/transactions). To link a row again to the target it already holds, name the row by its identifier: `update.unique`, an upsert, a nested `$upsert`, or a to-one `$update` reached from such a row. An `update.first` may be refused. |
| An empty `select: []`, at any level, answers `422 A2004` with `V1008` at the `select`. It was `500 A3001`, or, on `update.*` and `upsert.unique` under a policy, a write that answered `{}`. An empty `include` is still accepted. | Leave `select` out for the default fields. |
| With a policy, a transaction step whose `where` holds a `$ref` no longer fails with `500 A3001` when the caller may read a field it filters on, or write a field it sets, on some rows only. The step runs when its other conditions keep it within the rows the policy allows, and answers `A4002` otherwise. | If such a step answers `A4002`, add a condition without a `$ref` that keeps it to the allowed rows. |
| **Breaking, with a policy:** one request may change a given record in one place. Two nested entries that may change the same record answer `422` `A2004` before anything runs; the `V1012` issue is at the second entry and names the first. Two `$connectOrCreate` of one new record (two notes sharing a new tag) worked in 1.0.0-rc.23 and are refused now. | Send the second change as its own step of a transaction. [Relations and nested writes](/docs/relations-and-nested-writes#with-a-policy-one-request-one-place-per-record) has the table of what is refused and what to send. |
| With a policy, a nested `$create` list in which one record links a one-to-one as a relation (`holder: { $connect }`) and another writes a one-to-one's reference field (`holderId`) answers `A2004`. | Write the reference the same way in every record of the list. |
| `update.many` and `update.count` take no nested write. The Prisma 7 adapter offers none there, so such a call answers `422 A2004` (`V1006` at the relation) with or without a policy; with an adapter that offers one, a policy refuses it with `403 A4002`. | Use `update.unique` for each record. |
| With a policy: A nested entry that gives its row another primary identifier answers `A4002`, and so does a write that changes a field related records hold in their own primary identifier (a `Line` whose identifier is `[folderId, position]`, beside a nested write of the folder's lines). A write that changes its own row's primary identifier, or another key that rows refer to, beside a nested `$update` of the rows that refer to it through that relation is applied. | Change the identifier in a step of its own. |
| With a policy, an upsert whose row another request creates or deletes meanwhile answers `A2008` or `A2003`, with nothing written. A `before` hook that creates or deletes that row makes it fail every time. | Send the call again. Move a `before` hook's create or delete of that row into the operation's data or an `after` hook. |
| With a policy, `update.first` with a nested write checks the one row it updates, where it checked every row its filter matched. If that row is deleted or changed meanwhile, it answers `A2003`, not `null`. Where the data changes only the row's own fields and the many-to-one links it holds itself (`author: { $connect }`), it still answers `null`, with nothing saved. | Handle `A2003` from such a call. |
| An update that fails because a row is missing no longer leaves part of itself written: `update.unique` on SQLite (1.0.0-rc.13 to 1.0.0-rc.23) kept a related row it had created, and a many-to-many `$connect` or `$set` naming a missing row kept the rest of the write. Such a call now answers `A2003`, "The operation's arguments referenced a record that does not exist.", with nothing written. In a transaction (a plan, `forceTransaction`, an update a policy checks, `ctx.$transaction`), an `update.first` that also writes related rows answers `A2003`, not `null`, when another request changes its row first, and the transaction rolls back. With data that writes the row alone it answers `null`, as before. | If your code catches a failed update inside a transaction and goes on, related rows the update wrote first are saved with the rest: throw to roll it back. On D1, which has no transactions, a failed nested write still keeps what it wrote. |
| With Prisma 7.10.1, a `$create` on the back end of a one-to-one (`user.badge`), in an update, stored the new row without its link when that record held a `$connectOrCreate`, with or without a policy. It is linked now. | Look for rows whose reference is empty and should not be, and link them. |
| With a policy, a write that changes its row's primary identifier, or another key that rows refer to, now applies a nested `$update` of the rows that refer to it through that relation. From 1.0.0-rc.10 to 1.0.0-rc.23, where the engine listed the related Resource's update in `afterChecks`, the key change was stored, the nested `$update` was not, and the write still answered `A1004`. A to-one `$update` there answered `A2003` and is now applied. The policy checks the changed rows as usual. | Nothing for these writes. |
| Where the engine lists those rows' update in `afterChecks`, a nested `$update` of rows that refer to a changed key through any other relation is refused with `A4002`, and nothing is stored: a sibling entry that changes a folder's `code` beside an `$update` of a desk's documents that refer to that folder by `code`, a chain of such changes, or the root's own key changed beside an `$update` of rows reached through another of its relations. So is a key changed to a value the write does not state (`id: { $increment: 1 }`) beside an `$update` of the rows that refer to it. Most of these were stored before without the nested change. A few were stored correctly and are now refused: a sibling key change that Prisma ran after the update of the rows that refer to it (the relation that changes the key comes after the other in your data), and any sibling change of a non-primary key under `relationMode = "prisma"`. | Change the key in one request, and send the nested `$update` in a second one. |
| Five issues are known in 1.0.0-rc.24, two of them security issues under a policy. | See [Known issues](#known-issues) for each one and its way around. 1.0.0-rc.25 fixes the two security issues. |
| A few nested writes still go wrong in Prisma 7.10.1 itself. | See [Known Prisma 7.10.1 issues](/docs/relations-and-nested-writes#known-prisma-7101-issues) for the shapes and the ways around them. |
| `aventara new --host next` and `aventara init` add the generated client files to the `globalIgnores` list of the app's `eslint.config.*`, so `npm run lint` passes on a new project. When create-next-app picked Biome, they add `!.claude/skills/aventara` to `files.includes` in `biome.json` instead, where the config is laid out as create-next-app writes it; otherwise, and for a workspace root's config, they print what to add. | In an existing Next.js app that uses ESLint, add `src/aventara/generated/**`, `src/aventara/client.ts` and `src/aventara/universal.ts` to `globalIgnores` yourself. With Biome, add `!.claude/skills/aventara` to `files.includes`. |
| The agent skills are corrected (`include` as a list, the named export `avClient`, a compound unique key written flat) and have new recipes. | Refresh the skills (step 1). |

## From 1.0.0-rc.22 to 1.0.0-rc.23

The Prisma adapter's discovery artifact and `aventara-build`'s `config-facts.generated.ts` each get a second generated file beside them that holds their types, so a project that emits declarations (`declaration: true`, as the NestJS scaffold sets) builds at any schema size. SQLite's busy error through better-sqlite3 now answers `A2013`, and a `ctx` write whose outcome is unknown costs the request its `A2013`. Each row of the table below says what to do; a row that says "Nothing" needs no change.

### 1. Install the new versions, in one go

Upgrade every `@aventara/*` package the project has to the same version at once: `aventara-build` refuses to run with an `@aventara/core` of another version.

```bash
npm install --save-exact @aventara/core@1.0.0-rc.23 @aventara/nest@1.0.0-rc.23 @aventara/prisma7-adapter@1.0.0-rc.23 @aventara/build@1.0.0-rc.23
# add @aventara/mcp@1.0.0-rc.23 and @aventara/testing@1.0.0-rc.23 to the command if you use them
```

With pnpm, `@aventara/build` needs a second command with the dev flag, so it stays in `devDependencies`. The project's `postinstall` runs `aventara:prepare`, and after the first command it would run the build across two versions. Add `--ignore-scripts` to both commands, then run the install scripts they skipped and the generate step once:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --ignore-scripts --save-exact @aventara/core@1.0.0-rc.23 @aventara/nest@1.0.0-rc.23 @aventara/prisma7-adapter@1.0.0-rc.23
pnpm add --ignore-scripts --save-dev --save-exact @aventara/build@1.0.0-rc.23
pnpm rebuild --pending
pnpm run aventara:prepare
```

`--ignore-scripts` also skips your dependencies' install scripts (a database driver's native build, Prisma's), and `pnpm rebuild --pending` runs only the ones those two commands skipped. In a Next.js app, `@aventara/next` takes the place of `@aventara/nest`. Then, in each frontend, move `@aventara/client` to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.23
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.23
```

Next, run the generate step once: on the server `npm run aventara:prepare` (pnpm users ran it above), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`). This release needs the server's run: it writes the two new types files, and `aventara-build --check` fails until they are there.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.23 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.23 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| The discovery artifact is now two files. `aventara-prisma7-generate` writes the values to `--out` (`discovery.artifact.ts`) and each value's type, written out, beside it in `<name>.types.ts` (`discovery.artifact.types.ts` in a scaffolded project), which the artifact imports with `import type`. Before, a large schema (81 models, a 1.47 MB artifact) failed `tsc` and `nest build` with TS7056 at `discoveredModel` under `declaration: true`. Tools that run TypeScript directly (jiti under `aventara:prepare`, tsx, Node's type stripping) never read the types file, so loading the artifact takes no longer. `AvModel` is still exported by the artifact, with the same type. An artifact written by 1.0.0-rc.22 still loads. | Run `aventara:prepare` (step 1) to rewrite the artifact and write its types file. Commit or ignore the two files together (the scaffold's `.gitignore` already ignores all of `src/generated/`). Import `AvModel` from the artifact; the other names in the types file are internal to the two files. If you set `"declaration": false` only to get round TS7056, you can remove it. |
| The generate step refuses to write the types file over a file it did not write (one without its generated banner), before Prisma runs: `the artifact's types are written beside it, to <path>, and that file is not one this step wrote (it lacks the generated banner); move it, or name another --out.` This matters with a custom `--out`: `--out src/db/discovery.ts` writes `src/db/discovery.types.ts`. | Move a file of your own that sits at that name, or choose another `--out`. |
| `aventara-build` writes `configFacts`'s type, and `AvConfigFacts`, into a second file, `config-facts.types.generated.ts`, beside `config-facts.generated.ts`, which imports it with `import type` and re-exports `AvConfigFacts`. `AvConfigFacts` is unchanged under `strictNullChecks`. `aventara-build --check` checks both files, so after the upgrade it fails until `aventara:prepare` runs again: `config-facts.generated.ts` from 1.0.0-rc.22 is reported stale. | Run `aventara:prepare` (step 1), and deploy or commit the files it writes if your pipeline runs `--check` against committed files. Keep importing `AvConfigFacts` from `config-facts.generated.ts`. |
| For `@aventara/prisma7-adapter/generate`: `PrismaGenerateResult` gains `typesFile` and `typesSource`, and a custom `PrismaGenerateToolchain.writeArtifact` is called for both files, the types file first. | Nothing, unless you call the generate step from code with a toolchain of your own: its `writeArtifact` must write either path. |
| Apps on SQLite through better-sqlite3 (`@prisma/adapter-better-sqlite3`) now get `409 A2013` for a busy database where they got `500 A3001`. A statement that waited for another connection's write lock past the driver's busy timeout never ran, so nothing was saved and the same request may succeed. The adapter reads Prisma's `P1008` (`P2010` for a raw `$sql` statement) with an `originalCode` starting `SQLITE_BUSY`. A bare `P1008`, PostgreSQL's socket timeout and a closed connection (`P1017`) stay `A3001`, because their write may have committed; on D1 a busy error is not read and stays `A3001`. As before, a request with a write already committed outside the failing transaction answers `A3001`, not `A2013`. | Remove a filter rule of your own that turned `SQLITE_BUSY` into `A2013`: the filter is now handed the adapter's `A2013`. A client that retries `A2013` now retries a busy SQLite database too. |
| A write a stage makes through `ctx` outside any transaction now counts as possibly saved when it fails in a way that may have saved it: a `ctx` call or `ctx.$sql` statement outside any transaction that fails `A3001` or `A3002` (an error the Adapter did not classify, or a timeout, a lost connection or an expired transaction around the call; counted even when it wrote nothing), or a `ctx.$transaction` whose `COMMIT` fails (`A3002`) after its work resolved. Once such a write counts, the request no longer answers `A2013`, even when a stage caught the failure and carried on: a later conflict answers as it would without a filter's `A2013`, `A3001` for a database failure. A refusal the Adapter classified (such as `A2008`), a `ctx.$transaction` whose work threw and one that never opened still leave `A2013` open. | Nothing, unless a stage catches such a failure and you expect `A2013` afterwards. To keep `A2013` possible, make the stage's writes inside the operation's transaction (`forceTransaction`), where they roll back with it ([forceTransaction](/docs/pipelines#forcetransaction)). |
| `AvCause.details` now documents what is sent: plain JSON data of at most 1,000 characters and 16 levels. Anything else drops the whole value, not only the member at fault, and only the `diagnostics` sink is told. Behaviour is unchanged. | Send an amount in `details` as a string, not a `bigint`. |
| The agent skill and the client skill say where a list's `limit` cap comes from: a client call is bound by the client layer's `maxListLimit` (the root's unless `client: { limits: { maxListLimit } }` sets its own), an MCP agent by the agent layer's own `maxListLimit`, else the one of the layer it `extends`. The cap also holds on a to-many relation in a `select` or `include`, and bounds only a `limit` you send: a `find.many` with no `limit` answers every match ([Paging](/docs/filtering-sorting-paging#paging)). The stages reference says where each stage runs in a transaction, how to check an approval that depends on an amount the server recomputes, and that a Resource transaction interceptor calling `next()` twice answers `A3002`. | Refresh the skills (step 1). |
| Internal cleanup across the packages: no change in behaviour or public API, every entry point exports what it did, and the generated client is byte for byte the same. | Nothing. |

## From 1.0.0-rc.21 to 1.0.0-rc.22

> **Apps that use [Aventara Access](https://www.npmjs.com/package/@aventara/access): upgrade the framework to 1.0.0-rc.22 and Access to 1.0.0-rc.9 together, in one deploy.** Access 1.0.0-rc.9 requires framework 1.0.0-rc.22, and an older Access (1.0.0-rc.8 or earlier) with 1.0.0-rc.22 refuses a two-factor sign-in through `$access.signIn`.

A `ctx` call made after its request was answered is now refused, `$access` offers the verbs your access provider declares, and `aventara-build` refuses an `@aventara/core` of another version. The ClientContract hash changes only for an application whose access provider declares a verb without a `result`. Each row of the table below says what to do; a row that says "Nothing" needs no change.

### 1. Install the new versions, in one go

Upgrade every `@aventara/*` package the project has to the same version at once: `aventara-build` now refuses to run with an `@aventara/core` of another version.

```bash
npm install --save-exact @aventara/core@1.0.0-rc.22 @aventara/nest@1.0.0-rc.22 @aventara/prisma7-adapter@1.0.0-rc.22 @aventara/build@1.0.0-rc.22
# add @aventara/mcp@1.0.0-rc.22 and @aventara/testing@1.0.0-rc.22 to the command if you use them
```

With pnpm, `@aventara/build` needs a second command with the dev flag, so it stays in `devDependencies`. The project's `postinstall` runs `aventara:prepare`, and after the first command it would run the build across two versions. Add `--ignore-scripts` to both commands, then run the install scripts they skipped and the generate step once:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --ignore-scripts --save-exact @aventara/core@1.0.0-rc.22 @aventara/nest@1.0.0-rc.22 @aventara/prisma7-adapter@1.0.0-rc.22
pnpm add --ignore-scripts --save-dev --save-exact @aventara/build@1.0.0-rc.22
pnpm rebuild --pending
pnpm run aventara:prepare
```

`--ignore-scripts` also skips your dependencies' install scripts (a database driver's native build, Prisma's), and `pnpm rebuild --pending` runs only the ones those two commands skipped. In a Next.js app, `@aventara/next` takes the place of `@aventara/nest`. Then, in each frontend, move `@aventara/client` to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.22
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.22
```

Next, run the generate step once: on the server `npm run aventara:prepare` (pnpm users ran it above), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`).

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.22 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.22 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| A stage's `ctx` belongs to its request. A `ctx` call (`ctx.<Resource>.<family>.<variant>()`, `ctx.$sql` or `ctx.$transaction`) made after its request was answered is refused: it runs nothing, code that awaits it gets `AvInternalError` (`A3000`), and the diagnostics sink says why. A bare call nobody awaits raises no unhandled rejection. The `tx` a `ctx.$transaction` hands its work is refused the same way once that work has settled. A call already under way when the answer is fixed runs on, and counts as a write that may still be saved, so the request answers `A3001`, not `A2013`. Before, a late call ran on its own: outside the operation's transaction, and possibly after the request had answered `A2013`. | A fire-and-forget audit through `ctx` (`void audit(ctx)` in an `after` hook, where `audit` awaits something before its `ctx` write, or a write in a `setTimeout`) no longer writes. Await it in the `after` hook, so it commits with the request (inside the operation's transaction under `forceTransaction`), or make it through `framework.application`, a request of its own that the answer does not wait for. Catch the `A3000` in an async function of yours that awaits a late call ([The pipeline context](/docs/pipeline-context#a-ctx-call-belongs-to-its-request)). |
| When a stage's own `ctx.$transaction` fails and rolls back, the stage's filters get the database's own error instead of the generic `A3001` one, when the rollback left nothing of the request saved: in a guard, or in a stage of an operation without `forceTransaction`. A filter that answers a busy database with `A2013` now answers it for a stage's own transaction too. They still get `A3001` when a write of the request has committed, or a `ctx` write is still under way. | Nothing, unless a filter relied on seeing `A3001` there. Do not use a trial transaction in a guard to learn a figure before the real call: check it in an `after` hook under `forceTransaction` ([Which stage do I use?](/docs/which-stage#not-this-a-trial-transaction-in-a-guard)). |
| `aventara-build` refuses to run with an `@aventara/core` of another version, in one sentence naming both: `@aventara/build 1.0.0-rc.21 runs with @aventara/core 1.0.0-rc.22: install both at one version.` It reads the `@aventara/core` in the project's own `node_modules` (the nearest one up from the project) and refuses a project with none there: it never loads one from `NODE_PATH` or Node's global folders, so a Yarn Plug'n'Play or Deno project is refused. A tsconfig `paths` entry for `@aventara/core` inside the project is followed; one outside it is refused. Before, a cross-version build ran, and in a Next.js app generating the browser client failed with `hash-mismatch`. | Install every `@aventara/*` package at one version, as in step 1. |
| `$access` offers the verbs your access provider declares in `access.client.verbs` (`{ method, path, args?, result?, call }`), under any name; the framework itself names only `can` and `me`. The generated client, `framework.serverClient` and Next's `avClient` offer exactly the declared verbs, typed from the declaration. A verb without `result` resolves nothing. `AvAccessVerbs`'s third type parameter now maps each verb to `{ args?, result? }`. | State a provider of your own with `satisfies AvAccessProvider`, not as a type annotation: an annotation widens `verbs`, and `$access` then offers `can` alone. Update code that names `AvAccessVerbs`'s type parameters. |
| Declarations are checked when the Framework is built, and by the client generator: a verb name is ASCII lower camel case (a malformed one is now `CONFIG_INVALID_VALUE`, not `CONFIG_UNKNOWN_PROPERTY`, and a misspelled one is a verb of its own), `me` is a `GET` verb with a `result` and no `args`, no `GET` verb takes `args`, no two verbs share a route, none sits under the protocol's `_` routes, and a schema nests at most 16 levels. | Fix the declaration the `CONFIG_*` diagnostic names. |
| Arguments are closed: an undeclared, missing or mistyped argument is refused before anything is sent (`AvValidationError` `A2004`). An answer is projected onto its `result` schema on every client: undeclared members are dropped, and a mistyped or missing required member, a `null` the schema does not admit, a value that is not JSON data or an answer over 1 MiB is refused, as `AvInternalError` `A3000` on the server (it was a `TypeError`) and `AvTransportError` in the generated client. The server reports each such answer to `diagnostics` as `access-result-mismatch`. Declared `GET` verbs are fetched with `cache: "no-store"`. | Make a provider's answers match its `result` schemas. Catch `A3000` where you caught a `TypeError` from `serverClient.$access`. |
| The ClientContract hash changes for an application whose access provider declares a verb without a `result`. | Regenerate each frontend, and run `aventara-build` again for prebuilt Contracts (step 1). |
| A resource Json Shape may nest at most 256 levels; a deeper one is refused at its field's `definition` with `CONFIG_INVALID_VALUE`. | Nothing, unless a shape is that deep. |
| Building an `AvZ` shape whose parts reuse one sub-shape no longer takes time that doubles with each level. | Nothing. |
| The agent skill's stages reference opens with a guide to picking a stage, says where `forceTransaction` can be set and how an explicit `false` narrows a wider `true`, and that `framework.application` is bound by the application layer's limits. It also says that an `AvError`'s `details` must be plain JSON: a single `bigint` anywhere in them drops the whole value. | Refresh the skills (step 1). Send amounts in `details` as strings. |

## From 1.0.0-rc.20 to 1.0.0-rc.21

The ClientContract hash now covers the wire grammars, so every deployment's hash changes once: upgrade the server first, then `@aventara/client` (and `@aventara/build` in a Next.js project), then regenerate once. A few other changes can alter what your code does; each row of the table below says what to do, and a row that says "Nothing" needs no change.

### 1. Install the new versions, in this order

Upgrade the server first:

```bash
npm install --save-exact @aventara/core@1.0.0-rc.21 @aventara/nest@1.0.0-rc.21 @aventara/prisma7-adapter@1.0.0-rc.21 @aventara/build@1.0.0-rc.21
# add @aventara/mcp@1.0.0-rc.21 and @aventara/testing@1.0.0-rc.21 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --ignore-scripts --save-exact @aventara/core@1.0.0-rc.21 @aventara/nest@1.0.0-rc.21 @aventara/prisma7-adapter@1.0.0-rc.21
pnpm add --ignore-scripts --save-dev --save-exact @aventara/build@1.0.0-rc.21
pnpm rebuild --pending
pnpm run aventara:prepare
```

The project's `postinstall` runs `aventara:prepare`, so without `--ignore-scripts` the first command would run the build with `@aventara/core` already moved and `@aventara/build` not yet. `--ignore-scripts` also skips your dependencies' install scripts (a database driver's native build, Prisma's), and `pnpm rebuild --pending` runs only the ones those two commands skipped.

In a Next.js app, move `@aventara/next` and `@aventara/build` with `@aventara/core` and the rest. Then, in each frontend, move `@aventara/client`, a dev dependency, to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.21
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.21
```

Next, run the generate step once: on the server `npm run aventara:prepare` (`pnpm run aventara:prepare`), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`).

Keep this order. Until a frontend is regenerated, the upgraded server answers its old client `409 A2005`. `avclient init` pins `@aventara/client` exactly, and a `1.0.0-rc.20` generator computes the old hash: against a `1.0.0-rc.21` server it refuses the ClientContract with `hash-mismatch` (and wrongly points at a proxy or a cache). Upgrade `@aventara/client` first, then generate. A `1.0.0-rc.21` generator against a server whose release spells the wire differently refuses with `hash-mismatch` too, and says to install the `@aventara/client` that matches the server's `@aventara/core`.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.21 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.21 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| The ClientContract hash also covers how a `BigInt`, a `Decimal`, a `DateTime`, bytes and a non-finite `Float` are spelled on the wire. Every deployment's hash changes once with this release. The ClientContract itself is unchanged, and the protocol version stays 1. | Follow the order in step 1. A client generated before the upgrade is answered `A2005` until you regenerate it ([Contract hash](/docs/contract-hash)). |
| New code `A2015`, too many requests, HTTP `429`. A `state` (the host's or an access provider's) that rejects with an error whose `status` or `statusCode` is the number 429 answers `429 A2015` instead of `500 A3000`, on every route, MCP tool call and in-process call. Better Auth's API key plugin rejects this way when a key is over its rate limit or usage limit. The answer carries Aventara's own message, `"Too many requests."`, nothing of the rejection, and is not sent to diagnostics. No `Retry-After` header is sent. In process and in the generated client it throws an `AvConflictError`. | Branch on `error.code`, not on the class: read again and retry on `A2013`, back off before retrying on `A2015`. Code that expected `500 A3000` for a rate-limited key must handle `A2015`. To allow more calls, raise the limit in your authentication library ([Policies](/docs/policies#when-state-refuses-a-credential)). |
| `A2013` is no longer answered once a write of the request has committed outside the transaction its failure rolls back. Counted: an unforced operation's own write (for a failure in an after hook), and a `ctx` call, `ctx.$sql` statement or `ctx.$transaction` run outside any transaction, a guard's or pipe's included. Every such `ctx.$sql` statement counts, even a read; a bulk update or delete that matched no row does not. The failure is then answered as without the filter: `500 A3001` for a database failure, with the database's error and a note in the diagnostics sink. Inside a transaction the failure rolls back (`forceTransaction: true`, a plan step, a Resource transaction stage) `A2013` is still answered. Only `ctx` writes count: a write through `framework.application` or `framework.transaction` is a request of its own. | If a filter answers a busy database with `A2013` and your hooks write, set `forceTransaction: true` on the operation and write through `ctx`, so `A2013` stays retryable. Read through `ctx.<Resource>.find` rather than `ctx.$sql` in a hook that must keep `A2013` ([Pipelines](/docs/pipelines#forcetransaction)). |
| `AvConflictError`'s description now reads: the operation was not applied, and for a write, without `forceTransaction`, writes made before it may already be saved, such as the operation's own write when an after hook's call fails. It is thrown for `A2008`, `A2013` and `A2015`. Before, it said "nothing was written". | Nothing, unless a test matches the old text. Do not read "nothing was written" into an `AvConflictError` without `forceTransaction`. |
| More `forceTransaction: true` settings that startup refuses are type errors, on the `forceTransaction` key, with a message naming the layer (`transactionsStyle is "none" in the client layer`): at the root, on a root Resource or a root operation when one layer that runs it (`application`, `client`, or a stated `agent`/`mcp`) has `transactionsStyle: "none"`, and in `application` or `client` when an `agent` that extends it has `"none"`. From a `defineResource` file the error is on the `resources` key; in a spread configuration it is on the argument. | Fix the setting the type error names: turn the force off with `forceTransaction: false` in the layer that has `"none"`, or remove the `"none"`. |
| Left to startup, as before: a layer with `"none"` that sets `forceTransaction: false` at the same level; a layer, the root or (for an `agent`) its base that states `exemptions` or `exposed: false`; a Resource with no write operation or `managedElsewhere: true`; a `boolean` rather than the literal `true`. Two settings that were type errors now compile: a root `forceTransaction: true` with a root `"none"` beside root `exemptions` or `exposed: false`, and a `boolean` `forceTransaction` in a layer with `"none"`. | Nothing. Startup still refuses those that cannot run. |
| When a held row changed before a listed update's own write, the refusal message no longer blames only a concurrent write: an earlier write of the same request can also be the cause. | Nothing, unless a test matches the old message. |
| An `AvError`'s `details` with more than 1,000 values in total (every list, object and scalar counted) are dropped like details over 1,000 characters of JSON, and the count stops once passed. Before, details that reused one list at every level could run the process out of memory before they were dropped. | Nothing. |
| The Prisma 7 adapter's generate step refuses a model field named `AND`, `OR` or `NOT`, required or optional (such as `NOT String?`), naming each one. Prisma's query engine reads that key in the model's `where` as the field, so the filter's `AND`, `OR` or `NOT` was refused and a filter on the field stopped the query. Fields named `some`, `every` or `none` still work. | Rename the field. For a scalar field keep its column with `@map`, for example `andValue Float @map("AND")`; a relation field has no column, so only rename it. Then run `aventara:prepare` again. |
| Through `framework.client`, an issue at a `Bytes` value sent as base64, or at a `BigInt` sent as `"-0"`, keeps its path. | Nothing, unless a test expected no `path`. |
| A new NestJS project from `aventara new` passes `npm audit` and `pnpm audit`. The scaffold overrides a dependency only where a package pins an exact version with a known advisory and no fixed release exists yet, and only under that package: `effect` under `@prisma/config` to `^3.22.1` (also added by `aventara init` when it sets up Prisma), `minimatch` under `@nestjs/cli` to `^11.0.10`, and under `@nestjs/mau` `undici` to `^6.29.1` and `inquirer` to `^8.2.7`. npm keeps them in `package.json`'s `overrides`, pnpm in `pnpm-workspace.yaml`'s `overrides`. In a workspace member the CLI leaves the root's file alone and prints the overrides it lacks. A value that already pins a fixed release is left as it is; an older one or one the CLI cannot read is a conflict, asked on a terminal, replaced with `--yes`, and stops the CLI without a terminal. | Nothing for an existing project. Remove an override once the package that pins the old version releases a fix. In a workspace, add the printed overrides to the root yourself. |
| The Prisma 7 discovery artifact re-exports `AvComputedFields` and `AvConfigFacts` with `export type`, so Babel (which Better Auth's `npx auth generate` loads your configuration with) no longer warns about `AvComputedFields` on every run. | Run `aventara:prepare` (step 1). |
| When your `tsconfig.json` extends a file that cannot be found, `aventara-build` refuses in one sentence that names the `extends`, instead of jiti's bare "File '…' not found." | Fix that `extends` or install the package it names. |
| `aventara new` and `aventara init` hide Prisma's update banner on Linux and macOS even when `prisma_hide_update_message` is set in lowercase. | Nothing. |
| The agent and client skills and the error catalog name the new version and carry `A2015`, the new `A2005` and `A2013` text and `AvConflictError`'s new description; the client skill points to the aventara skill's "Scope and responsibilities" section. | Refresh the skills (step 1). |

## From 1.0.0-rc.19 to 1.0.0-rc.20

Several changes can alter what your code does, and each row of the table below says what to do; a row that says "Nothing" needs no change. The two largest: a unique `where` that held a second field beside the identifier now filters the row instead of being refused, and a `Float` that is `Infinity`, `-Infinity` or `NaN` is now a value on every path. Change the version numbers, run the generate steps and refresh the agent skills.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.20 @aventara/nest@1.0.0-rc.20 @aventara/prisma7-adapter@1.0.0-rc.20 @aventara/build@1.0.0-rc.20
# add @aventara/mcp@1.0.0-rc.20 and @aventara/testing@1.0.0-rc.20 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.20 @aventara/nest@1.0.0-rc.20 @aventara/prisma7-adapter@1.0.0-rc.20
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.20
```

In a Next.js app, move `@aventara/next` with `@aventara/core` and the rest. In each frontend, move `@aventara/client`, a dev dependency, to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.20
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.20
```

Next, run the generate step on the server, `npm run aventara:prepare` (`pnpm run aventara:prepare`), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`), so the generated client sends and reads a non-finite `Float` and types a filtered unique `where`.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.20 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.20 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| `update.unique`, `delete.unique`, `upsert.unique` and `find.unique` take filters beside the identifier: `where: { id, status: "PENDING", expiresAt: { gt: now } }`. A row the identifier names that does not meet the filters is the unique miss, `AvNotFoundError` `A2003`, so a compare-and-set step in `framework.transaction([...])` rolls the plan back when it loses. An `upsert.unique` whose row misses the filters runs its create branch. The type is `AvFilteredUniqueWhereInput`. | Nothing is required. Use it for a compare-and-set that must fail loudly ([Querying](/docs/querying)). |
| A unique `where` that names its identifier with an operator object (`where: { id: { equals: 1 } }`) is refused with `V1007` instead of `V1001`, and the `V1007` message of a unique operation's `where` changed. A `where` that held a second identifier or another field beside the identifier was refused with `V1007` and now filters the row. | Change code or tests that match the old code or message. Name the identifier with its value. |
| A `__proto__`, `constructor` or `prototype` key beside the identifier is a field the Resource lacks: `V1005`, and the adapter is not reached. | Nothing. |
| A `Float` can be `Infinity`, `-Infinity` or `NaN` everywhere. A row holding one used to fail every read that returned it with `500 A3000`. On the wire (HTTP, MCP, `POST /_transactions`) it is the JSON string `"Infinity"`, `"-Infinity"` or `"NaN"`; a finite `Float` is still a JSON number. In process and in the generated client it is the number. | Regenerate the client. Code that reads a `Float` over raw HTTP and expects a number must accept these three strings. `avHydrate` (Next.js) turns the tag `{ "$av": "float", "v": "Infinity" }` back into the number. |
| A `Float` you send may be non-finite: it reaches the database as given and `V1004` no longer refuses it, except on Prisma 7 (next row). Over the wire send the name as a string; any other string is refused with `V1003`, and so is a JSON number too large for a double (`1e999`), which used to be read as `Infinity`. A non-finite number inside a `Json` value is still refused. | Send `"Infinity"` instead of `1e999`. Nothing else, unless a test expected `V1004` for a non-finite `Float`. |
| Prisma 7 cannot carry two different non-finite `Float` values in one operation, so the Prisma 7 adapter refuses such an operation before it runs: `422 A2004` with a `V1004` issue per clashing value. It covers writes (including `create.many` rows and nested writes) and filters (`OR`, `AND`, `NOT`, `gt` beside `lt`, relation filters). One non-finite value, the same value repeated, and one `in` list holding several still work. | Send different non-finite values in separate operations or plan steps. |
| A `Float[]` list (PostgreSQL) with `Infinity`, `-Infinity` or `NaN` can be written; before, the write failed with `500 A3001`. | Nothing. |
| `framework.client` takes wire values: a JavaScript `Infinity` number is refused with `V1003`. | Send `"Infinity"` there, or use `framework.application`. |
| The generated client refuses a non-finite number it cannot send with `AvValidationError` (`A2004`) and the server's code (`V1004` inside a `Json` value, `V1001` in an `Int`, a `BigInt` or a `limit`); before, a plain `TypeError`. | Regenerate the client. Code that caught the `TypeError` must catch `AvValidationError`. |
| A refusal's issue no longer carries a path that points at a value the caller did not send (one a pipe, a hook, a `ctx` call or a policy scope supplied, or one a pipe changed). A failed `ctx.<Resource>` call's issue paths point into that call's own arguments, so a stage that rethrows its error shows no path against the outer caller's arguments. | Nothing, unless code read `path` of such an issue. |
| An issue for a filter you sent beside the identifier of a unique `where` keeps its path: `update.unique({ where: { id: 3, amount: "Infinity" }, ... })` on the Prisma 7 adapter answered the `where.amount` issue with no path and now has `["arguments", "where", "amount"]`, as `update.first` already gave. This holds for all four unique operations, a compound identifier, and filters inside `OR`, `AND` and `NOT`. | Nothing, unless code or a test expected no `path` on such an issue. |
| SQLite keeps `NaN` as NULL, as Prisma's client does: a `NaN` for a required column is refused with `422 A2004`, a `NaN` for a nullable column is stored as NULL with no error, and a filter `equals: NaN` or `not: NaN` matches no row. PostgreSQL stores all three values and refuses `Number.MAX_VALUE` with `422 A2004`. On SQLite a `Float` written as `Number.MAX_VALUE` is stored as `Infinity`. | Nothing. |
| A value your own code produces is still held to a finite number: a computed field, an after hook's `{ result }`, an interceptor's own answer and a change an interceptor makes to the rows it was handed. A non-finite one there is a server error (`A3000`, or `A3004` for a hook). An interceptor that copies the rows (`rows.map((row) => ({ ...row }))`) owns their values, so a stored `Infinity` in a copy is an error. | Return the rows `next()` gave you to keep a stored `Infinity`. |
| When a `ctx.<Resource>` call or a `ctx.$sql` statement inside a hook fails on a database error and the hook runs in a transaction that this failure rolls back (an operation with `forceTransaction`, a step of a transaction plan, or a Resource's transaction stage), a filter sees the database's own error, as for the operation's own write. Before, it got the bare `A3001` error. Outside such a transaction a filter still gets the `A3001` error. The hook itself always gets the `A3001` `AvError`. | Nothing. A filter that answers a lock wait or a busy SQLite database as `409 A2013` now works for a write made in a hook, in these transactions ([Pipelines](/docs/pipelines#forcetransaction)). |
| When an `AvError`'s `details` are not sent (over 1,000 characters as JSON, deeper than 16 levels, or not plain JSON data), the diagnostics sink gets an `Error` that says they were dropped, why, and shows the value as readable text, truncated at 300 characters (20 entries per object or array, 4 levels, 80 characters per string). Before it got the bare object. | Nothing. A sink that printed `[object Object]` now prints text. |
| `forceTransaction: true` under a `transactionsStyle` of `"none"` is a type error on the `forceTransaction` key, with a message saying what to change. In a spread configuration, every key used to be marked `never`. | Nothing. |
| The `CONFIG_MOVED_PROPERTY` messages name the release in full: "restrictions moved in 1.0.0-rc.1: use exposed + exemptions" instead of "restrictions moved in rc.1: ...", and the code's description reads "A configuration key moved in 1.0.0-rc.1." The READMEs, `ERRORS.md`, the skills and the type declarations' comments name releases in full too. | Change code or tests that match the old message text. |
| The agent skill says that `forceTransaction` can be set on a layer and a Resource and the narrower setting wins, shows a `$sql` step for a sum or group-by report, says how a script or backfill builds the Framework without a host, says a row the caller needs in the answer is a nested `$create` or a plan step, never an `after` hook, and both skills show the filtered compare-and-set plan. The agent skill, the client skill and the error catalog name the new version. | Refresh the skills (step 1). |

## From 1.0.0-rc.18 to 1.0.0-rc.19

One change can stop your code compiling: `A2014` is no longer produced, so code that names it must go. Everything else adds. Change the version numbers, run the generate steps and refresh the agent skills.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.19 @aventara/nest@1.0.0-rc.19 @aventara/prisma7-adapter@1.0.0-rc.19 @aventara/build@1.0.0-rc.19
# add @aventara/mcp@1.0.0-rc.19 and @aventara/testing@1.0.0-rc.19 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.19 @aventara/nest@1.0.0-rc.19 @aventara/prisma7-adapter@1.0.0-rc.19
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.19
```

In a Next.js app, move `@aventara/next` with `@aventara/core` and the rest. In each frontend, move `@aventara/client`, a dev dependency, to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.19
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.19
```

Next, run the generate step on the server, `npm run aventara:prepare` (`pnpm run aventara:prepare`), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`).

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.19 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.19 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| The code `A2014` is removed. A compare-and-set through `update.first` or `delete.first` (`where: { id, version: expected }`) that loses a race answers the ordinary miss, `A1001` with `data: null`, as when no row matched; it used to answer one conflict code or another depending on timing. Nothing is written either way. `AvOperationCode`, the HTTP status table and `AvConflictError`'s codes drop it. | Delete any code that names it (it no longer compiles) and treat the `null` result as "lost the race". Under `RepeatableRead` or `Serializable` isolation the database may still refuse the losing write, which stays `A2013`. |
| Inside a transaction plan, a losing `update.first` or `delete.first` step answers the miss and the plan goes on; before, a losing step rolled the plan back. | If the plan must be all-or-nothing, refuse in a stage or hook when the step answers `null`, or check the step's result ([Transactions](/docs/transactions)). |
| An `update.first` with a nested `$update` or `$delete` that loses its row to a concurrent writer answers the miss, not the nested write's own "not found". | Nothing, unless you matched that "not found". |
| A host's `state` is told whether the request only reads: `AventaraModule`'s `state(request, { readOnly })`, an access provider's `state` input `readOnly?: boolean`, `@aventara/next`'s `AvNextStateContext.readOnly?` (absent in a Server Component or Server Action), `{ readOnly: false }` on every MCP tool call. | Nothing: a `state` that takes only the request works as before. Use `readOnly` to pick a read replica or a read-only session ([The NestJS host](/docs/nestjs-host)). |
| `forceTransaction` can be set on a layer root and on `resources.<Resource>`. `true` forces every write (a read is never forced this way); an explicit value wins like `limits` does, so `false` turns a wider `true` off. | Nothing. Under a layer `transactionsStyle` of `"none"`, `true` is refused at startup and in the types ([Configuration](/docs/configuration)). |
| A refusal can carry `details`: `new AvError("A4002", { message, details })`. | Nothing. Plain data only, at most 1,000 characters of JSON and 16 levels; not sent for an `A3xxx` code. The generated client types it as `cause.details`; regenerate it. |
| `AvZ.uniqueItems()` is a Json array check. `AvReads<Model>` is exported. | Nothing. |
| Two policy writes that failed with `403 A4002` although the grant allowed them now succeed: an update after a before hook's `ctx` update of the same row, and a write that sends a `VIRTUAL` input once the policy engine answers its write fields as a list. | Nothing. If a `compute` stage fills a governed field from an ungoverned `VIRTUAL` input, govern the input too or check it in the stage. |
| A same-origin browser client takes Access's path (`"/api/auth"`) as its URL. | If your Access is on the API's own origin, state the client's URL as the path and regenerate the client. |
| `aventara-build` resolves the `paths` aliases of `tsconfig.json`; `aventara new` in a pnpm workspace leaves out its own `packageManager` field. | Nothing. |
| The agent skill, the client skill and the error catalog name the new version. | Refresh the skills (step 1). |

## From 1.0.0-rc.17 to 1.0.0-rc.18

Nothing you wrote has to change. One failure goes away (a `500 A3001` on writes to a Resource with a `VIRTUAL` field under a policy), `AventaraModule` starts in a Nest application context, and the CLI prints less. Change the version numbers, run the generate steps and refresh the agent skill.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.18 @aventara/nest@1.0.0-rc.18 @aventara/prisma7-adapter@1.0.0-rc.18 @aventara/build@1.0.0-rc.18
# add @aventara/mcp@1.0.0-rc.18 and @aventara/testing@1.0.0-rc.18 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.18 @aventara/nest@1.0.0-rc.18 @aventara/prisma7-adapter@1.0.0-rc.18
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.18
```

In a Next.js app, move `@aventara/next` with `@aventara/core` and the rest. In each frontend, move `@aventara/client`, a dev dependency, to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.18
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.18
```

Next, run the generate step on the server, `npm run aventara:prepare` (`pnpm run aventara:prepare`), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`).

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.18 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.18 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| `AventaraModule` works in a Nest application context (`NestFactory.createApplicationContext`, a microservice, a CLI or a worker). With no HTTP platform it builds the Framework, provides it as `AVENTARA_FRAMEWORK`, mounts no protocol or MCP routes and logs one line saying so. Before, startup failed with "this application's platform is `none`". | Nothing. A script or worker can import `AventaraModule` and take the Framework from the context ([NestJS host](/docs/nestjs-host#in-an-application-context-no-http)). Express and Fastify behave as before; any other HTTP platform is still refused. |
| With a `policy` or `access` configured, an update, and a create with a nested `$create`, on a Resource that has a `VIRTUAL` field no longer answer `500 A3001`. The policy's read of the written rows now asks only for stored fields; a `VIRTUAL` field's value in the answer still comes from its `compute.read` stage. | Nothing. |
| `aventara new` and `aventara init` hide Prisma's "major update available" banner (they set `PRISMA_HIDE_UPDATE_MESSAGE=1` for the install and `prisma generate`, unless you set it). `aventara init` names your package manager in the Next.js upgrade hint. `aventara-prisma7-generate` no longer prints an `exempt (json-null-is-a-value)` line per run. | Nothing: your own scripts and `prisma` commands are unchanged. Output you parsed from these commands has fewer lines. |
| The agent skill and the error catalog name the new version. | Refresh the skills (step 1). |

## From 1.0.0-rc.16 to 1.0.0-rc.17

Four things can change what your code does: `@aventara/next` needs `next` 16.4.5 or later, an `after` hook that returns a value is now checked, a write aimed at a row outside the caller's scopes answers its miss before any hook runs, and `avApp` and `avClient` list only what their layer has. The rest adds to what you can write. Change the version numbers (and `next` in a Next.js app), check the items in step 2, regenerate once, and refresh the agent skills.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.17 @aventara/nest@1.0.0-rc.17 @aventara/prisma7-adapter@1.0.0-rc.17 @aventara/build@1.0.0-rc.17
# add @aventara/mcp@1.0.0-rc.17 and @aventara/testing@1.0.0-rc.17 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.17 @aventara/nest@1.0.0-rc.17 @aventara/prisma7-adapter@1.0.0-rc.17
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.17
```

In a Next.js app, move `@aventara/next` with `@aventara/core` and the rest, and raise `next` to 16.4.5 or later in the same command (step 2, item 1). In each frontend, move `@aventara/client`, a dev dependency, to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.17
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.17
```

Next, fix the compile errors (`npx tsc --noEmit`, `pnpm exec tsc --noEmit`). Then run the generate steps: on the server `npm run aventara:prepare` (`pnpm run aventara:prepare`), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`), so the generated client's input types carry the shape of a `VIRTUAL` Json field.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.17 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.17 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. Check first

1. **Next.js 16.4.5 or later.** `@aventara/next` now has the peer range `next >=16.4.5 <17`: 16.4.5 fixes seven security advisories that affect Next.js 16.0 through 16.4.4 (the changelog lists them). Raise `next` to `^16.4.6` before or with the Aventara packages (`npm install next@^16.4.6`, `pnpm add next@^16.4.6`), and move `eslint-config-next` to the same version if the app has it (`npm install --save-dev eslint-config-next@^16.4.6`, `pnpm add --save-dev eslint-config-next@^16.4.6`). `aventara init` now refuses a Next.js project whose `next` is below 16.4.5. It reads the `next` range the manifest declares, so a range such as `^16.4.4` is refused too, even when 16.4.5 or later is installed: raise the range to `^16.4.5` or later. The refusal names the version it found, prints the upgrade command for your package manager and writes nothing.
2. **An `after` hook's return value is checked.** An `after` hook was typed to return nothing, so a hook that returned a value did not compile; only one that got past the compiler (through a cast, or in untyped code) had its value ignored. A hook that compiled under rc.16 returns nothing, so it is unaffected. Now a hook on `create.one`, `update.first`, `update.unique` or `upsert.unique` may return `{ result: { ... } }` (see the table below), and any other value answers `A3004`: a value that is neither `undefined` nor `{ result: { ... } }`, a key beside `result`, a result whose value its field does not take, a to-many element without its identifier, a to-one value where the answer holds no row or that names another row, a result that refers to itself, a result on a write that matched no row, and any result on another operation (a delete, a bulk write or a read). If you cast a hook to return a value, make it return nothing, or return `{ result: { ... } }` on purpose. Find such hooks with `grep -rn --include=*.ts 'after' src/` and look at each `after` hook that has a `return` with a value.
3. **A write aimed at a row outside the caller's scopes answers its miss ahead of every hook.** With a policy, an `update.unique`, `update.first`, `delete.unique` or `delete.first` whose row is outside the caller's scopes answers right after the guards, before write compute, interceptors and hooks: `A2003` for a row the caller cannot read, `A4002` for one it can read but not change, `A1001` for a first-style write. An `upsert.unique` whose row exists outside the scopes answers `A4002` before its write compute. A hook can no longer show that such a row exists, or act on it. The same check runs for a transaction's steps ahead of its interceptors and `before` hooks, with the same code and `operation` index. It asks the database one existence question, only when write compute, an interceptor or a `before` hook would run, and never with no policy, when the scopes do not narrow the write, for an upsert, or for an update in `afterChecks`. It can answer a miss for three requests that used to work, so look for them in your plans and hooks:
   - a plan that moves a row into the caller's scopes and then edits it, when a transaction interceptor or `before` hook is configured: send it as two plans;
   - a `before` hook or interceptor that creates the row the write then updates or deletes: write that row with an `upsert` instead;
   - a plan that creates a row with a database-generated string identifier and then names that identifier in a later step: send it as two plans.
4. **`avApp` and `avClient` list only what their layer has.** In `@aventara/next`, once the framework is built (after `await ready()`, or after any call), `"notes" in avApp` is `false` for a Resource the layer hides, and the same holds for a family or variant it removed, as on `framework.application`; `avClient` follows `framework.serverClient`, and `$access` stays on it. `Object.keys` lists only what is there. Code that tested `typeof avApp.notes === "function"`, or enumerated the keys expecting every Resource, now sees the layer's view. Before the framework is built nothing changes: every name still reads as a function, and calling one the layer lacks rejects with `TypeError: ... is not a function`.

### 3. What else changed

| Change | What to do |
| --- | --- |
| An `after` hook on `create.one`, `update.first`, `update.unique` or `upsert.unique` may return `{ result: { ... } }`: the values it changed, merged into the caller's answer through relations (a to-one field by field, a to-many element by its identifier) and replacing every other value whole. The merged answer is projected to the caller's `select` or `include` and the layer's exposure, and read compute runs on it. With several hooks, a later result is merged over an earlier one. It is typed from the Resource's fields and relations ([Answering what an after hook changed](/docs/pipelines#answering-what-an-after-hook-changed)) | Nothing. A hook that recomputed a row no longer needs a second read or an interceptor that patches the answer. A policy's per-row read checks do not run again on the merged values: return only values the caller may read. |
| The rows inside a `$count` relation (`{ data, count }`) now go through read compute and the projection, as a plain list's rows do | Nothing, unless a read compute stage or hidden field was meant to skip those rows: they now follow the same rules as every other row. |
| A `VIRTUAL` field of scalar `json` takes a `json` shape built with `AvZ`, as a Json field the adapter discovered does. A value the caller sends is checked against it with the other field validators, and a value off the shape answers `A2004` with each problem's V-code at its path. The shape types the field in `framework.application`, `framework.client`, a stage's `ctx.$args`, a compute stage's return and the generated client. A `VIRTUAL` field of any other type takes no shape: a type error, and `COMPILER_INVALID_JSON_SHAPE` at startup ([A VIRTUAL input with a shape](/docs/json-fields#a-virtual-input-with-a-shape)) | Nothing. Add a `json` shape to a `VIRTUAL` Json input to check and type it. Run `aventara:prepare` and regenerate the clients after you add one. |
| A `VIRTUAL` field may use any built-in scalar whatever the schema stores, so a schema with no Json, Decimal, BigInt, Bytes or DateTime column no longer refuses one (`COMPILER_MISSING_SCALAR`, or `TS2322` on `"json"`). A name that is not a built-in scalar is still refused. A field named after an inherited object member (`toString`, `constructor`, `hasOwnProperty`) is supported, and its value shadows the row's own method of that name; `__proto__` is refused ([Computed fields](/docs/computed-fields)) | Nothing. Regenerate the clients if you add such a field. |
| The agent skill and the error catalog say more: the `after` hook's `{ result }`, the `A3004` rules for it, and a `VIRTUAL` field's `json` shape | Refresh the skills (step 1). |

## From 1.0.0-rc.15 to 1.0.0-rc.16

A stage's `ctx` now names the pipeline's values apart ([The four values](/docs/pipeline-triggers#the-four-values)), and an operation a layer removes is gone from that layer's objects. Most of the rest turns a `500` into a precise answer or tightens a type. Change the version numbers, fix what no longer compiles or now behaves differently (step 2, the `ctx` change first), regenerate once, and refresh the agent skills.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.16 @aventara/nest@1.0.0-rc.16 @aventara/prisma7-adapter@1.0.0-rc.16 @aventara/build@1.0.0-rc.16
# add @aventara/mcp@1.0.0-rc.16 and @aventara/testing@1.0.0-rc.16 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.16 @aventara/nest@1.0.0-rc.16 @aventara/prisma7-adapter@1.0.0-rc.16
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.16
```

In a Next.js app, move `@aventara/next` with `@aventara/core` and the rest. In each frontend, move `@aventara/client`, a dev dependency, to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.16
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.16
```

Next, fix the compile errors (`npx tsc --noEmit`, `pnpm exec tsc --noEmit`) using step 2. Then run the generate steps: on the server `npm run aventara:prepare` (`pnpm run aventara:prepare`), which now converges in one run after you widen or narrow a Json field's shape or add a field (before, a second run was needed), and in each frontend `npm run avclient:generate` (`pnpm run avclient:generate`), so the client knows `V1022`, takes `{ fresh: true }` on a cached read, and refuses a nested relation argument its edge does not offer.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.16 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.16 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. Fix first: the stage `ctx`

A stage's `ctx` now names the pipeline's values apart, as a database trigger does. Check six things in your server code, the first one first:

1. **`ctx.$args` is the call.** In interceptors, hooks, filters and `compute.read`, `ctx.$args` no longer holds what write compute filled: the same expression now gives the caller's value, with no error. Read the computed value from `ctx.$write` (on a create, an update or an upsert, from the interceptors on). Find what to check with `grep -rn --include=*.ts 'ctx\.\$args' src/`, and look at every hit inside `hooks`, `interceptors`, `filters` or a `read` compute stage. A field a `compute.create` fills is now `T | undefined` in those stages' `ctx.$args`, so some of these reads stop compiling, which points at them.

   ```text
   before: a hook read ctx.$args.data.status    -> QUEUED (compute's value; the caller's FAILED was lost)
   after:  ctx.$args.data.status                -> FAILED (what the caller sent)
           ctx.$write.data.status               -> QUEUED (what will be written)
   ```

2. **Resource transaction stages read `ctx.$plan`.** `ctx.$args.filter(...)` there becomes `ctx.$plan.filter(...)`. The compiler points at each use.
3. **An `after` hook gets the row's id.** A hook that re-read the row by `where.id`, or needed the caller to `select` the id, can read `ctx.$written.id` on `create.one`, `update.first`, `update.unique`, `upsert.unique`, `delete.first` and `delete.unique`.
4. **A `before` hook may return values.** On `create.one`, `update.first` and `update.unique` it may `return { data: { status: "QUEUED" } }` to set a field of the row, instead of checking the caller's arguments plus defaults. A `before` hook that resolves any other value (an `async` hook that returns a `ctx` call's result, say), or a value on another operation, now answers `A3004`: make it return nothing.
5. **A `before` hook that returns a value elsewhere answers `A3004`.** Any value other than `undefined` from a `before` hook on an operation other than `create.one`, `update.first` or `update.unique` (a Resource-wide hook included) is now refused.
6. **With a policy, the write check runs again after the `before` hooks** when one returned values that changed the write: on what is written, against the row as the first check read it, so a hook's values are checked as the caller's are. The first check still runs before any interceptor or hook, so a write the policy refuses runs no hook.

A function that takes a stage's `ctx` and is typed `Parameters<AvGuard>[0]` no longer accepts a hook's `ctx`, which now carries `$write` and `$written`. Type such a helper `AvContext`, the wide stage `ctx`, or give it the narrower type it needs. The compiler points at each call.

### 3. What else changed

| Change | What to do |
| --- | --- |
| An operation a layer's exposure removes is absent from that layer's objects at run time, as it already was from their types. `framework.application` and `framework.appTx` are built from the Application Contract, and `framework.client`, `framework.serverClient`, `framework.clientTx` and `framework.serverClientTx` from the Client Contract, so `"update" in framework.application.MediaAsset` is `false` when the root hides `update`. Calling a removed operation in process throws a `TypeError` (`… is not a function`), where it threw `A2002`. A raw request for it, through `framework.execute`, an HTTP route or an MCP tool, is still refused with `A2002`; on `@aventara/next`, the `avClient` and `avApp` proxies reject with a `TypeError`. The keys of these objects follow the Contract's sorted order | Search for code that called an operation a layer hides and caught `A2002` from an in-process call: catch a `TypeError`, or stop calling it. Code that lists an object's keys sees only exposed operations, in sorted order. Raw requests keep answering `A2002`. |
| A `state` that rejects with an error whose `status` or `statusCode` is the number `409` now answers `409` `A2013` (concurrent modification, retry) instead of `500` `A3000`, on every protocol route, MCP tool call and in-process call, as `401` is `A4000` and `403` is `A4001`. In process the call rejects with an `AvConflictError`. An MCP tool call that throws an `AvError` of its own, such as an access provider's `me` verb, is answered as that error's code instead of `A3000` | If a client treated the `500` as a failure to report, treat `A2013` as retry. Nothing else to change. |
| A call that needs more query parameters than the database takes in one query answers `422 A2009` with one `V1022` ("Database limit exceeded") issue at `["arguments"]`, where it answered `500 A3001`. One unpaged `find.many` that selects an ordered to-many fails from 998 parent rows on SQLite and 32,766 on PostgreSQL; a filter with thousands of `in` values can meet it too. Nothing is read or written ([Limits](/docs/limits-and-safety)) | Page the outer read: read a large set in pages sent together in one `POST /_all`. Treat `V1022` as a `422`, not a server error, in code that branches on `A3001`. |
| A nested `$create` list whose records write their references two ways (a relation `group: { $create }` or `{ $connect }` in one record, a reference field `groupId` in another) answers `422 A2004` with one `V1012` issue at the first record that breaks the form, instead of `500 A3001`. Nothing is written | Write the relation in every record, as `{ $connect: { id } }`, or the reference field in every record. |
| A relation entry inside `select` or `include` refuses in the types each argument its edge does not offer in that layer: a nested `where` without the edge's `nested` filter, an `orderBy` without `order`, and a `limit`, `offset` or `cursor` its pagination does not list (a to-one edge offers none). The server already answered `V1006` | Fix the type errors the compiler shows, or give the edge the capability. Regenerate the client to pick this up. |
| A guard, pipe or compute stage that throws an `A2004` issue at a field the caller left out keeps the issue's `path`. A large `Bytes` value (about 3 MiB and up) now reaches its validators and answers `422 A2004` or `413 A2010`, where it answered `500 A3000`; the generated client decodes such a response too | Nothing. |
| A generated client reads fresh after its own write: a read the server caches takes `{ fresh: true }` in its call options and is sent with `cache: "no-store"` ([Caching reads](/docs/caching-reads)) | Nothing. Use the write's own answer for the row it changed and `fresh: true` for the lists and counts it changed. |
| `@aventara/testing` gains `withStageContext` and `createFaultyAdapter` ([Testing and conformance](/docs/testing-and-conformance)) | Nothing. |
| `aventara new` and `aventara init` fit a pnpm workspace whose root has a Biome configuration (no oxlint or prettier from `nest new`) or a `turbo.json` with one `typecheck` or `check-types` task | Nothing; outside a workspace nothing changes. |
| The agent skill and the error catalog say more: the to-one forms of a nested `$update`, `$upsert` and `$delete`, the `pagination` capability a nested `limit` needs, `delete.count` and `update.count` in a plan step, and the database connection wait as a cause of `A3002` | Refresh the skills (step 1). |

## From 1.0.0-rc.14 to 1.0.0-rc.15

No Contract changes, so a generated frontend client keeps working. What changes is the generated files and the types: stage types now read the root's field definitions, and a compute stage's return is type-checked. Some stage code that compiled under rc.14 no longer does; step 2 lists each case. Change the version numbers, fix what no longer compiles, run the generate steps, and refresh the agent skills.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.15 @aventara/nest@1.0.0-rc.15 @aventara/prisma7-adapter@1.0.0-rc.15 @aventara/build@1.0.0-rc.15
# add @aventara/mcp@1.0.0-rc.15 and @aventara/testing@1.0.0-rc.15 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.15 @aventara/nest@1.0.0-rc.15 @aventara/prisma7-adapter@1.0.0-rc.15
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.15
```

In a Next.js app, move `@aventara/next` with `@aventara/core` and the rest. In each frontend, move `@aventara/client`, a dev dependency, to the same version:

```bash
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.15
# pnpm (in a workspace, add --filter <your frontend package> after pnpm)
pnpm add --save-dev --save-exact @aventara/client@1.0.0-rc.15
```

Next, fix the compile errors (`npx tsc --noEmit`, `pnpm exec tsc --noEmit`): a compute stage's return is now type-checked, and step 2 lists each case. The install runs `aventara:prepare` already, but while a stage does not type-check, `aventara-build` cannot read which fields the configuration computes: it prints the type errors and keeps `computed-fields.generated.ts` as it was (`kept (configuration does not type-check)`). So once the errors are fixed, run the generate steps. On the server, run `npm run aventara:prepare` (`pnpm run aventara:prepare`). The discovery artifact's format is now 5, and the server refuses an artifact of format 4 until it is regenerated. `aventara-build` also writes a new file, `src/generated/aventara/config-facts.generated.ts`, which the discovery artifact imports. Every file `aventara-build` writes (and, in a Next.js app, `src/aventara/client.ts` and `src/aventara/universal.ts`) now opens with `biome-ignore-all` lines, `organizeImports` among them, and ends without a final line break. `aventara-build --check` reports a file an earlier version wrote as stale until you run it. In each frontend, run `npm run avclient:generate` (`pnpm run avclient:generate`) so its client files are written the same way.

Last, refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.15 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.15 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend.

### 2. What changed

| Change | What to do |
| --- | --- |
| A compute stage's return is typed by its field: a model field takes its model type, an added `VIRTUAL` field the type in its `definition`. A Decimal is an `AvDecimal`, a datetime a `Date`, an enum one of its members, and `null` fits only a nullable field. `undefined`, or no `return`, still keeps the current value ([Computed fields](/docs/computed-fields)) | Fix what no longer compiles. A stage that returns one of its `unknown` inputs (`return data.title`): convert it (`String(data.title)`) or check its type first. A stage annotated without the value type (`const slug: AvComputeCreate<Model> = …`) returns `unknown`, which no field takes: write `AvComputeCreate<Model, string>`, with the field's value type (`AvComputeUpdate` and `AvComputeRead` the same). A bare enum literal can widen to `string`: write `() => "LIVE" as const`. |
| A stage's `ctx` calls, a transaction's `tx` and compute's read-only `ctx` type a Json field the root shapes as its shape. A `VIRTUAL` input the root adds is in a variant's typed `ctx.$args` (`ctx.$args.data.tenderedMinor`), and a `ctx` create must write a non-null added input it can create ([The pipeline context](/docs/pipeline-context#the-configurations-definitions)) | Remove the type guards and casts you wrote for those values. Add any missing added input to a `ctx` create. Run `aventara:prepare` again after you change a `definition`. |
| A variant's hooks and interceptors are given resolved arguments: their `ctx.$args` holds no `$ref` (`AvTransactionReference`). Guards, pipes and filters can still see one | Remove the code that narrowed a `$ref` out of a hook's or an interceptor's `ctx.$args`. Keep it in guards, pipes and filters. |
| A write takes a shaped Json value read-only, deep, on every surface (`framework.application`, `ctx`, the generated client), so a frozen value such as a stage's `ctx.$args` fits | Nothing. You can drop a copy or a cast you made only to pass a read-only value. |
| A stage's `ctx.<Resource>.<family>`, and compute's `ctx.<Resource>.find`, is named `AvContextFamilyFacade`, a new export of `@aventara/core`, as `framework.application.<Resource>.<family>` is `AvApplicationFamilyFacade` | Nothing. It is the name a hover or a declaration shows; you never write it yourself. Stages also type-check faster. |
| The docs now state where a transaction `$ref` works with a Json field: as the field's whole value, from another Json field. A `$ref` nested inside a Json value is stored as the reference object, unresolved, and a Json value cannot have `$ref` as its own root key (`A2004`) ([Transactions](/docs/transactions#ref)) | Nothing; behaviour is unchanged. To build Json from an earlier step's result, write the `$ref` into a `VIRTUAL` input field and build the Json in a compute stage. |
| The stale-types warning at startup (`AVENTARA_STALE_GENERATED_TYPES`) covers the root's definitions as well as the computed fields. One stale build gives one warning, with a paragraph for each part that is stale ([Error codes](/docs/error-codes)) | Run `aventara:prepare` when you see it. `aventara-build --check` fails on a stale file too. |
| A transaction plan's references are resolved in time linear in their number, so a plan with thousands of `$ref`s in one nested list no longer takes seconds to validate | Nothing. |
| The server skill covers typed compute returns and the configuration's definitions; the frontend skill says the generated files pass Biome's default rules | Refresh the skills (step 1). |

## From 1.0.0-rc.13 to 1.0.0-rc.14

A patch release: nothing in your configuration has to change, and no Contract changes, so a generated frontend client keeps working. Change the version numbers, rebuild, and refresh the agent skills.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.14 @aventara/nest@1.0.0-rc.14 @aventara/prisma7-adapter@1.0.0-rc.14 @aventara/build@1.0.0-rc.14
# add @aventara/mcp@1.0.0-rc.14 and @aventara/testing@1.0.0-rc.14 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.14 @aventara/nest@1.0.0-rc.14 @aventara/prisma7-adapter@1.0.0-rc.14
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.14
```

In a Next.js app, move `@aventara/next` with `@aventara/core` and the rest. Move each frontend's `@aventara/client` to the same version. Then refresh both agent skills: run `npx @aventara/cli@1.0.0-rc.14 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.14 skill`) on the server, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend. Run `npm run aventara:prepare` on the server (`pnpm run aventara:prepare`): the prebuilt Contracts file records the core version, and in a Next.js app it rewrites `src/aventara/client.ts` with the typed `avHydrate`.

### 2. What changed

| Change | What to do |
| --- | --- |
| `avDehydrate(data)` returns an `AvDehydrated<T>` for data of type `T`, and `avHydrate` of an `AvDehydrated<T>` returns the `T`. `AvDehydrated<T>` is exported by `@aventara/next` and by the generated `@/aventara/client`; it is opaque, so a plain object or data of another type is a compile error where one is expected | Type an SWR `fallback` prop `AvDehydrated<T>` and drop the cast after `avHydrate(fallback)` ([TanStack Query and SWR](/docs/tanstack-query-and-swr#swr)). Pass `avHydrate(fallback)` to `SWRConfig`, never the prop itself. Read data you dehydrate through `@/aventara/universal`. TanStack Query's `serializeData: avDehydrate` and `deserializeData: avHydrate` stay as they are. |
| A Resource or enum named `AvDehydrated` or `avHydrate` is emitted in `src/aventara/client.ts` under its name with `Model` appended, with a warning, as other names the generated client owns are | Import it under the new name the warning gives. |
| On SQLite, a plain operation or `ctx.$sql` that gives up waiting for another request's transaction still answers `A3002`; its diagnostic now names how long it waited, the `maxWait` that ran out and that it never ran | Nothing. Raise `transactionOptions.maxWait`, or keep the transaction that holds the connection shorter. |
| The `A4000` and `A4001` entries of the error catalog (`ERRORS.md`, [Error codes](/docs/error-codes#a4000)) state the whole rule for a `state` that rejects with an authentication library's refusal | Nothing; behaviour is unchanged. |
| The server skill's stage order lists every stage: policy admission, the policy write check, output validation, nested writes' targets and the order under `forceTransaction` | Refresh the skill (step 1). |
| The frontend skill shows the typed SWR pattern and says an edited file is kept with a warning, and replaced with `--force` | Refresh the skill (step 1). |

## From 1.0.0-rc.12 to 1.0.0-rc.13

Before 1.0 the API does not keep backward compatibility, so the changes in behavior are listed plainly in step 2. Every Contract hash changes in this release (the new write limit is part of each Contract's `limits`), so regenerate every frontend client. Most projects change a version number, regenerate and rebuild.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.13 @aventara/nest@1.0.0-rc.13 @aventara/prisma7-adapter@1.0.0-rc.13 @aventara/build@1.0.0-rc.13
# add @aventara/mcp@1.0.0-rc.13 and @aventara/testing@1.0.0-rc.13 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.13 @aventara/nest@1.0.0-rc.13 @aventara/prisma7-adapter@1.0.0-rc.13
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.13
```

Move the frontend's `@aventara/client` to the same version, and run `npx @aventara/cli@1.0.0-rc.13 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.13 skill`) on the server to refresh the server's agent skill, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend to write or refresh its client skill. Then run `npm run aventara:prepare` on the server (`pnpm run aventara:prepare`) and `avclient generate` in each frontend.

### 2. Changes in behavior

| Change | What to do |
| --- | --- |
| A transaction plan with more than 20 write steps is refused before anything runs (`422 A2009`, one `V1014` at `["operations"]`). The new limit `maxTransactionWrites` (default `20`) counts each `create`, `update`, `upsert` and `delete` step and each `appTx.$sql` step; a step with nested `$create`s counts once. It defaults to `20` whatever `maxTransactionOperations` is set to | If a plan needs more writes, raise `maxTransactionWrites` under `limits`, at the root or per layer. Raising only `maxTransactionOperations` does not lift it: raise both ([Limits and safety](/docs/limits-and-safety#the-limits)). |
| Field validators judge every value the caller sent before any write compute stage runs, a field's own `compute.create` or `compute.update` included; after compute, only a value compute set or changed is judged. A caller value a validator refuses now answers `422 A2004` even when compute would have replaced it (before, it was dropped silently), and a caller value that used to break a compute stage (`500 A3000`) is refused `422 A2004` at the field before compute runs | Make sure callers do not send, for a field compute fills, a value its validators refuse. |
| When `state` (the host's `state` option or the `access` provider's `state`) rejects with an object whose `status` or `statusCode` is the number 401 or 403, the request answers `401 A4000` or `403 A4001` instead of `500 A3000`, on every protocol route and MCP tool call, with core's own message. In process (`avClient` in a Next.js Server Component or Server Action, `framework.serverClient.$access.can` given `headers`) the call rejects with an `AvAuthError`. An object whose `status` and `statusCode` are both numbers that disagree is not read as a refusal (`500 A3000`) | Handle `A4000` and `A4001` where a bad credential used to show up as `A3000`; the generated client throws `AvAuthError` for both. |
| Read-only now means no nested write: a relation takes no `$create`, `$connectOrCreate`, `$upsert`, `$update` or `$delete` into a Resource its layer cannot create, update or delete (by its operations and its writable fields). Under `exposed: true` those directives are dropped from the relation, and the ClientContract hash changes. Under `exposed: false` a layer that grants one fails at startup with `COMPILER_READ_ONLY_NESTED_WRITE`. `$connect`, `$disconnect` and `$set` stay | Under `exposed: false`, let such a relation only link: `author: { select: true, create: ["$connect"] }`. Regenerate the frontend client. |
| A field the configuration adds (`lifecycle: ["VIRTUAL"]`) with `nullable: false` is a create requirement in each layer that lets a caller write it at create, unless a `compute.create` (the root's or that layer's) fills it. A create without it answers `422 A2004` with `V1000` at the field, and the types require it | Send it on every create, or declare it `nullable: true`. Regenerate the frontend client. |
| With SQLite through `@prisma/adapter-better-sqlite3`, an operation outside a transaction, and a `ctx.$sql` outside one, runs in a transaction of its own and waits while another request's transaction is open. `transactionOptions` apply: past `maxWait` it answers `A3002`, and `timeout` limits a single plain operation too. A plain call made from inside a transaction's own async context joins it and warns `AVENTARA_PRISMA_SQLITE_TRANSACTION_JOINED` | Check that `transactionOptions.timeout` fits your slowest single operation. Where the warning appears, make the call through the stage's `ctx` instead of the root Framework. |
| `createPrismaAdapter` throws when the Prisma client was built with another driver adapter than the declared `driver` | Make `driver` in `src/aventara.adapter.ts` name the driver adapter your Prisma client is built with. |

### 3. CLI and scaffold changes

These change only what `aventara new`, `aventara init` and `avclient init` write and print. An existing project keeps its files.

- `aventara new` and `aventara init` print the Aventara version they pin first, and, when the registry's `rc` or `latest` tag names a newer one, that version and a command that takes it ([CLI reference](/docs/cli-reference#aventara-new)). A release-age delay is the usual reason `@rc` resolves an older CLI.
- They add a `typecheck` script: `tsc --noEmit` in a NestJS project, `next typegen && tsc --noEmit` in a Next.js one. A project scaffolded before can add the same line by hand.
- They work inside a monorepo: inside a git repository the new project gets no `.git` of its own, and under a pnpm workspace the install runs at the root ([Inside a pnpm workspace](/docs/cli-reference#inside-a-pnpm-workspace)). `aventara new --skip-lint` leaves out `nest new`'s oxlint and prettier.
- The agent skill spells its commands for the project's package manager. `aventara skill` (step 1) refreshes it.
- `avclient init` writes a client-only agent skill, `.claude/skills/aventara-client/SKILL.md`. In a frontend set up before, run `npx avclient skill` (`pnpm exec avclient skill`) to add it.
- A failed `aventara-build` run now changes no generated file. If an older build left `Type 'AvModel' does not satisfy the constraint 'AvAdapterModel'` in every Resource file, run `aventara:prepare` again and fix the first error it prints.

### 4. New and optional

`transactionsStyle: "server"` (forced writes stay atomic, callers send no plans), `AvProtocol.fingerprint` for hand-written transaction plans, `AvZ.oneOf` for a closed set of string values, the `"read"` exemption for read-only Resources and write-only fields, and `ctx` creates that no longer ask for a field the root's or the `application` overlay's `compute.create` fills. Each is optional; see the [Changelog](/docs/changelog#100-rc13).

## From 1.0.0-rc.11 to 1.0.0-rc.12

Before 1.0 the API does not keep backward compatibility, so the breaking change is listed plainly in step 2. Most projects change a version number, regenerate and rebuild.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.12 @aventara/nest@1.0.0-rc.12 @aventara/prisma7-adapter@1.0.0-rc.12 @aventara/build@1.0.0-rc.12
# add @aventara/mcp@1.0.0-rc.12 and @aventara/testing@1.0.0-rc.12 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.12 @aventara/nest@1.0.0-rc.12 @aventara/prisma7-adapter@1.0.0-rc.12
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.12
```

Move the frontend's `@aventara/client` to the same version, and run `npx @aventara/cli@1.0.0-rc.12 skill` (`pnpm dlx @aventara/cli@1.0.0-rc.12 skill`) on the server to refresh the server's agent skill, and `npx avclient skill` (`pnpm exec avclient skill`) in each frontend to write or refresh its client skill. Then run `npm run aventara:prepare` on the server (`pnpm run aventara:prepare`) and `avclient generate` in each frontend.

### 2. Breaking changes

| Change | What to do |
| --- | --- |
| A unique field (`id` included) that a layer may not filter on is no longer a lookup key in that layer. That is a Pick that lists it without `"filter"`, a write-only field, or one with `filter` exempted. `find.unique`, `update.unique`, `upsert.unique`, `delete.unique` and a nested `$connect` or `$connectOrCreate` by it are refused (`V1007`), and the generated client no longer offers them | Give the field `"filter"` in that layer where callers look records up by it: `id: ["select", "filter"]`, not `id: ["select"]`. |
| A layer that keeps a `.unique` operation but has no filterable identifier left fails at startup with `COMPILER_MISSING_IDENTIFIER` | Add `"filter"` to the identifier field, or exempt the `.unique` operations in that layer. |

### 3. Scaffold changes

These change only what `aventara new` and `aventara init` write. An existing project keeps its files.

- The starter `User` model's id is `String @id @default(cuid())` instead of an `Int` autoincrement. A project scaffolded before keeps its schema. Aventara Access needs a `String` `User.id`; to move an existing `Int` id, see [Access's upgrading guide](https://aventara.razor34.dev/access/docs/upgrading#100-rc1-to-100-rc2).
- Prisma, `@prisma/client` and the driver adapter are written at the adapter's range `^7.10.1`, so the first install takes the newest Prisma 7 and never Prisma 8.
- `aventara init` adds `.env` to `.gitignore` whenever it writes to `.env`. If you ran `init` over an existing project before, check that your `.gitignore` lists `.env`.
- `@aventara/nest` is built and tested against NestJS 12.3.2. Its peer range stays `^12.0.0`, so nothing has to change.

## From 1.0.0-rc.8 to 1.0.0-rc.11

`1.0.0-rc.9` and `1.0.0-rc.10` were published between them, so this one step covers all three releases. Before 1.0 the API does not keep backward compatibility, so the breaking changes are listed plainly in step 3. Most projects change a version number, regenerate and rebuild.

### 1. Check Node and Prisma

- Node must be `^22.23.4` or `>=24.22.1` (the Node security releases of 2026-10-20). The `aventara` and `aventara-build` bins refuse an older Node in one sentence naming that range.
- The Prisma 7 adapter needs Prisma `^7.10.1` (`prisma`, `@prisma/client` and the driver adapters). Raise yours first.

### 2. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.11 @aventara/nest@1.0.0-rc.11 @aventara/prisma7-adapter@1.0.0-rc.11 @aventara/build@1.0.0-rc.11
# add @aventara/mcp@1.0.0-rc.11 and @aventara/testing@1.0.0-rc.11 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.11 @aventara/nest@1.0.0-rc.11 @aventara/prisma7-adapter@1.0.0-rc.11
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.11
```

One command moves every `@aventara/*` package together, as in earlier steps. Move the frontend's `@aventara/client` to the same version, and run `npx @aventara/cli@1.0.0-rc.11 skill` to refresh the agent skill.

Then regenerate and rebuild: `npm run aventara:prepare` on the server, and `avclient generate` in each frontend. **Every ClientContract hash changes**, because its limits now carry `maxAll` and `maxAllConcurrency`. A client generated against rc.8 answers `409 A2005` until you regenerate it.

### 3. Breaking changes

| Change | What to do |
| --- | --- |
| A to-one `$update` or `$upsert` beside `$connect`, `$connectOrCreate`, `$create`, `$set` or `$disconnect` on the same relation is refused (`A2004`, `V1012`) | Split it into two writes: relink in one, update the linked row in the other. A to-many operand is unaffected. |
| A reference field written as a value (`authorId: "u2"`) is held to the target's read scope, and a row a write names to link that is not there answers `A4002` where the target has a scope (it answered `A2008` or `A2003`) | Only matters with a policy. Handle `A4002` where you handled those codes. Without a scope the codes are unchanged. |
| A Resource named `all` is refused at construction (`COMPILER_RESERVED_RESOURCE_NAME`) | Rename the model, or keep it out of the Client Contract. |
| The calls an `avClient` makes in one tick are grouped into one `POST /_all` | Nothing to change: each call still resolves or throws on its own. Pass `grouping: false` (per call, or `new AvClient({ grouping: false })`) to send calls one by one. A call with `headers` or a `requestId` already goes alone. |
| `avLazy` keeps no answer across requests on a server | Nothing to change unless you relied on a module-scope `avLazy` sharing its answer. In a Next.js app import `avLazy` from `@/aventara/universal` for one answer per React render. |
| New limit keys `limits.maxAll` (default 10) and `limits.maxAllConcurrency` (default 4) | Nothing to change. Set them at the root or per layer to move them. They are in the ClientContract, so the hash moves. |
| A `client.resources` or `agent.resources` entry for a Resource marked `managedElsewhere` is refused (`COMPILER_UNKNOWN_RESOURCE`) | Configure it at the root or in `application`. |
| `access` together with `policy`, or the module's `state` option beside `access`, is refused | Use one of them. |
| `mcp.authorization.servers` entries with a query, a fragment, an empty path segment or port 0 are refused, and `http://localhost` is refused | Write a loopback server as `http://127.0.0.1:4000`. Use https outside development. |
| An MCP endpoint without `authorization` answers `403` unless the `Host` header is loopback | Call it as `127.0.0.1`, `localhost` or `[::1]`, or configure `authorization`. |
| `Bytes[]` columns no longer offer `equals`, `hasEvery` and `hasSome` | Use `has` or `isEmpty`. |

### 4. Docs moved

The docs are at https://aventara.razor34.dev/framework. The error catalog's `docs` links, `ERRORS.md` and the links in the agent skill point there after you upgrade. Update any bookmark or link of your own.

### 5. New and optional

- Cached reads: add a `cache({ for, maxAge })` stage to opt a `find` in. Nothing is cached until you do. See [Caching reads](/docs/caching-reads).
- `avLazy(() => call)` makes a call only when it is first awaited (calls still run when made, as before). `framework.serverClient.all` and `avClient.all` on the server, `framework.serverClient` for application-value calls, `access` providers, `managedElsewhere` and the Next.js host are new. Each is optional; see the [Changelog](/docs/changelog) for rc.9, rc.10 and rc.11.

## From 1.0.0-rc.4 to 1.0.0-rc.8

`1.0.0-rc.5`, `1.0.0-rc.6` and `1.0.0-rc.7` were never published, so this is the step from rc.4 to the next release. It holds everything planned for them, plus the fixes their checks found: typed policy engines compile in projects that emit declarations, and so do helpers that read the Core Contract (`framework.contracts.core`) and helpers that take or return a call's arguments.

Nothing in your configuration has to change. Two things do need a rebuild, and the construction error reads differently. A Framework without a `policy` serves the same Contracts and the same hashes as rc.4, so a client generated against rc.4 keeps working.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.8 @aventara/nest@1.0.0-rc.8 @aventara/prisma7-adapter@1.0.0-rc.8 @aventara/build@1.0.0-rc.8
# add @aventara/mcp@1.0.0-rc.8 and @aventara/testing@1.0.0-rc.8 to the command if you use them
```

With pnpm, name `@aventara/build` in a second command with the dev flag, so it stays in `devDependencies`:

```bash
# pnpm (in a workspace, add --filter <your server package> after pnpm)
pnpm add --save-exact @aventara/core@1.0.0-rc.8 @aventara/nest@1.0.0-rc.8 @aventara/prisma7-adapter@1.0.0-rc.8
pnpm add --save-dev --save-exact @aventara/build@1.0.0-rc.8
```

One command moves every `@aventara/*` package together. `@aventara/build` stays in `devDependencies`: npm updates a package in the section where it already is. Installing the packages in two commands makes npm print a peer-dependency warning (`ERESOLVE`), because `@aventara/build` needs the same version of `@aventara/core`.

Move the frontend's `@aventara/client` to the same version, and run `npx @aventara/cli@1.0.0-rc.8 skill` to refresh the agent skill.

### 2. Regenerate the discovery artifact and rebuild the prebuilt Contracts

Discovery now records, on the end of a relation that holds the reference, which fields of the target its reference fields name. The artifact's model hash changes, and so does the fingerprint of a prebuilt Contracts file. Run your generate step and `aventara-build` again (`npm run aventara:prepare` in the scaffold; `pnpm run aventara:prepare` with pnpm). Until you do, the prebuilt file reads as stale (`AVENTARA_PREBUILT_STALE`) and the Contracts compile at startup.

### 3. The construction error message names the first problem

`AvConstructionError.message` used to be the stage's sentence alone. It now adds the first diagnostic and how many more there are:

```text
// before
Aventara framework configuration validation failed

// now
Aventara framework configuration validation failed: CONFIG_INVALID_TYPE at adapter.execute: adapter.execute must be a function (+2 more)
```

`stage` and `diagnostics` are unchanged. Code that compares `error.message` to the old sentence should compare `error.stage` or read `error.diagnostics` instead.

### 4. Names that moved

These matter only if your code imports a name from `@aventara/core/internal`, which is not public API. The request types of `framework.execute` and `framework.executeTransaction` left it, and are exported from `@aventara/core` under new names:

| Was, in `@aventara/core/internal` | Now, in `@aventara/core` |
|---|---|
| `FrameworkOperationRequest` | `AvOperationRequest` |
| `FrameworkApplicationOperationRequest` | `AvApplicationOperationRequest` |
| `FrameworkClientOperationRequest` | `AvClientOperationRequest` |
| `FrameworkAgentOperationRequest` | `AvAgentOperationRequest` |
| `FrameworkTransactionRequest` | `AvTransactionRequest` |
| `FrameworkApplicationTransactionRequest` | `AvApplicationTransactionRequest` |
| `FrameworkClientTransactionRequest` | `AvClientTransactionRequest` |
| `FrameworkAgentTransactionRequest` | `AvAgentTransactionRequest` |
| `ClientProtocolIdentity` (a remote request's `protocol`) | `AvRequestProtocol` |

Change the import; the shapes are the same. The old names are gone from `@aventara/core/internal`. New names that the declarations of your helpers can now write: `AvScalarFilterOperands`, `AvScalarWhereInput`, `AvNoAdvertisedMember`, `AvSqlStatementBuilder` and `AvSqlStatementValue`. See [Server-side usage](/docs/server-side-usage#a-helper-that-takes-or-returns-arguments).

### 5. The discovery artifact's `referenceFields`

This matters only if your code reads the discovery artifact (`src/generated/aventara/discovery.artifact.ts`). In `referentialActions.<Resource>.owningEdges[]`, the fields of the Resource itself that hold the reference are now called `referenceFields`; they were called `references`. A model's relation fields already use `references` for the target's fields, so the same word meant two lists in one file. Code that read `owningEdges[i].references` reads `owningEdges[i].referenceFields`.

Regenerate the artifact (`npm run aventara:prepare`; `pnpm run aventara:prepare` with pnpm). The artifact changes only in those keys: the model hash and the prebuilt Contracts file are the same as before the rename.

### 6. Policy additions

These matter only if you write a [policy engine](https://www.npmjs.com/package/@aventara/core#a-policy-engine).

- `fieldsOf({ access: "write" })` also gets `action: "create" | "update"`, so an engine can lock a field on update and still let a create write it. An engine that ignores it keeps working.
- An engine can read a relation's `references` from the discovery model or `framework.contracts.core` and ask one `exists` about the row a create points at. The served Contracts never carry `references`.
- `policy.principal` may be `async`. A rejected promise answers `A3000`, as a throw does.
- A cursor on a row the caller cannot read now answers as a cursor on a missing row. On the Prisma adapter a scoped cursor costs one extra lookup.
- A unique update with a nested write on a row the caller can read but not change answers `A4002`. It answered `A2003` before; a row the caller cannot read still does.
- The `exists` questions an engine is asked select the Resource's primary identifier, never another unique field such as a governed `email`.

## From 1.0.0-rc.3 to 1.0.0-rc.4

This step adds a build step, `aventara-build`, and reshapes the scaffold's configuration so it can run without a database client. It also adds the [policy seam](https://www.npmjs.com/package/@aventara/core#a-policy-engine), which does nothing until you configure `policy`. Without `policy`, the Contracts and their hashes are the ones rc.3 produced, so a client generated against rc.3 keeps working.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.4 @aventara/nest@1.0.0-rc.4 @aventara/prisma7-adapter@1.0.0-rc.4
npm install --save-dev --save-exact @aventara/build@1.0.0-rc.4
# add @aventara/mcp@1.0.0-rc.4 and @aventara/testing@1.0.0-rc.4 to the first command if you use them
```

`@aventara/build` is a new package, a dev dependency, and its version must match `@aventara/core`'s. It needs `typescript` `>=5.7.0 <7`. Move the frontend's `@aventara/client` to the same version, and run `npx @aventara/cli@1.0.0-rc.4 skill` to refresh the agent skill.

### 2. Add `aventara-build` to `aventara:prepare`

The discovery artifact now imports the computed fields from `computed-fields.generated.ts`, a file `aventara-build` writes. A project that passes `--config` to the generate step (every project made by rc.2 or rc.3's `aventara`) must run `aventara-build` after it, or the artifact imports a file that does not exist. In `package.json`:

```json
"aventara:prepare": "aventara-prisma7-generate --schema prisma/schema.prisma --client src/generated/prisma --provider sqlite --driver @prisma/adapter-better-sqlite3 --out src/generated/aventara/discovery.artifact.ts --config src/aventara.config.ts && aventara-build"
```

The generate step no longer reads your configuration. `--config` only names the file whose sibling the artifact imports from.

### 3. Make the configuration a plain value

`aventara-build` runs `src/aventara.config.ts` and `src/aventara.adapter.ts` without a database client, so the configuration cannot build the adapter. Move the adapter out. Before:

```ts
// src/aventara.config.ts
export async function aventaraConfig(prisma: PrismaService) {
  return {
    api: "/api",
    exposed: true,
    adapter: await createPrismaAdapter({
      client: prisma,
      discovery,
      provider: "sqlite",
      driver: "@prisma/adapter-better-sqlite3",
    }),
  } as const;
}
```

After, in three files:

```ts
// src/aventara.config.ts
export const aventaraConfig = {
  api: "/api",
  exposed: true,
} as const;
```

```ts
// src/aventara.adapter.ts
import { describePrismaAdapter } from "@aventara/prisma7-adapter";
import { discovery } from "./generated/aventara/discovery.artifact.js";

export default describePrismaAdapter({
  discovery,
  provider: "sqlite",
  driver: "@prisma/adapter-better-sqlite3",
});
```

```ts
// src/app.module.ts
AventaraModule.forRootAsync({
  imports: [PrismaModule],
  inject: [PrismaService],
  useFactory: async (prisma: PrismaService) => ({
    config: {
      ...aventaraConfig,
      adapter: await createPrismaAdapter({ ...adapter, client: prisma }),
    },
  }),
}),
```

`import adapter from "./aventara.adapter.js"` goes at the top of `app.module.ts`. Wherever else you called `aventaraConfig(prisma)` (a `buildFramework`, a custom host, a script), spread `aventaraConfig` and add the adapter the same way. The Nest server still compiles its Contracts at startup, so it passes no `prebuilt`. Keep the configuration's top level free of side effects: `aventara-build` runs it.

### 4. Let the build gather your Resources (optional)

If your Resources are `defineResource` results in `src/resources/<name>.resource.ts`, delete the hand-written spreads and take the generated tree: `resources: aventaraResources.root`, and `client: { resources: aventaraResources.client }` where some Resource has a client block ([Configuration](/docs/configuration#the-generated-resource-tree)). Two files that define the same Resource now stop the build; spread by hand, the later one silently won.

### 5. Run it

```bash
npm run aventara:prepare      # pnpm: pnpm run aventara:prepare
```

It writes `resources.generated.ts`, `computed-fields.generated.ts` and `contracts.generated.ts` beside the discovery artifact, in `src/generated/aventara/`, which `.gitignore` already covers. Serverless and edge entries can pass the last one as `prebuilt` ([Deploying](/docs/deploying#build-time-contracts)); add `npx aventara-build --check` to CI.

### 6. What else changed

- `select` takes `"$defaults"` as an entry: `select: ["$defaults", "email"]` is the default projection plus `email` ([Querying](/docs/querying)).
- A service method can return `framework.application.Post.find.many` (or any other façade node) without a return type, and the declaration file writes a short reference instead of the whole Contract view ([Server-side usage](/docs/server-side-usage)). An annotation you wrote keeps working.
- `readConfigComputedFields`, `AvPrismaConfigReaderError` and `ConfigComputedFieldsReading` are gone from `@aventara/prisma7-adapter/generate`. Only code that imported them from there is affected.
- `A4002` now also answers a refusal by a configured policy. A project with no `policy` sees no change.
- With a `policy`, `A2003` also answers a unique read of a row outside the caller's read scope and a single-row update or delete of a row the caller cannot read: the caller cannot tell it from a row that does not exist. A row the caller can read but not change answers `A4002`. A project with no `policy` sees no change.

## From 1.0.0-rc.2 to 1.0.0-rc.3

Fixes only: no configuration key moves, nothing is renamed, and the contract's hash does not change, so a client generated against rc.2 keeps working. A few answers change, and code that matched the old ones needs a look.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.3 @aventara/nest@1.0.0-rc.3 @aventara/prisma7-adapter@1.0.0-rc.3
# add @aventara/mcp@1.0.0-rc.3 and @aventara/testing@1.0.0-rc.3 to the same command if you use them
npm run aventara:prepare      # pnpm: pnpm run aventara:prepare
npx @aventara/cli@1.0.0-rc.3 skill
```

If you use `@aventara/mcp` or `@aventara/testing`, put them in the same `npm install` command: `@aventara/nest` asks for the matching `@aventara/mcp`, so installing them one after the other fails with `ERESOLVE`. Move the frontend's `@aventara/client` to `1.0.0-rc.3` as well. `aventara skill` refreshes the agent skill's error reference, which describes `A2004`, `V1001` and `V1004` as rc.3 answers them.

### 2. Empty `NOT`, `AND` and `OR` in a write's `where`

In `update.many`, `update.count`, `update.first`, `delete.count`, `delete.first` and a to-many `$update` or `$delete`, an empty boolean node is now refused with `422` `A2004` and a `V1001` issue at the node, and nothing runs. That covers `NOT: {}`, `AND: {}`, `AND: []`, `OR: []` and an `AND` or `OR` entry that is `{}`, at any depth. In rc.2 the ORM read such a node as no condition, so `delete.count({ where: { NOT: {} } })` deleted every row.

Look for `where` objects you build from optional parts, such as `{ AND: filters }` where `filters` may be empty. Leave the key out when there is nothing to put in it:

```ts
const filters: { published: boolean }[] = []; // conditions collected from the request
const where = filters.length > 0 ? { AND: filters } : {};
```

A `where` that is `{}` itself still means every row, so write that when every row is what you mean. Reads are unchanged and still accept empty nodes, and a to-one relation's `{ author: {} }` still matches the rows that have a related row. See [Filtering](/docs/filtering-sorting-paging#and-or-not).

### 3. A unique value too long for its index

On PostgreSQL, a `@unique` value too long for its index is now answered `422` `A2004` with one `V1004` issue at `["arguments"]`; in rc.2 it was `500` `A3001`. If your error handling matched `A3001` to catch this case, match `A2004` with a `V1004` issue instead, the same answer a value too long for its column already gave. The message for a value too long now reads `The database refused this value: it is longer than the database can hold for its column.`; update any test that compared the old text.

### 4. Issue paths inside a directive's array

An issue inside one entry of a to-many directive's array now names the entry's index: `["arguments","data","posts","$update",1,"data","category"]`, where rc.2 gave `["arguments","data","posts","$update","data","category"]`. This holds for `$create`, `$connect`, `$connectOrCreate`, `$update`, `$delete`, `$upsert`, `$set` and `$disconnect`. Code that matches issue paths, for example to show an error next to a form row, should expect the number after the directive. A directive given one object rather than an array keeps its issue at the directive.

### 5. `--provider` must match the datasource

`aventara-prisma7-generate` now compares `--provider` with the `provider` in the schema's `datasource` block and refuses a mismatch before `prisma generate` runs, so neither the Prisma client nor the artifact is written:

```text
aventara-prisma7-generate: --provider postgresql contradicts the schema's datasource `db` (/home/you/app/prisma/schema.prisma:6), which names provider "sqlite"; pass --provider sqlite.
```

If `aventara:prepare` fails this way after the upgrade, set `--provider` in the script in `package.json` to the provider the schema names (PSL's `postgres` counts as `postgresql`). In rc.2 a wrong flag was accepted and wrote the wrong provider into the artifact and the wrong filter modes into the contract.

### 6. A computed value for a hidden field

When a `compute.create` or `compute.update` stage writes to a field the caller's layer hides, the value is now judged by the field's validators and Json shape as the server defines them, and a refusal answers `500` `A3000`, with an `AvComputedValueError` in your `diagnostics` sink and nothing of the hidden field in the answer. In rc.2 a hidden field's own validators answered the caller `422` `A2004` at the hidden field's path, and a hidden Json field's shape was not checked. A layer that shows the field still answers `A2004` at it. If a client handled that `A2004`, the fix is now on the server: make the compute stage return a value the field accepts. See [Field validators](/docs/field-validators#where-they-run).

## From 1.0.0-rc.1 to 1.0.0-rc.2

A smaller step: no configuration key moves and nothing is renamed. The contract's hash does change once you rerun `aventara:prepare`: each filterable field now lists the filter modes it offers (`filterModes`, and `pathFilterModes` on a `Json` field with path filters). A client generated against rc.1 is then refused as stale, so deploy the server and regenerate your clients together (steps 1 and 3d).

### 1. Install the new versions and regenerate the artifact

```bash
npm install --save-exact @aventara/core@1.0.0-rc.2 @aventara/nest@1.0.0-rc.2 @aventara/prisma7-adapter@1.0.0-rc.2
# add @aventara/mcp@1.0.0-rc.2 and @aventara/testing@1.0.0-rc.2 to the same command if you use them
npm run aventara:prepare      # pnpm: pnpm run aventara:prepare
```

If you use `@aventara/mcp` or `@aventara/testing`, put them in the same `npm install` command, or npm refuses with `ERESOLVE`. Move the frontend's `@aventara/client` to `1.0.0-rc.2` as well.

### 2. Smaller declarations

The discovery artifact now exports the model's type by name, `AvModel` (`typeof model` is that type). A project that emits declarations, as Nest does, writes that name instead of the whole model: the declaration of the scaffold's `aventaraConfig()` drops from about 485 KB to under 1 KB over 50 models, and a `buildFramework` / `AppFramework` module from about 930 KB to under 1 KB. You get it once `aventara:prepare` has regenerated the artifact, which the build and start scripts also do. Your code does not change; you may write `AvModel` where you wrote `typeof model`.

### 3. Typed stage arguments before compute

At a variant, a guard's `ctx.$args`, a pipe's `args` and a filter's `ctx.$args` no longer type the fields your configuration computes on create as present, because write compute runs after them and fills them. If `slug` has a `compute.create`, `args.data.slug` is `string | undefined` in those stages, and a pipe may return a create without it. Code that read such a field as a plain `string` now needs a check (`if (args.data.slug !== undefined)`) or a default. Every other required field is still required. Hooks and interceptors run after compute and still see every required field. See [Pipeline context](/docs/pipeline-context#typed-arguments).

The generated types learn which fields are computed from your configuration. A project created by `aventara` 1.0.0-rc.2 passes it to the generate step already. In a project set up before, add `--config src/aventara.config.ts` to the `aventara:prepare` script in `package.json`:

```json
"aventara:prepare": "aventara-prisma7-generate --schema prisma/schema.prisma --client src/generated/prisma --provider sqlite --driver @prisma/adapter-better-sqlite3 --out src/generated/aventara/discovery.artifact.ts --config src/aventara.config.ts"
```

Without it, those stages may leave any create field out. When you change a compute stage, run `aventara:prepare` again; until you do, the server prints a warning at startup, `generated types are stale: run aventara:prepare`, naming each field that differs. The warning changes nothing at runtime.

### 3a. A missing required field is refused before your stages

A create missing a required field is now refused by the framework's own validation (`A2004`, `V1000` at the field), before the first guard runs, where it was refused after the pipes and compute. Two things follow. Your guards and pipes always see a create that holds every required field except those a `compute.create` fills, which is what their types say. And a pipe can no longer fill a required field the caller left out: if one of yours did, give that field a `compute.create` stage or a database default instead. This holds for nested creates, an upsert's `create` branch and each step of a transaction, which is checked before the transaction opens (a `$ref` counts as a value). The required fields are already listed in the client contract, so callers learn nothing new from the earlier answer.

### 3b. A compute that returns `undefined` for a required field

A `compute.create` stage that returns `undefined` for a field the database requires (not nullable, no default), when the caller did not send it, now fails with `A3000`, and your `diagnostics` sink gets an `AvComputedValueError`: `compute.create on Post.slug returned undefined for a required field`. Before, the create reached the database without the field and its refusal answered `A3001`. Return a value from such a stage in every case, or keep the caller's value with `value ?? …`. See [Computed fields](/docs/computed-fields#what-to-know).

### 3c. `undefined` in data and in filters

- Write data: a field set to `undefined` now counts as not sent, the same as leaving it out. An optional field is omitted, an update leaves the field untouched, and a required create field is missing (`A2004`, `V1000`). A pipe may return a field as `undefined` to drop it. Before, these calls were refused with `V1001`.
- Filters: regenerate the frontend client (`avclient generate`). The new client refuses `undefined` in a `where`, a unique selector or a cursor, and a `where`, `cursor`, `limit` or `offset` key set to `undefined`, with `AvValidationError` `A2004` / `V1001`, before sending. An older client sends JSON without the value, so `where: { id: undefined }` matches every row. Server-side calls already refuse it. Look for filters built from values that may be missing (`where: { id: user?.id }`) and handle the missing case before the call. See [Filtering](/docs/filtering-sorting-paging#undefined-in-a-filter).

### 3d. Filter `mode` and operand types

A filter's `mode` now takes `"default"`, `"sensitive"` or `"insensitive"`, and each field offers only the modes its database can honor (`filterModes` in the contract). With Prisma 7 on PostgreSQL nothing you wrote changes; on SQLite, a `mode: "insensitive"` on a `Json` field, which reached the ORM and was ignored before, is now refused with `A2004` / `V1006` (on a string field rc.1 already refused it; only the message changed). Wrong-typed operands (`isEmpty: 3`, `path: "a.b"`) are refused with `V1001`. Run `aventara:prepare` and regenerate the client so the types list each field's modes. See [Filtering](/docs/filtering-sorting-paging#case-mode).

### 3e. `not`, `mode` and `path` in filters

- `not` holding operators now negates the whole object, on every database. In rc.1 the Prisma adapter got three cases wrong: a `Json` field's `not` with operators matched every row (writes included), a `not` with two operators (`not: { gt: 2, lte: 5 }`) matched none, and `mode` inside `not` answered `500`. Check filters of these shapes; they now return what they say.
- Each filter object stands alone. Rewrite `{ mode: "insensitive", not: { contains: "x" } }` as `{ not: { contains: "x", mode: "insensitive" } }`, and move a `path` next to a `not` inside it. A bare `{ mode }` or `{ path }` is refused with `V1001`.
- Run `aventara:prepare` and regenerate the client: the contract carries the new filter lists.
- A value the database refuses (out of range, a NUL character in PostgreSQL text, too long for its column) is answered `422` `A2004` with the database's reason; in rc.1 it was `500` `A3001`.
- A relation write inside the `data` of a to-many nested `$update` is answered `422` `A2004` / `V1006`; in rc.1 it was `500` `A3001`. Its `data` takes what `update.many`'s does.
- A step that meets an expired or closed transaction answers `500` `A3002`; in rc.1 it was `500` `A3001`.
- A nested write that writes back along the relation it sits in (`author` or `authorId` in a `Post` created in `User.posts`) is refused before the database with `422` `A2004` / `V1012`; in rc.1 it was `500` `A3001`. Relation fields in the contract now name their other end (`inverse`) and their reference fields (`referenceFields`), so the contract hash changes: run `aventara:prepare` and regenerate the client.
- A `compute.read` that writes into its `record` answers `A3000`; the record is the stage's own frozen copy.
- A computed value is checked against every `format` its field declares (`email`, `url`, ...), not only `uuid`; one that breaks it answers `A3000`. A relative path computed into a `format: "url"` field now fails: compute an absolute URL or drop the `format`.

### 4. MCP

- A request with no bearer token (no `Authorization` header, or another scheme such as `Basic`) now gets `WWW-Authenticate: Bearer resource_metadata="..."` with no `error` code, and a body that no longer says "Missing Authorization header". A bad bearer token still gets `error="invalid_token"`. A client that keyed on `invalid_token` for a missing token should read the `401` status instead.
- A `verify` that throws is still `401`, and is now also reported to your `diagnostics` sink as a diagnostic of `kind: "mcp"`.
- With `mcp` set and `@aventara/mcp` missing, the startup error prints the install command pinned to your `@aventara/core` version. See [MCP](/docs/mcp).

### 5. Computed values meet the validators

A `compute.create` or `compute.update` value is now judged by the field's validators, as the caller's input is, at the top level, in nested writes and in both branches of an upsert. A computed value a validator refuses used to be written; now the caller gets `A2004` at the field, like any refusal. A computed value of the wrong type or format still answers `A3000`, and your `diagnostics` sink receives an `AvComputedValueError`. Check that your compute stages return values your own validators accept. `compute.read` values are not judged. See [Field validators](/docs/field-validators#where-they-run).

### 6. A clearer type error for a widening overlay

A `client` (or `agent`) layer under `exposed: false` that names what its parent hid was already a type error. When the configuration comes from a function, the error now ends with a sentence such as `Error: client cannot expose 'User.internalNotes': hidden by root` instead of `not assignable to type 'never'`. A list written inline in `createFramework` still read `Type 'string' is not assignable to type 'never'` in rc.2; from rc.3 it names the sentence too, and both forms end at a line such as `Property '"Error: client cannot expose 'User.internalNotes': hidden by root"' is missing in type 'readonly ["select"]'`. See [Exposure](/docs/exposure#layers-overlays-only-narrow).

### 7. TypeScript 5.7 or later

The server and the client generator now need TypeScript 5.7 or later (below 7 on the server). Under 5.5 and 5.6 a variant's stages written inline in `createFramework` do not type their arguments. Upgrade `typescript` before upgrading Aventara.

### 8. The agent skill

rc.2 adds an agent skill for AI coding agents (`.claude/skills/aventara/` and a section in `AGENTS.md`). A project set up before gets it by running `npx @aventara/cli@1.0.0-rc.2 skill` in the project; run it again after each upgrade. See [AI agents](/docs/ai-agents).

## From 1.0.0-rc.0 to 1.0.0-rc.1

The configuration has a new shape, public type names take an `Av` prefix, and a stage's `ctx` members start with `$`. TypeScript flags each old key, and the startup error names the new place, so between the two you are walked through most of it. The client contract's hash changes for every application (the contract now lists `maxJsonDepth` under `limits`), so every generated client must be regenerated.

### 1. Install the new versions

```bash
npm install --save-exact @aventara/core@1.0.0-rc.1 @aventara/nest@1.0.0-rc.1 @aventara/prisma7-adapter@1.0.0-rc.1
npm run aventara:prepare      # pnpm: pnpm run aventara:prepare
# in the frontend:
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.1
```

Run `aventara:prepare` right after the install: the discovery artifact imports a type that was renamed (`AdapterModel` is now `AvAdapterModel`), so the build fails until it is regenerated. If you use `@aventara/testing`, move it to `1.0.0-rc.1` as well.

### 2. Move the configuration

The mount path's key is `api` (it was `entrypoint`), and the framework reads it back as `framework.api`. Every layer (the root, `application`, `client`) now holds the same six keys: `exposed`, `exemptions`, `transactionsStyle`, `limits`, `pipelines` and `resources`. Everything about one Resource lives under `resources.<Resource>`.

| rc.0 | rc.1 |
|---|---|
| `restrictions` | `exposed` + `exemptions` ([below](#restrictions-become-exemptions)) |
| `fields: { Post: { url: { type, nullable, ... } } }` | `resources: { Post: { fields: { url: { definition: { type, nullable, ... } } } } }` |
| `behaviors: { Post: { fields: { slug: { create, update, read } } } }` | `resources: { Post: { fields: { slug: { pipelines: { compute: { create, update, read } } } } } }` |
| `entrypoint: "/api"` (the mount path) | `api: "/api"`; the generated client and `framework.client.ts` keep their `entrypoint` (the server's URL) |
| `transactions: "none" \| "interactive"` | `transactionsStyle: "none" \| "interactive"` |
| `import { AvZ } from "@aventara/core/json"` | `import { AvZ } from "@aventara/core/avz"` (the same `AvZ`) |
| `defineFields(adapter.model, { ... })` | gone: put each `definition` in `resources`, or use `defineResource<Model>()("Post", { ... })`, which returns `{ root, application?, client? }` to spread as `resources: { ...post.root }` |
| a field definition in `application` or `client` | refused: define the field at the root, hide it in the overlay that must not see it |
| a behavior stage set to `false` in an overlay | gone: compute stages chain (root first, then the overlay's with the root's result as `value`) and cannot be turned off from below |

Before:

```ts
createFramework({
  entrypoint: "/api",
  adapter,
  transactions: "interactive",
  fields: {
    Post: { url: { type: { scalar: "string" }, nullable: false, list: false, lifecycle: ["VIRTUAL"] } },
  },
  behaviors: {
    Post: { fields: { url: { read: { dependsOn: ["slug"], compute: ({ record }) => `/p/${record.slug}` } } } },
  },
});
```

After:

```ts
createFramework({
  api: "/api",
  adapter,
  transactionsStyle: "interactive",
  resources: {
    Post: {
      fields: {
        url: {
          definition: { type: { scalar: "string" }, nullable: false, list: false, lifecycle: ["VIRTUAL"] },
          pipelines: { compute: { read: { dependsOn: ["slug"], compute: ({ record }) => `/p/${record.slug}` } } },
        },
      },
    },
  },
});
```

A compute stage's input is now `{ field, value, data, ctx }` (`{ field, value, record, ctx }` on read). rc.0's `origin`, `resource` and `operation` members are gone: read `ctx.$origin` and `ctx.$operation`, and the stage's placement tells you the Resource. On a field the adapter discovered, you may restate its own `type`, `nullable` and `list`; a different type, a `format` or `capabilities` there is refused.

Each old key is a `CONFIG_MOVED_PROPERTY` at startup. `createFramework` (or `AventaraModule`) throws an `AvConstructionError` whose `stage` says which step failed and whose `diagnostics` list every problem found there, each with a `code`, a `path` and a `message`:

```ts
// error.name === "AvConstructionError"
// error.message === "Aventara framework configuration validation failed: CONFIG_MOVED_PROPERTY at restrictions: restrictions moved in 1.0.0-rc.1: use exposed + exemptions (+1 more)"
{
  stage: "configuration",
  diagnostics: [
    { code: "CONFIG_MOVED_PROPERTY", path: "restrictions", message: "restrictions moved in 1.0.0-rc.1: use exposed + exemptions" },
    {
      code: "CONFIG_MOVED_PROPERTY",
      path: "behaviors",
      message: "behaviors moved in 1.0.0-rc.1: use resources.<Resource>.fields.<field>.pipelines.compute",
    },
  ],
}
```

The rest of these docs abbreviate a diagnostic to one line, `stage  code  path: message`:

```text
configuration  CONFIG_MOVED_PROPERTY  restrictions: restrictions moved in 1.0.0-rc.1: use exposed + exemptions
configuration  CONFIG_MOVED_PROPERTY  behaviors: behaviors moved in 1.0.0-rc.1: use resources.<Resource>.fields.<field>.pipelines.compute
```

#### `restrictions` become `exemptions`

Under `exposed: true` (the root's default), an exemption names what to hide:

| rc.0 `restrictions` | rc.1 `exemptions` (under `exposed: true`) |
|---|---|
| `User: { hidden: true }` | `resources: { User: true }` |
| `User: { fields: { passwordHash: { hidden: true } } }` | `resources: { User: { fields: { passwordHash: true } } }` |
| `passwordHash: { capabilities: { select: false, filter: false, order: false } }` | `passwordHash: ["select", "filter", "order"]` |
| `email: { capabilities: { filter: ["equals"] } }` (keep only `equals`) | `email: { filter: ["not", "in", "notIn", "lt", "lte", "gt", "gte", "contains", "startsWith", "endsWith"] }` (every other operator the field offers; on PostgreSQL add `"mode"`) |
| `operations: { delete: { first: false, unique: false, count: false } }` | `operations: { delete: true }` or `operations: { delete: ["first", "unique", "count"] }` |
| `client: { restrictions: { ... } }` | `client: { exposed: true, exemptions: { resources: { ... } } }` |

Before and after:

```ts
// rc.0
restrictions: {
  User: { fields: { passwordHash: { hidden: true }, email: { capabilities: { filter: ["equals"] } } } },
},
client: {
  restrictions: { AuditLog: { hidden: true }, Post: { operations: { delete: { count: false } } } },
},

// rc.1
exemptions: {
  resources: {
    User: {
      fields: {
        passwordHash: true,
        // every operator except `equals`; on PostgreSQL also "mode"
        email: { filter: ["not", "in", "notIn", "lt", "lte", "gt", "gte", "contains", "startsWith", "endsWith"] },
      },
    },
  },
},
client: {
  exposed: true,
  exemptions: { resources: { AuditLog: true, Post: { operations: { delete: ["count"] } } } },
},
```

To keep only `equals`, exempt every other operator the field offers. A Prisma string field offers the ten above plus `mode` (on every database since rc.2), so the list names `"mode"` too. Name the exact operators your adapter offers for that field (the client contract lists them); naming one it does not offer is a startup error. Three rules are new:

- A list always means "exempt these". rc.0's `filter: ["equals"]` meant "keep only `equals`".
- An overlay only narrows. rc.0's `hidden: false` in an overlay brought back what the root hid; that is now refused, with a message that names the other overlay. Expose the entry at the root and hide it in the overlay that must not see it.
- An overlay that sets `exemptions` must set its own `exposed`.

Where a relation may be projected or written (rc.0's `scopes` and position lists) is now the adapter's fact and cannot be narrowed. A unique operation left without an identifier used to disappear quietly; it is now refused (`COMPILER_MISSING_IDENTIFIER`): hide the operation too. See [Exposure](/docs/exposure).

### 3. Rename the `ctx` members

Every framework member of a stage's `ctx` starts with `$`. The rest of `ctx` is your Resources ([The pipeline context](/docs/pipeline-context)). The old names are gone with no alias: reading one is a type error, and `undefined` at runtime.

| rc.0 | rc.1 |
|---|---|
| `ctx.resource`, `ctx.family`, `ctx.variant`, `ctx.nested` | `ctx.$operation.resource`, `.family`, `.variant`, `.nested` |
| `ctx.args` | `ctx.$args` |
| `ctx.origin` | `ctx.$origin` |
| `ctx.requestId` | `ctx.$requestId` |
| `ctx.transport` | `ctx.$transport` |
| `ctx.contract` | `ctx.$contract` |

A model whose name starts with `$` is now refused at startup (`COMPILER_RESERVED_RESOURCE_NAME`).

### 4. Rename the types

Every public type and class is `Av` plus what it is. There are no aliases. The ones most projects import:

| Package | rc.0 | rc.1 |
|---|---|---|
| `@aventara/core` | `FrameworkError` | `AvError` |
| | `FrameworkConfig` | `AvConfig` |
| | `Framework` | `AvFramework` |
| | `Guard`, `Pipe`, `BeforeHook`, `AfterHook`, `Interceptor`, `Filter` | `AvGuard`, `AvPipe`, `AvBeforeHook`, `AvAfterHook`, `AvInterceptor`, `AvFilter` |
| | `PipelineContext` | `AvContext` |
| | `ComputeContext` | `AvComputeContext` (a compute stage's read-only `ctx`) |
| | `ComputedRead`, `ComputeOnCreate`, `ComputeOnUpdate` | `AvComputeRead`, `AvComputeCreate`, `AvComputeUpdate` |
| | `FrameworkConstructionError` | `AvConstructionError` |
| | `FrameworkDiagnostic`, `FrameworkMisuseEvent` | `AvDiagnostic`, `AvMisuseEvent` |
| | `Decimal` | `AvDecimal` |
| | `Contract`, `CoreContract`, `ApplicationContract`, `ClientContract` | `AvContract`, `AvContractCore`, `AvContractApplication`, `AvContractClient` |
| | `ExecutionOptions`, `Operation`, `ValidationIssue` | `AvExecutionOptions`, `AvOperation`, `AvValidationIssue` |
| | `defineFields` | removed; `defineResource` |
| generated client (`AvClient.ts`) | `FrameworkError` | `AvError` |
| | `ValidationError`, `NotFoundError`, `ConflictError`, `AuthError` | `AvValidationError`, `AvNotFoundError`, `AvConflictError`, `AvAuthError` |
| | `ContractMismatchError`, `InternalError`, `ProtocolError`, `TransportError` | `AvContractMismatchError`, `AvInternalError`, `AvProtocolError`, `AvTransportError` |
| | `CallOptions`, `Fetch`, `Cause`, `Decimal`, `Operation<T>` | `AvCallOptions`, `AvFetch`, `AvCause`, `AvDecimal`, `AvOperation<T>` |
| | `OperationCode`, `ValidationCode`, `ValidationIssue` | `AvOperationCode`, `AvValidationCode`, `AvValidationIssue` |
| `@aventara/client` (`framework.client.ts`) | `ClientConfigInput`, `ConfigValue`, `EnvReference` | `AvClientConfigInput`, `AvClientConfigValue`, `AvEnvReference` |
| `@aventara/testing` | `FakeAdapter`, `FakeAdapterOptions`, ... | `AvFakeAdapter`, `AvFakeAdapterOptions`, ... |
| `@aventara/prisma7-adapter` | `PrismaAdapterOptions`, `PrismaDiscoveryArtifact`, ... | `AvPrismaAdapterOptions`, `AvPrismaDiscoveryArtifact`, ... |

Functions keep their names (`createFramework`, `createPrismaAdapter`, `createFakeAdapter`, `defineClientConfig`, `env`), and so do `AventaraModule` and its option types. Error classes a log may name changed too (`AvComputedValueError`, `AvOutputValidationError`, `AvPipeOutputError`, `AvUnmountedRouteError`, ...). The complete list is in each package's `CHANGELOG.md`. In the generated client, an enum whose name now collides with one of these is renamed (`AvDecimal` becomes `AvDecimalEnum`); an enum named `Decimal` keeps its name.

### 5. Check your hooks and pipes

The stages run in one order: guards, pipes, validators, interceptors, `before` hooks, the operation, `after` hooks, then the interceptors unwind. Every interceptor now wraps every hook: in rc.0 every `before` hook ran ahead of every interceptor and every `after` hook after them, and the overlay's `after` hooks ran after the root's (now before). A hook that relied on that order needs a look ([Pipelines](/docs/pipelines#order)).

Field pipes and validators now run after the guards and the operation's pipes. A guard sees a value as the caller sent it, not trimmed by a field pipe. In a transaction, a step's guards and pipes run before the transaction opens, so a `ctx` call they make no longer joins it.

Pipes return new arguments. The arguments every stage gets are frozen, so a pipe that changed `args` in place and returned `undefined`, or a hook that changed `ctx.$args`, now throws a `TypeError` (answered `A3000`). Return a new object from a pipe instead:

```ts
// rc.0
pipes: [(args) => { (args as any).where.tenantId = tenant; }],
// rc.1
pipes: [(args) => ({ ...(args as object), where: { ...(args as { where: object }).where, tenantId: tenant } })],
```

A guard that read the signed-in user from somewhere else can now read `ctx.$state.user`, seeded by `AventaraModule`'s `state` option ([The pipeline context](/docs/pipeline-context#request-state)).

Nested writes now run the target Resource's own guards and field stages: a client `Post.create` with a nested `category: { $create }` is refused when `Category`'s create guard refuses it. If a guard of yours did not expect nested calls, `ctx.$operation.nested` is `true` for them.

### 6. Server-side calls return data and throw

`framework.application`, `framework.client` and `framework.transaction` now settle like the generated client: they resolve the data and throw every failure as an `AvError` subclass, exported from `@aventara/core`. Code that read the envelope reads the result directly:

```ts
// rc.0
const res = await framework.application.Post.find.unique({ where: { id }, select: ["id", "title"] });
if (res.code !== "A1000") return null;
return res.data;

// rc.1
try {
  return await framework.application.Post.find.unique({ where: { id }, select: ["id", "title"] });
} catch (error) {
  if (error instanceof AvNotFoundError) return null;   // A2003
  throw error;
}
```

A committed `framework.transaction([...])` resolves its steps' results in order (`const [user, post] = await framework.transaction([...])`); a failed one throws with `cause.operation`. `error.code` and `error.cause` are what the envelope carried. `framework.execute` and `framework.executeTransaction` are unchanged and still answer the envelope. A stage's `ctx` calls throw the same subclasses ([Server-side usage](/docs/server-side-usage#errors)).

### 6b. Send every required create field

Create calls are now typed by the contract's `createRequirements`. After regenerating the Prisma artifact (`npm run aventara:prepare`, which writes format 3) and the frontend client, a create that leaves out a required field, or writes a required relation neither way or both ways (`author` and `authorId`), no longer compiles. Fix each call by sending the field, or choose one way to write the relation. If a pipe fills a required field on the server, move it to a [`compute.create`](/docs/computed-fields) stage (or give the column a default) so callers may omit it. This matters most for a field you hid from a layer and filled with a pipe (a `tenantId`, an `ownerId`): while that layer can still create the Resource, startup now refuses the hidden field (`COMPILER_HIDDEN_REQUIRED_FIELD`) until a `compute.create` stage fills it or the layer's create operations are exempted. A layer that hides only `authorId` but keeps `create.many` or `create.count` is refused too, since a bulk record cannot write `author`: exempt those two variants there (`operations: { create: ["many", "count"] }`). See [Relations and nested writes](/docs/relations-and-nested-writes#required-relations-and-fields).

### 7. Regenerate the frontend client

```bash
npm run avclient:generate     # in the frontend
```

Then rename the imports from `AvClient.ts` (step 4). Until it is regenerated, an old client is answered `A2005` on every call. The regenerated client also types filter operators per field (an operator a field does not offer is a compile error) and runs [field validators](/docs/field-validators) before it sends.

### 8. Behaviour changes to know about

| What | rc.0 | rc.1 |
|---|---|---|
| `$connect` to a record that does not exist | `422 A2004` | `404 A2003`, same message (`The operation's arguments referenced a record that does not exist.`) |
| The same on `update.first` | `A2014` | `A2003`; a duplicate unique value through `update.first` is `409 A2008` (was `A3001`) |
| `cause.message` of `A2001` / `A2002` | `Operation arguments failed framework validation.` | `The requested Resource is not available.` / `The requested operation is not available on this Resource.` |
| A transaction step with an operation outside the grammar | `Operation is not part of the standard operation grammar.` | `Operation "dance.one" is not available on Resource "posts".`, as for a single call |
| A `$ref` with no `fingerprint` | `A2007` / `V1017` | `A2004` / `V1000` (a wrong fingerprint is still `V1017`) |
| A plan mixing `appTx` and `clientTx` steps | ran | refused: `A2004` / `V1020` |
| Operators inside `not` (`{ not: { contains: "a" } }`) | not checked against the field's operators | checked at every depth (`V1006`); each object `not` counts toward `maxNestingDepth` |
| A Json value nested very deeply | written, then `A3003` over HTTP | refused with `A2009` / `V1021` past `maxJsonDepth` (64) |
| Validator and Json-shape issues | `{ code, path, message }` | also `check` and `params` |
| `ctx.$sql` outside a transaction | (new in rc.1) | a plain statement: no transaction is opened around it, under any `transactionsStyle` |
| An error a transaction step throws that its own filters leave unhandled | answered | goes on to the Resource transaction filters first |
| A create missing a required field, or writing a required relation both ways | `A2004` at runtime | a type error first; the runtime answer is unchanged |
| The contract | no create requirements | each Resource's `createRequirements`; the client contract hash changes |

New things you can use: [field validators](/docs/field-validators), [stages at every level](/docs/pipelines#where-stages-go), field pipes and write guards, Resource transaction stages, `forceTransaction`, the [executor `ctx`](/docs/pipeline-context) with `ctx.$sql` and `ctx.$transaction`, and [`appTx.$sql`](/docs/transactions#sql-steps-apptxsql).

## From 0.1.0-pilot.4 to 1.0.0-rc.0

This section uses the names `1.0.0-rc.0` had (`FrameworkError`, `restrictions`, `ctx.origin`, ...). After it, continue with [From 1.0.0-rc.0 to 1.0.0-rc.1](#from-100-rc0-to-100-rc1).

One rename needs your hands, and the rest is regenerating. The steps were run on a project made by pilot.4's `aventara new` (a guard that read `scope` and a frontend generated by pilot.4's `avclient`), moved to the release candidate's packages. Nothing sent over HTTP changes.

### 1. Install the new versions

Exact versions, the three server packages together, then the frontend generator:

```bash
npm install --save-exact @aventara/core@1.0.0-rc.0 @aventara/nest@1.0.0-rc.0 @aventara/prisma7-adapter@1.0.0-rc.0
npm run aventara:prepare      # pnpm: pnpm run aventara:prepare
# in the frontend:
npm install --save-dev --save-exact @aventara/client@1.0.0-rc.0
```

`npm install <package>` does not run `postinstall` (verified with npm 11), so run `aventara:prepare` right after the install; until you do, the build stops with a type error from the old artifact.

`@aventara/core` now depends on `zod`; npm installs it for you, and only `@aventara/core/json` loads it.

### 2. Rename `scope` to `origin`

Where a request came from is now `origin` (`"application"` or `"client"`), everywhere it used to be `scope`. There is no alias:

| Where | Before | Now |
|---|---|---|
| The context a guard, pipe, hook, interceptor or filter receives | `ctx.scope` | `ctx.origin` |
| The context a computed field's behavior receives | `ctx.scope` | `ctx.origin` |
| What your `diagnostics` function receives | `d.scope` | `d.origin` |
| A request you give `framework.execute` / `framework.executeTransaction` (a custom host) | `{ scope: "client", ... }` | `{ origin: "client", ... }` |
| The type `OperationScope` (deprecated) | `OperationScope` | `RequestOrigin` |
| The Nest log line for an internal failure | `(client scope, request ...)` | `(client origin, request ...)` |

TypeScript finds every typed use. A guard written as `Pick<PipelineContext, "scope" | "family">` stops compiling (verified):

```text
src/aventara.config.ts(11,43): error TS2344: Type '"scope" | "family"' does not satisfy the constraint 'keyof PipelineContext'.
```

and a configuration that holds it is refused where it is used (`Property 'scope' is missing in type 'PipelineContext<...>'`). Replace `scope` with `origin` and the errors go. Search your code too: `grep -rn "scope" src`. A check in untyped code, or on a value typed `any`, is not caught: `ctx.scope === "client"` compiles and is simply never true, because the property is gone. If you grep your server log for `client scope`, grep for `client origin`.

### 3. Optional: drop the `Pick` workaround

Callbacks annotated with the exported `Guard`, `Pipe`, `BeforeHook`, `AfterHook`, `Interceptor` and `Filter` types now type-check in an `as const` configuration, so the structural annotation `Pick<PipelineContext, "family" | "transport">` is no longer needed. It keeps working, so this is optional cleanup:

```ts
// before
const requireSignIn = (ctx: Pick<PipelineContext, "family" | "transport">) => { /* ... */ };
// now
const requireSignIn: Guard = (ctx) => { /* ... */ };
```

An inline arrow in a function-returned `as const` configuration still needs an annotation ([Pipelines](/docs/pipelines#typing-a-stage)).

### 4. Regenerate the frontend client

```bash
npm run avclient:generate
```

The client is bound to the contract's hash, and a release can change what the contract states. This one does, for every Prisma-backed application: the Contract now carries `referenceWrites: "uniform"`, so its hash changes even for a project with a single `User` model and no relations (measured from `0.1.0-pilot.4` to `1.0.0-rc.0`). An old client is answered `A2005` until you regenerate it. A to-many relation adds a second change: the `where` of its nested `$update` and `$delete` now takes plain fields only. Regenerate the client after upgrading; the new one also gains the wider `$ref` types, the type error for a nested relation filter, and its guard against unreadable arguments ([Keeping in sync](/docs/keeping-in-sync)).

Regenerate the discovery artifact (step 1 ran it). Its format is now 2: it records, for each relation, the fields that hold its reference. An artifact from an earlier version is refused with a message that says so. Run `npm run aventara:prepare` (or `aventara-prisma7-generate`); `npm install` also runs it through `postinstall`.

Run the artifact step first, then `avclient generate` (`npm run avclient:generate`).

### 5. Behaviour changes to know about

| What | Before | Now |
|---|---|---|
| A server-side call (`framework.application`, `framework.client`, the `tx` builders, `execute`) | read your object lazily | copies it once at the door. An object you change or revoke afterwards no longer affects the call. |
| A class instance or `Map` where arguments belong, or a value that cannot be read | accepted, or `A3000`; from `appTx`/`clientTx` a `TypeError` | `422 A2004` / `V1001` at the value ([Server-side usage](/docs/server-side-usage#what-a-server-side-call-accepts)). A transaction builder never throws. |
| A literal `null` in a filter operator with no `null` meaning (`gt: null`, `contains: null`, `in: null`) | `500 A3001` | `422 A2004` / `V1001` |
| A relation filter in the `where` of a nested `$update` or `$delete` through a to-many relation | `500 A3001` | `422 A2004` / `V1006` |
| `diagnostics` | unexpected failures only | also your own `A3xxx` errors (`deliberate: true`), output-validation and computed-value failures, and an unmounted route in a custom host. A sink that pages on every report should check `deliberate` ([Request IDs and diagnostics](/docs/request-ids-and-diagnostics#what-else-reaches-it)). |
| A reference field and its own relation in one record (`authorId` with `author: { $connect: … }`), or, on Prisma, one relation written through its field and another directly | the database refused it: `500 A3001` | `422 A2004` / `V1012` before the database is asked ([Relations and nested writes](/docs/relations-and-nested-writes#writing-relations)) |
| A malformed `framework.execute` request object | mostly `A3000`, or run as if well formed | `422 A2004`, one issue per wrong member |
| The `message` of an issue your own code throws | the standard text for its code | your text, if non-blank and at most 1,000 characters |
| `$ref` in a transaction | a value in `data` only | a value, `$connect`, `$disconnect`, `$set`, `$connectOrCreate`, a unique `where`, a `cursor`, any filter, nested writes ([Transactions with $ref](/docs/transactions-with-ref)). A `$ref` to a step that comes later is now `V1016`. |

### 6. Imports from `@aventara/core`

The main entry exports fewer names. Every name removed was undocumented; every documented name (`createFramework`, `FrameworkConfig`, `defineFields`, `Decimal`, `FrameworkError`, the pipeline types and the rest) is still exported. If your code imported something that is gone, it was reaching into internals: `@aventara/core/internal` exists for Aventara's own packages and has no stability promise, so do not move your imports there. If a name you relied on is missing, tell us what you needed it for.

### 7. If you wrote a host, a test setup or scripts

- Custom host: mount every entry of `protocol.surface()`. A route left out now produces a diagnostic ([Custom host](/docs/custom-host#a-route-the-host-left-out)).
- Testing kit: `@aventara/testing` loads from CommonJS, and gains `AvProtocolCorpus` and the corpus as JSON ([Testing and conformance](/docs/testing-and-conformance)).
- CLI output: `aventara new`, `aventara init`, `avclient init` and `avclient generate` write their steps to stderr and keep stdout for results; `aventara new` prints its next steps last, after the commit line (pilot.4 printed them before it). A script that read the old order should read the `Next:` block instead. `--verbose` is new on `aventara`. The `prebuild` and `prestart` hooks the scaffold writes are unchanged.
- Typed JSON: nothing to do unless you want it: [JSON fields](/docs/json-fields).

## From 0.1.0-pilot.3 to 0.1.0-pilot.4

Your code and the contract do not change; pilot.4 changes the discovery artifact's format and the scripts the scaffold writes. The steps follow from the release notes; this hop was not run as a separate upgrade.

Install the packages exact, then regenerate the artifact once:

```bash
npm install --save-exact @aventara/core@0.1.0-pilot.4 @aventara/nest@0.1.0-pilot.4 @aventara/prisma7-adapter@0.1.0-pilot.4
npm run aventara:prepare      # pnpm: pnpm run aventara:prepare
```

If you skip the second step, the build stops in `aventara.config.ts` with:

```text
error TS2741: Property 'regenerate_with_aventara_prepare' is missing in type ... but required in type 'PrismaDiscoveryArtifact<...>'
```

That is the symptom of an artifact from an older adapter; `aventara:prepare` fixes it ([Troubleshooting](/docs/troubleshooting#build-error-property-regenerate_with_aventara_prepare-is-missing)). At start-up the adapter also refuses an old artifact with a message that names `aventara:prepare`.

Projects made by pilot.4's `aventara new` or `aventara init` also get `prebuild`, `prestart`, `prestart:dev` and `prestart:debug` scripts, each `npm run aventara:prepare` (`pnpm run aventara:prepare` with pnpm), so building or starting regenerates the artifact first. An existing project does not get them from an upgrade; add them to `package.json` yourself if you want the same behaviour. They run under npm and pnpm; pnpm with `enable-pre-post-scripts=false` skips them, so run `aventara:prepare` yourself there.

The frontend client needs no regeneration for this release. Update `@aventara/client` to the same version, exact (`npm install --save-dev --save-exact @aventara/client@0.1.0-pilot.4`); its generated output differs only in the documentation comments it copies from `@aventara/core`.

## From 0.1.0-pilot.1 or pilot.2 to 0.1.0-pilot.3

For an unchanged schema and configuration, your server code does not change, and the contract the server serves keeps the same hash: a frontend client generated by pilot.1 still calls a pilot.3 server and is accepted. This was verified by creating a server and a Vite frontend with the `0.1.0-pilot.1` packages, then upgrading both to `0.1.0-pilot.3`; the old client counted users on the upgraded server before it was regenerated.

Three things need doing, though: regenerate the discovery artifact (its format changed), regenerate the frontend client (it is now written for your project's own imports), and, if the frontend runs in a browser on another origin, allow its origin on the server.

From pilot.2, the artifact and client are already in the new format, so the steps below shrink to the server's CORS lines (and re-running `avclient init`). That shorter path follows from the release notes; it was not run separately.

### What changed

| Area | Change |
|---|---|
| Discovery artifact | Its format changed: it now records the Prisma client it was generated from, and which fields a create requires. Regenerate it with `npm run aventara:prepare`. A pilot.1 artifact is refused. |
| Generated client | It is written for your project: its imports follow your `tsconfig.json` (extensionless, `.js` or `.ts`), and you import it like your own files. Next.js with Turbopack now works. Regenerate it. |
| Frontend config | `avclient init` writes `framework.client.ts` (it loads like `prisma.config`: `.ts`, `.mts`, `.cts`, `.js`, `.mjs`, `.cjs`). A pilot.1 `framework.client.mts` keeps working; you do not have to rename it. |
| Frontend `init` | It refuses a plain-JavaScript project (no `tsconfig.json`) before writing anything, type-checks with your own TypeScript, and adds `.env` to the frontend's `.gitignore`. `avclient --version` works. |
| CLI | `--orm` takes `prisma7`; `aventara new` ends with a git commit; `.env` is in the scaffold's `.gitignore`; `aventara --version`, `-v`. |
| Scaffold | `src/main.ts` enables CORS from `CORS_ORIGINS` and holds a commented-out rate limiter. |
| Errors | A create that omits a required field is `422` `A2004` / `V1000` (it was `500` `A3001`). A `BigInt` outside signed 64-bit is `V1004`. Orphaning a required child is `409` `A2008` (it was `A3001`). A pipe returning invalid arguments is `500` `A3004`. |
| Server log | Every internal failure (`A3000` to `A3004`) writes one line to Nest's log. |

### Steps: server

Use exact versions (the three packages move together), then regenerate the artifact yourself: `npm install <package>` does not run your `postinstall` script (verified with npm 11.19; a plain `npm install` does).

```bash
npm install --save-exact @aventara/core@0.1.0-pilot.3 @aventara/nest@0.1.0-pilot.3 @aventara/prisma7-adapter@0.1.0-pilot.3
npm run aventara:prepare
npm run build
npm run start:prod        # Aventara mounted 30 operations at /api (...)
```

If you skip `aventara:prepare`, the old artifact no longer fits the new adapter, and the build stops with a type error in `src/aventara.config.ts` (verified):

```text
src/aventara.config.ts:15:7 - error TS2739: Type '{ readonly prismaVersion: "7.10.0"; ... }' is missing the following properties ...
  node_modules/@aventara/prisma7-adapter/dist/prisma.adapter.d.ts:20:14
    20     readonly discovery: PrismaDiscoveryArtifact<M>;
```

Where the build does not stop, the server refuses to start with an instruction instead. Either way the fix is the same: `npm run aventara:prepare`.

To allow a browser frontend on another origin (this project was made before the scaffold did it), add the lines the new scaffold writes to `src/main.ts`, after the line that creates the application, and the variable to `.env`. `aventara init` will not do it for you: it refuses a project that already uses Aventara.

```ts
const app = await NestFactory.create(AppModule);
const corsOrigins = (process.env.CORS_ORIGINS ?? '')
  .split(',')
  .map((origin) => origin.trim())
  .filter(Boolean);
app.enableCors({ origin: corsOrigins.length > 0 ? corsOrigins : false });
```

```bash
CORS_ORIGINS="http://localhost:5173,http://localhost:3001"
```

See [Deploying](/docs/deploying#cors-and-browsers) and [Rate limiting](/docs/limits-and-safety#rate-limiting).

### Steps: frontend

Pin the generator exactly. `npm install --save-dev @aventara/client@pilot` (or `@latest`) writes a caret range (`"^0.1.0-pilot.3"`), which lets the generator drift from the server; `--save-exact` keeps the pin that `avclient init` wrote (verified):

```bash
npm install --save-dev --save-exact @aventara/client@0.1.0-pilot.3
npm run avclient:generate
# avclient: regenerated 38 files into .../src/api (checked: types): ...
```

Regenerating rewrites `AvClient.ts` and `generated/` as TypeScript with imports spelled for your project. In the Vite `react-ts` project of this test, the `.js` specifiers of pilot.1 became `.ts`, `import avClient from "./api/AvClient"` stayed valid, and `tsc -b && vite build` passed. Check how your own imports of the client should read now: [Importing the client](/docs/client-setup#importing-the-client) (`./api/AvClient`, `./api/AvClient.js` under `nodenext`, `./api/AvClient.ts` where you import `.ts` files). `framework.client.mts` was used as it was.

Optionally run `npx avclient init --yes` once more: on a configured frontend it keeps your config and adds `.env` to `.gitignore` if it is not there (verified: it reported `initialized ...: .gitignore` and `up to date`).

If the frontend is a browser app on another origin, the server's `CORS_ORIGINS` must include it (above).

## From 0.1.0-pilot.0 to 0.1.0-pilot.1

This hop was verified separately against the published pilot.0 and pilot.1 packages. To reach pilot.3 from pilot.0, take this hop first (or go straight to pilot.3 with the steps above, then rename the config as below).

For an unchanged schema and configuration, nothing in your server code changes. This was verified by creating a project with `@aventara/cli@0.1.0-pilot.0`, generating a frontend client with `@aventara/client@0.1.0-pilot.0`, then upgrading both:

- the contract the upgraded server serves has the same hash as before, so the existing frontend client is still accepted (`avclient generate` answers `up to date`);
- regenerating the client with the new generator writes byte-identical files for that contract.

### What changed

| Area | Change in pilot.1 |
|---|---|
| Frontend config | `avclient init` wrote `framework.client.mts`, which loads in CommonJS and ESM projects alike. In pilot.0 the file was `framework.client.ts`, which a CommonJS project could not load (`Cannot use import statement outside a module`). From pilot.2 the loader reads `.ts` in every project again, and `init` writes `framework.client.ts`; with two config files present, generation is refused. |
| TypeScript | The frontend accepts TypeScript `>=5.5`, including 7. Under 7 the post-generate check is a syntax and shape check, with a warning. `@aventara/cli` and the Prisma adapter still need TypeScript `<7` on the server. |
| Startup | Nest logs one line: `Aventara mounted <N> operations at /api (+ GET /api/_contract, POST /api/_transactions, POST /api/_all)`. |
| Errors | A request missing identity headers answers `400 A2000` naming the missing headers (`The Aventara-Protocol-Version and Aventara-Contract-Hash headers are missing.`). |
| CLI | The next-step instructions print the right runner (`npx` or `pnpm dlx`) and `@pilot`; `--help` works on `aventara new\|init` and `avclient init\|generate`. |

### Steps

Server, in your NestJS project (use the exact version; the three packages move together):

```bash
npm install --save-exact @aventara/core@0.1.0-pilot.1 @aventara/nest@0.1.0-pilot.1 @aventara/prisma7-adapter@0.1.0-pilot.1
```

`npm install` runs your `postinstall` script, `aventara:prepare`, which rewrites the discovery artifact and the Prisma client. Then build and restart:

```bash
npm run build
npm run start:prod        # the log shows: Aventara mounted 15 operations at /api (...)
```

Frontend:

```bash
npm install --save-dev --save-exact @aventara/client@0.1.0-pilot.1
npx @aventara/client@0.1.0-pilot.1 init --yes     # renames framework.client.ts to framework.client.mts
npx avclient generate
# avclient: up to date: .../src/api already holds this deployment's client; nothing was written.
```

`init --yes` is safe to rerun on a configured frontend: it reports what it removed or replaced (here, `removed framework.client.ts, framework.client.mts`, meaning the `.ts` was replaced by the `.mts`) and then generates (`up to date` when nothing changed). If you would rather do it by hand, rename the file to `framework.client.mts`; its contents are unchanged.

If you have a CommonJS frontend that could not load `framework.client.ts` under pilot.0, the rename is the fix.

## The general upgrade flow

1. Read what changed. The [changelog](/docs/changelog) lists each release; look for entries under your packages. Each package also ships its own `CHANGELOG.md` in `node_modules/@aventara/<package>/`. A pilot release may change APIs; a release candidate changes them only to fix what testing finds.
2. Upgrade the server packages together. `@aventara/core`, `@aventara/nest` and `@aventara/prisma7-adapter` are released at the same version; install the same exact version of all three. The scaffold pins them exactly for this reason.
3. Regenerate the discovery artifact. `npm run aventara:prepare`. It runs on a plain `npm install` via `postinstall`, but not on `npm install <package>`, so run it yourself after upgrading packages by name. At startup the server checks the artifact against itself and against the installed Prisma major (read from the installed `@prisma/client`'s `package.json`; where it cannot be read, the server starts and warns `AVENTARA_PRISMA_VERSION_UNCHECKED`), and the Prisma adapter compares the models and field names recorded in the artifact with the live Prisma client. It refuses to start, with a message naming `npm run aventara:prepare`, when a model or field was added, removed or renamed since the artifact was written, or when the artifact was written by an older Aventara version. It does not detect a change that keeps every model and field name (a field's type, default or attribute changed), so regenerate after any schema change and run `aventara:prepare` in the same build as your schema and Prisma client, never from a stale checkout.
4. Rebuild and test. `npm run build`, your test suite, and a look at the startup log.
5. Deploy the server. If its contract changed, the hash changed.
6. Upgrade and regenerate the frontend. `@aventara/client` is a development dependency, pinned exactly: bump it with `--save-exact` (a plain `npm install -D @aventara/client@rc` turns the pin into a caret range), then `npm run avclient:generate`. Commit the diff: if the output is byte-identical, the contract did not change.
7. Deploy the frontend. A frontend built from an older contract is refused with `A2005` until it is regenerated ([Deploying](/docs/deploying#the-frontend-client)).

### Prisma

Aventara's Prisma adapter supports Prisma `^7.10.1` (its `peerDependencies`). A Prisma 6 or 8 project needs a different adapter package: Prisma vocabulary stays inside the adapter, and each major has its own. Upgrade Prisma itself the way Prisma documents, then `npm run aventara:prepare`.

### What changes the contract hash

Anything that changes the client contract: schema changes (a field, an enum member, a relation), exposure (`exposed`, `exemptions`) at the root or under `client`, a field `definition`, a field validator on a field the client sees, adding or removing a compute phase, `limits` and `transactionsStyle` under `client`. Server-only changes (stages, the code inside a compute stage, diagnostics, `application` overrides) do not. A package upgrade changes it only when the release changes the contract's content, which is why an unchanged schema can upgrade across releases with the same hash.

### Rolling back

Install the previous exact version of the three server packages, run `npm run aventara:prepare`, rebuild. If the schema changed in between, roll the database back with your migration tooling first. The frontend client generated against the newer contract needs the contract it was generated against: regenerate it from the rolled-back server.

## See also

- [Deploying](/docs/deploying)
- [Frontend client](/docs/keeping-in-sync)
- [CLI reference](/docs/cli-reference)
- [Troubleshooting](/docs/troubleshooting)
