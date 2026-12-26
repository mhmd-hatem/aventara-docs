---
title: Operation observers
description: Watch every operation with the observers option - admit to refuse or slow a caller before the policy and guards run (rate limits, A2015 with Retry-After), observe for every outcome, committed for what changed after a commit - and what each is told.
order: 31
section: guides
---

# Operation observers

An operation observer is told about operations as they run. Use one for a rate limiter, an audit of every outcome, or to learn what changed after a commit. Set them in the root configuration's `observers`, a list; each observer has any of three members:

| Member | When | Can it change the answer? |
|---|---|---|
| `admit(facts)` | Before each client or agent operation, after its arguments are validated and its principal derived, before the policy and every guard. Awaited. | It may refuse. It cannot admit anything: the policy and the guards still run after it. |
| `observe(outcome)` | After each operation's answer is fixed, from every origin, refusals included. Not awaited. | No. What it throws is ignored. |
| `committed(event)` | After each committed unit's COMMIT, never on a rollback. Not awaited. | No. What it throws is ignored. |

Without `observers`, nothing changes and nothing is spent on them. `observers` is root only.

## Setup

```ts
// src/rate-limit.observer.ts
import type { AvOperationObserver } from "@aventara/core";

const WINDOW_SECONDS = 60;
const LIMIT = 100;
const windows = new Map<string, { count: number; resetAt: number }>();

export const rateLimit: AvOperationObserver = {
  admit(facts) {
    const key = facts.transport?.headers["x-forwarded-for"] ?? "local";
    const now = Date.now();
    const current = windows.get(key);
    const slot = current && current.resetAt > now ? current : { count: 0, resetAt: now + WINDOW_SECONDS * 1000 };
    slot.count += 1;
    windows.set(key, slot);
    return slot.count > LIMIT
      ? { refuse: "A2015", retryAfter: Math.ceil((slot.resetAt - now) / 1000) }
      : undefined;
  },
  observe(outcome) {
    if (outcome.phase !== "success") {
      console.info("refused", outcome.code, outcome.operation?.resource, outcome.requestId);
    }
  },
};
```

Then add it to the configuration: `observers: [rateLimit]`. This counter lives in one process's memory: with several instances, keep it in a shared store. `x-forwarded-for` is what the client sent, unless a proxy you trust sets it.

## `admit`

`admit` is awaited once for each client or agent operation:

- a single operation (an operation route, an MCP tool call, an in-process client call);
- each entry of a `POST /_all`;
- each step of a transaction plan, before its transaction opens;
- a `POST /_access/can` request.

Application calls (`framework.application`, `framework.appTx`) and calls a stage makes through its `ctx` are not admitted. They are still observed.

It answers nothing to go on, or a refusal:

| Verdict | Answer |
|---|---|
| `{ refuse: "A2015", retryAfter?, headers?, details? }` | `429` too many requests. `retryAfter` is the number of seconds to wait. |
| `{ refuse: "A4000", details? }` | `401`, as a guard's refusal. |
| `{ refuse: "A4001", details? }` | `403`, as a guard's refusal. |

