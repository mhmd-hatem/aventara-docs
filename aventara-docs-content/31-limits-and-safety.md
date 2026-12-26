---
title: Limits and safety
description: The limits that bound what a caller can ask for, how to change them per layer, and what the framework refuses before your database ever sees a request.
order: 31
section: guides
---

# Limits and safety

An API that accepts a query language needs ceilings, or one request can ask for the whole database, nest forty levels deep, or send a gigabyte. Aventara sets conservative defaults, lets you tune them per layer, and checks every request against the contract before it reaches your ORM.

## The limits

| Limit | Default | What it bounds | Refusal |
|---|---|---|---|
| `maxRequestBytes` | `1048576` (1 MiB) | The decoded size of a request body. | `413` `A2010` |
| `maxNestingDepth` | `12` | Levels of nested relations in a `select`/`include`. | `422` `A2009` / `V1013` |
| `maxListLimit` | `250` | The largest `limit` of a list or of a nested to-many relation, and the page size when a read sends none. | `422` `A2009` / `V1014` |
| `maxBooleanNodes` | `50` | Nodes in a `where` tree (`AND`/`OR`/`NOT` and conditions). | `422` `A2009` / `V1015` |
| `maxTransactionOperations` | `20` | Steps in one transaction plan, every step counted: reads and `$sql` steps as well as writes. `POST /_all` is not a transaction and is bound by `maxAll` instead. | `422` `A2009` / `V1014` |
| `maxTransactionWrites` | `20` | Write steps in one transaction plan: each `create`, `update`, `upsert` and `delete` step, and each `$sql` step (a statement cannot be classed as a read, so it counts as a write). Reads are not counted. It defaults to `20` on its own, whatever `maxTransactionOperations` is set to: raising only the step limit still caps a plan at 20 writes, so raise both. It counts steps, not rows: a `create` step with nested `$create`s is one write. | `422` `A2009` / `V1014` |
| `maxJsonDepth` | `64` | Levels of nesting inside a Json field's value. | `422` `A2009` / `V1021` |
| `maxAll` | `10` | Operations in one [Operation Set](/docs/operation-sets) (`POST /_all`). | `422` `A2009` / `V1014`, for the whole request |
| `maxAllConcurrency` | `4` | Operations of one Operation Set running at once. | none: the rest wait their turn |

All of them are in the contract you can read at `GET /api/_contract` under `limits`:

```json
"limits": {"maxAll":10,"maxAllConcurrency":4,"maxBooleanNodes":50,"maxJsonDepth":64,"maxListLimit":250,"maxNestingDepth":12,"maxRequestBytes":1048576,"maxTransactionOperations":20,"maxTransactionWrites":20}
```

## Changing them