The first refusal wins, and the observers after it are not asked. An `admit` that throws or rejects, or answers something that is not a verdict, answers `A3000` and reports the error to [`diagnostics`](/docs/config-reference#diagnostics). `details` is sent as a stage's `details` are: plain JSON, at most 1,000 characters and 16 levels, or dropped whole. `admit` may also delay, since it is awaited.

### `A2015` over HTTP

An `A2015` answer over HTTP carries `Retry-After` (from `retryAfter`) and the `RateLimit`, `RateLimit-Policy` and `RateLimit-Partition` fields (from `headers`, typed `AvRateLimitHeaders`), when the refusal gives them. Only these names are sent, and only on an `A2015` refusal. A value that is not one line of visible ASCII, or is longer than 1,024 characters, is dropped.

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 42

{"data":null,"code":"A2015","cause":{"message":"Too many requests."}}
```

A `POST /_all` entry carries none of them: the answer is `200`, and the refusal is in the entry's envelope. Through MCP, the agent gets the wait as a second line of the tool error. A `state` function that rejects with status `429` and gives its own `retryAfter` and `headers` is answered the same way.

### What `admit` is told

`facts` (`AvAdmitFacts`):

| Field | What it holds |
|---|---|
| `origin` | `"client"` or `"agent"`. |
| `requestId` | The request's id. With `within`, it names one operation. |
| `within` | Where the operation runs (`AvWithin`): `{ kind: "single" }`, `{ kind: "entry", key }` (an `/_all` entry), `{ kind: "step", index }` (a plan step), `{ kind: "can", questions }`, `{ kind: "live", subscription }`, or `{ kind: "ctx" }`. |
| `operation` | `{ resource, family, variant }`. Absent for `can`. |
| `principal` | The principal the policy checks the request as; `undefined` without a policy. |
| `state` | A snapshot of the request's `ctx.$state`. |
| `transport` | The request's method and its safe headers, when it came over a transport. |
| `shape.limit` | A `find.many`'s `limit` as admitted: the one it asked for, or the layer's `maxListLimit` when it asked for none. A pipe may still change it later. |
| `shape.target` | The identifier a `unique` variant's `where` names, in wire forms (a `bigint` or a date as a string). Absent when the `where` does not name the whole primary identifier. |
| `shape.fields` | `{ read, write, filter }`: the fields the operation touches, as sorted dotted paths relative to the Resource (`email`, `posts.title`). |

`shape.fields` describes the request as sent, before your pipes run, and lists only fields the caller's layer can see:

- `read`: the fields read to build the answer: the `select` or `include` sent, or the default selection; computed fields with the fields they are computed from; the fields of included relations. Empty for a count.
- `write`: what a create, update or upsert sets, a nested write's fields as paths, and a relation it links, unlinks or sets (`author`).
- `filter`: what its `where`, `orderBy` and `cursor` name, those of a nested read, and every nested write's `where` or selector.

Use it to budget sensitive fields, such as how many users' email addresses one caller may read per hour.

### Headers

`transport.headers` holds only headers known to be safe, whatever their case, over HTTP and MCP alike: `user-agent`, `x-forwarded-for`, `forwarded`, `x-real-ip`, `origin`, `referer`, `content-type`, `content-length`, `accept`, `accept-language`, `aventara-request-id`, `aventara-protocol-version`, `aventara-contract-hash`, `host`, `x-forwarded-host`, `x-forwarded-proto` and `ward-challenge`. No other header reaches an observer: not a Bearer token, a session cookie, an API key or a proxy's identity header. The transport holds only the method and these headers, whatever else a custom transport passes.

To tell observers another header, name it in the root option `observerHeaders`:

```ts
observerHeaders: ["x-tenant"],
```

Names match whatever their case. A header you name is passed exactly as the client sent it, so name only headers you are content for observers to read. `authorization`, `cookie`, `cookie2`, `proxy-authorization` and `set-cookie` can never be named, and neither can `__proto__`, `constructor` or `prototype`: the Framework refuses to start with one of them. Your guards, the access provider and the MCP endpoint's token check still read every header.

Two of the safe headers need care. `referer` is a URL, so any secret your app puts in its URLs reaches observers. `forwarded` and the `x-forwarded-*` headers are whatever the client sent, unless a proxy you trust sets them.

This covers headers only. The principal and the `ctx.$state` snapshot are told as they are. If your `state` or your principal holds a credential (an OAuth access token on a signed-in user, MCP token claims, a session marker), observers see it: keep credentials out of them, or accept that.

## `observe`

`observe(outcome)` is told the outcome of every operation, from every origin, refusals included (`AvOperationOutcome`):

| Field | What it holds |
|---|---|
| `origin`, `requestId`, `within`, `operation`, `principal` | As for `admit`; `principal` is `undefined` when the policy does not check the call. |
| `code` | The code the operation answered. |
| `phase` | How far it got: `"validation"`, `"observer"` (an `admit` refused it), `"policy"` (the policy, or deriving the principal), `"stages"` (answered before its adapter call), `"adapter"` (a failure once the adapter call was made), or `"success"`. |
| `rows` | On success: a list's length, a count's number, `1` or `0` for one row; for `can`, how many questions were answered. |
| `target` | As `shape.target`. |
| `durationMs` | Milliseconds from the operation's start to its answer. |

## `committed`

`committed(event)` is told what each committed unit changed, after its COMMIT and never on a rollback, in commit order within a request (`AvCommitEvent`):

| Field | What it holds |
|---|---|
| `requestId`, `origin`, `principal` | The writer. |
| `unit` | `"operation"`: a write outside any transaction, told when it is written, even if the request then fails. `"transaction"`: a transaction the Framework opened (a plan, a forced or policy-checked write), told once it commits. `"context-transaction"`: a `ctx.$transaction`. |
| `uncertain` | `true` when the outcome is unknown: the COMMIT's result is unknown, or a write outside a transaction failed with an error the adapter did not classify (it may have written). Treat every change then as a change to the whole Resource. |
| `changes` | What changed (`AvCommittedChange`), below. |

Each change is one of:

- `{ kind: "rows", resource, family, variant, ids, previousIds?, fields? }`: a single-row write, its row named by its primary identifier (a `bigint` or a date as a string). An update that sets the row's own identifier also names the old one in `previousIds`.
- `{ kind: "resource", resource, family, reason, fields? }`: rows of the Resource changed, with the reason: `"bulk"` (a `many` or `count` write), `"nested"`, `"cascade"` (a delete's referential actions) or `"unidentified"` (a single-row write whose row cannot be named).
- `{ kind: "unknown", reason: "sql" }`: a SQL statement, which names no Resource.

`fields` names the fields the write set, for routing only; it carries no value. Delivery is in this process and at most once. Declaring `committed` adds the written row's identifier to a single-row write's read; it adds no query.

## What observers are given

Everything an observer is told is frozen data. The principal, the state and the transport are deep-frozen snapshots that share nothing with the request's own objects: own data properties only, no functions, getters or prototypes, `Map` and `Set` as read-only collections, dates and binary data copied on each read. Every observer is told the same snapshot, and no observer can change what the policy, a guard or another observer sees.

## Live re-runs

Server code that re-runs a live subscription's read can mark it with the execution option `live: { subscription }`, on `framework.client`, `framework.serverClient` and `framework.application` calls, and on `handleOperation`'s options. Observers then see `within: { kind: "live", subscription }`. Only server code can set it; nothing in a request can.

## See also

- [Limits and safety](/docs/limits-and-safety#rate-limiting): rate limits in front of the server.
- [Who may call your API](/docs/who-may-call-your-api#4-rate-limits): where each kind of limit belongs.
- [Configuration reference](/docs/config-reference#observers): the `observers` and `observerHeaders` keys.
- [Policies](/docs/policies): what runs after `admit`.