`limits` is one of the six layer keys, so it goes at the root and, to differ for one origin, in the `application`, `client` or `agent` overlay (the agent starts from the layer it [extends](/docs/mcp#what-an-agent-can-reach-the-agent-layer), the client's by default). Each limit an overlay sets wins for that origin; every other limit comes from the root (for the agent, from the layer it extends) ([Configuration](/docs/configuration#root-and-layer-overrides)). Define only the limits you change:

```ts
return {
  api: "/api",
  adapter: /* ... */,
  limits: { maxListLimit: 100, maxNestingDepth: 3, maxJsonDepth: 32 },
  client: {
    limits: { maxListLimit: 25, maxRequestBytes: 4096, maxBooleanNodes: 5 },
  },
} as const;
```

Remote callers get the client layer's limits (25 rows, 4 KiB, 5 `where` nodes, depth 3, Json depth 32); your own server code gets the root's (100 rows, depth 3, Json depth 32). Client limits are part of the client contract, so changing them changes its hash: regenerate the frontend client.

Each limit, as a caller sees it with that configuration:

```json
// Post/find/many {"limit":26}                                  (client layer, maxListLimit 25)
{"data":null,"code":"A2009","cause":{"message":"Operation arguments failed framework validation.","issues":[{"code":"V1014","path":["arguments","limit"],"message":"limit exceeds maxListLimit (25)."}]}}

// the same call from your own code: framework.application.Post.find.many({ limit: 101 }) -> maxListLimit 100
{ data: null, code: 'A2009', cause: { issues: [ { code: 'V1014', ... } ] } }

// four levels of relations (posts -> author -> posts -> category) with maxNestingDepth 3
{"data":null,"code":"A2009","cause":{"message":"Operation arguments failed framework validation.","issues":[{"path":["arguments","select"],"code":"V1013","message":"Request nesting exceeds maxNestingDepth (3)."}]}}

// a where with six OR branches, maxBooleanNodes 5
{"data":null,"code":"A2009","cause":{"message":"Operation arguments failed framework validation.","issues":[{"path":["arguments","where"],"code":"V1015","message":"Boolean/filter node count exceeds maxBooleanNodes (5)."}]}}

// a 5 000-character name, maxRequestBytes 4096
{"data":null,"code":"A2010","cause":{"message":"The request body exceeds the maximum request size."}}      // HTTP 413
```

Nesting depth counts relation levels: three levels (`posts` -> `author` -> `posts`) pass with `maxNestingDepth: 3`, a fourth is refused. A plan of 21 steps is refused with `A2009` before anything runs, and so is a plan with 21 write steps under the default `maxTransactionWrites`. Raising `maxTransactionOperations` alone does not lift the write limit; raise `maxTransactionWrites` with it. The write count is per step: one `create` with nested `$create`s counts once, however many rows it writes. To let remote callers read in a plan but write only a little, lower `maxTransactionWrites` on the `client` layer (`0` allows read-only plans); to take plans away from them while forced writes still run in a transaction, use `transactionsStyle: "server"` ([Configuration](/docs/configuration#transactions)).

`POST /_all` (an [Operation Set](/docs/operation-sets)) is not a transaction. `maxAll` bounds it, not the two plan limits, and a write in it that ran stays written whatever the others answered.

The value of a [Json field](/docs/json-fields) has its own limit, `maxJsonDepth`. Each object or array inside the value is one level, counted from the value itself, so the same value has the same room at the top of `data`, inside a nested write, or in a `where` filter. With the default of 64, a value 64 levels deep is accepted; one more level is refused with `A2009` at the field, before anything is written:

```json
// Post/create/one with a "meta" value 65 levels deep: {"a":{"a":{"a": ... 1}}}
{"data":null,"code":"A2009","cause":{"message":"Operation arguments failed framework validation.","issues":[{"path":["arguments","data","meta"],"code":"V1021","message":"Json value depth exceeds maxJsonDepth (64)."}]}}
```

Rich-text documents fit well under 64. In a TipTap or ProseMirror document each node adds two levels (its object and its `content` array), so a paragraph inside a list nested five levels deep is around 30 levels. If you store deeper documents, raise `maxJsonDepth`. It does not affect `maxNestingDepth`.

`maxRequestBytes` counts decoded bytes: a compressed body (`gzip`, `deflate`, `br`) is measured after inflation, so compression does not get around it. A [cached read](/docs/caching-reads)'s compressed `q` is measured the same way, once inflated. See [HTTP protocol](/docs/http-protocol) and [NestJS host](/docs/nestjs-host#requests).

A `Bytes` value travels as base64 text inside the JSON body, so it takes 4 bytes on the wire for every 3 it holds, and the whole body, not the value alone, must fit in `maxRequestBytes`. At the default 1 MiB, a request can carry under 768 KiB of `Bytes` in total; raise `maxRequestBytes` to take more. A value past the limit answers `413` `A2010`, and a value within it that breaks a `maxSize` validator answers `422` `A2004` (`V1004`). Size is not a reason for a failure: a `Bytes` value of several MiB reaches its validators and is answered by one of these two. Do not store large files in a `Bytes` column ([Enums and scalars](/docs/enums-and-scalars#bytes)).

## Operation Sets

Two limits bound `POST /_all`, the request that carries [several operations at once](/docs/operation-sets):

- **`maxAll`** (default `10`) is how many operations one request may carry. More is refused whole, before anything runs: `422 A2009`, `V1014` at `["operations"]`. The generated client never sends more: it splits a larger group into several requests. Each operation is then held to every other limit on its own, as on its own route.
- **`maxAllConcurrency`** (default `4`) is how many of one request's operations run at once. The others wait and start in key order. It keeps one request from taking the whole database pool, so you don't need a larger pool for `/_all`. It must be a whole number of at least `1`; `limits.maxAllConcurrency must be a whole number of at least 1` is refused at startup.

```ts
return {
  api: "/api",
  adapter: /* ... */,
  limits: { maxAll: 20, maxAllConcurrency: 6 },
  client: { limits: { maxAllConcurrency: 2 } },
} as const;
```

Server code is different: `framework.serverClient.all` and Next's `avClient.all` run in process, take any number of calls (`maxAll` guards the HTTP route only), and start at most `maxAllConcurrency` of their `avLazy` calls at once.

## Database limits

The limits above are Aventara's. Your database has its own, and the one a read can meet is how many query parameters one query may carry: 999 on SQLite, 32,766 on PostgreSQL. Since every to-many relation a read selects is paged, Prisma 7 reads it with one parameter per parent row, at every level of the read. The count is per level, over the whole read: the second level's parents are the rows of every first-level page. With the default page of 250, a second level reaches SQLite's limit already: 4 rows with 250 related rows each, each with a relation of its own.

The Prisma 7 adapter handles this for reads. When Prisma refuses a read for this reason, the adapter reads it again with the parent rows in chunks under the limit, each parent's page in Prisma's order. A read that fits in one statement is sent as before. The chunks are separate statements, as Prisma's own relation loading is: on PostgreSQL each sees what was committed before it ran, so a parent's page can include rows committed after the first statement, and a parent deleted in between reads with no related rows. Read in a [transaction](/docs/transactions) where the pages must agree.

A write is not read again: a write whose returned selection is past the limit answers `A2009` / `V1022`. Select less in the write, and read the rest afterwards.

A filter can meet the same limit: on SQLite, `where: { id: { in: [...] } }` with 998 or more values in a `find.many` (Prisma splits such a list itself only in a read with no `orderBy`, `limit` or `offset`, and every `find.many` now carries a `limit`, its page size), `notIn` with 5,000 values, a `find.count` with 5,000 `in` values, or a `where` of 1,200 `OR` branches (past the default `maxBooleanNodes` of 50, so only where you raised it).

Prisma refuses the call before it reaches the database, so nothing is read or written. Aventara answers it as a limit, `422` `A2009`, with one `V1022` issue ("Database limit exceeded.") at the arguments:

```json
{"data":null,"code":"A2009","cause":{"message":"The call needs more query parameters than the database takes in one query.","issues":[{"path":["arguments"],"code":"V1022","message":"The database refused this call: it needs more query parameters than the database takes in one query, as a nested to-many read under too many parent rows, or a filter with too many values, does. Page the outer read, or split the filter."}]}}
```

No Aventara limit changes the database's. Split the filter's list into several calls, or page the read.

### Reading a large set: pages in one `/_all`

To read more rows than one page, count them first, then read them in pages and send every page together. The pages go out as one [Operation Set](/docs/operation-sets) (`POST /_all`), and you merge them in order:

```ts
import avClient from "./api/AvClient";

const PAGE = 250; // at most the layer's maxListLimit

const total = await avClient.User.find.count();
const offsets = Array.from({ length: Math.ceil(total / PAGE) }, (_, page) => page * PAGE);

const pages = await avClient.all(
  Object.fromEntries(
    offsets.map((offset, page) => [
      `p${page}`,
      avClient.User.find.many({
        orderBy: { id: "asc" },
        limit: PAGE,
        offset,
        select: ["id", "email", { posts: { select: ["id", "title"], orderBy: { id: "asc" } } }],
      }),
    ]),
  ),
);

const users = offsets.flatMap((_, page) => pages[`p${page}`] ?? []);
```

The keys are yours (`p0`, `p1`, …). The generated client makes its own keys for the request, but if you send `POST /_all` by hand, every operation key must be an identifier: a numeric key such as `"0"` or `"250"` is refused with `422` `A2004` / `V1001` ("Every operation key must be an identifier.").

What this gives you, and what it does not:

- **A stable order is required.** Every page orders by the same unique field (`id` here). Without it, two pages can return the same row, or miss one.
- **Offset paging, not cursor paging.** A cursor page starts at a row of the page before it, so it cannot be sent before that page has answered. Offsets can all be sent at once.
- **Not one snapshot.** `/_all` is not a transaction: a row created, deleted or moved while the pages run can be missed or read twice. When the pages must agree with each other, read them in a [transaction](/docs/transactions) (bounded by `maxTransactionOperations`), or accept the drift.
- **Bounded by your limits.** `limit` is at most `maxListLimit` (250 by default). One `/_all` carries at most `maxAll` calls (10 by default); the generated client splits a larger group into several requests by itself, and the server runs at most `maxAllConcurrency` (4 by default) of one request's calls at once.
- **A relation pages too.** Each user's `posts` here is one page of at most `maxListLimit` posts. A user with more needs its own reads of `Post` (or the relation's own `offset` or `cursor`).

## What is refused by default

The framework validates every operation against the contract of the layer it runs in. Before the ORM runs, these fail with `A2004` (HTTP 422) and a precise issue list in `cause.issues`:

| Request | Issue |
|---|---|
| A field that does not exist or is hidden | `V1005` |
| An operator the field does not offer (`$gt`, `contains` on an `Int`) | `V1006` |
| A value of the wrong type (`"id": "1"`) | `V1001` ("Value must be a 32-bit integer number.") |
| A value outside an enum, or a malformed date, decimal, big integer or base64 | `V1002`, `V1003` |
| `select` together with `include` | `V1008` ("select and include are mutually exclusive.") |
| A field with `select: false`, `filter: false` or `order: false` used where it is not allowed | `V1008`, `V1006` |
| A negative or fractional `limit` | `V1001` |
| A cursor with no explicit, deterministic `orderBy` | `V1009` |
| A relation directive the contract does not offer | `V1006` / `V1012` |

and, before validation even starts:

| Request | Answer |
|---|---|
| An operation the layer does not advertise (`delete` switched off, an unknown family) | `404` `A2002` |
| A Resource that is hidden or does not exist | `404` `A2001` |
| A body that is not a JSON object, or malformed JSON | `400` `A2000` |
| A content type other than `application/json`, or an unsupported `Content-Encoding` | `415` `A2011` |
| A missing `Aventara-Protocol-Version` or `Aventara-Contract-Hash` header | `400` `A2000`, naming the missing header |
| A contract hash that is not the current one (a stale client) | `409` `A2005` |

Example, a stale client:

```json
{"data":null,"code":"A2005","cause":{"message":"Generated client contract does not match the server. Regenerate the client."}}
```

Nothing the caller sends is ever put into a query as raw text: arguments are validated into the framework's own query language and translated by the adapter. No caller can send SQL. The only SQL is your own server code's, through `framework.appTx.$sql` and `ctx.$sql`, written as a tagged template whose values are always bound parameters ([Transactions](/docs/transactions#sql-steps-apptxsql)).

## Planned failures and unplanned ones

| | Planned | Unplanned |
|---|---|---|
| Examples | validation, not found, conflict, limits, auth | a database failure the framework cannot classify, an error thrown in your own code |
| Caller gets | a specific code and a message you can show | `A3000` / `A3001` / `A3004`: "Internal framework error." / "Adapter execution failed." / "A server pipeline produced invalid arguments." |
| Raw error | none | your [diagnostics reporter](/docs/request-ids-and-diagnostics) only; one log line with the code, operation and request id goes to the server log |

Raw database errors, SQL, connection strings and stack traces are never put in `cause`.

## Rate limiting

The limits above bound one request. How many requests a caller may make is a different question, and Aventara does not count requests for you: add a rate limiter at the platform level, or in front of the server (a proxy, an API gateway), or write one as an [operation observer](/docs/operation-observers), whose `admit` can refuse an operation with `A2015` and a `Retry-After` before the policy and guards run.

`@nestjs/throttler` does not protect Aventara's routes. It is a Nest guard, and no Nest guard, interceptor or pipe runs on Aventara's protocol routes (they are registered on the HTTP platform directly; see [NestJS host](/docs/nestjs-host#what-runs-on-aventara-routes)). Verified: with `ThrottlerGuard` installed as a global guard and a limit of 2, a Nest controller route answered `200 200 429 429 429` and Aventara's `GET /api/_contract` answered `200` five times in a row.

A limiter that is HTTP-platform middleware does run. On Express (what `aventara new` scaffolds), use `express-rate-limit`:

```bash
npm i express-rate-limit
```

```ts
// src/main.ts
import { rateLimit } from 'express-rate-limit';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  // ...
  app.use(rateLimit({ windowMs: 60_000, limit: 100 }));   // 100 requests per minute per IP
  await app.listen(process.env.PORT ?? 3000);
}
```

The scaffold's `main.ts` has these lines commented out, with a link to this section; pick your own limits and uncomment. With `limit: 3`, verified against a running server:

```text
GET /api/_contract  ->  200 200 200 429 429

HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 3
X-RateLimit-Remaining: 0
Retry-After: 60
Content-Type: text/html; charset=utf-8

Too many requests, please try again later.
```

The `429` is the limiter's own answer, not an Aventara envelope, so the generated client raises an `AvTransportError` with `status` `429` (`The response to "User" find.count (HTTP 429) is not an Aventara response envelope.`). Read `Retry-After` from your own fetch, or handle `429` there ([Client errors](/docs/client-errors)).

On Fastify, the equivalent is `@fastify/rate-limit`, registered on the Fastify instance; this page's example was run on Express only. Limits keyed by IP behind a proxy need the proxy's address handled (`trust proxy` on Express): see the limiter's own documentation. Rate limits are per process by default; with several instances, use a shared store or limit at the proxy.

### CORS is not access control

`CORS_ORIGINS` (or any `enableCors` setting) tells browsers which origins may read the API's answers. A server, a script, `curl` or a bot ignores it entirely, so it neither authenticates callers nor limits them. [Guards](/docs/authentication-and-guards) decide who may call; rate limiting decides how often.

## Defense in depth

The limits and the validation layer are only a minimum. Beyond them:

- Authenticate and narrow exposure. By default everything the adapter offers is exposed and no guard runs, so with no guard anyone who can reach the server can call every exposed operation, bulk updates and deletes (`update.many`, `update.count`, `delete.count`) included. Before you serve untrusted callers, add a guard ([Authentication and guards](/docs/authentication-and-guards)) and hide what they should not reach ([Exposure](/docs/exposure)).
- Remove what callers should not have. Hide fields, make fields write-only, switch off operations: [Exposure](/docs/exposure), [Exposing and hiding fields](/docs/exposing-and-hiding-fields).
- Tighten the client layer. Defaults suit a trusted frontend. For a public API, lower `maxListLimit` and `maxNestingDepth` under `client`.
- Rate-limit, and put a proxy in front. Add a [rate limiter](#rate-limiting). TLS and request timeouts belong to your platform; Aventara's `maxRequestBytes` complements, but does not replace, a proxy's body limit.

## See also

- [Configuration](/docs/configuration#limits)
- [Authentication and guards](/docs/authentication-and-guards)
- [HTTP protocol](/docs/http-protocol#codes)
- [Request IDs and diagnostics](/docs/request-ids-and-diagnostics)
