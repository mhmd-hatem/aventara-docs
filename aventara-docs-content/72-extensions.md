---
title: Extensions
description: The extensions key - Aventara Access, Ward and Realtime in their fixed slots (access, ward, realtime) - the order they run in on every request, how each host starts, flushes and stops them (bind, flush, close), the Next.js shutdown recipe, their diagnostics and the startup refusals.
order: 31
section: guides
---

# Extensions

Aventara's own products plug into the framework through one root key, `extensions` (new in 1.0.0-rc.27). Each product has a fixed slot:

| Slot | Takes | What the framework asks of it |
|---|---|---|
| `access` | an access provider (`AvAccessProvider`), such as Aventara Access, or [one you write](/docs/authentication-and-guards#an-access-provider-sign-in-and-policy-from-one-object) | the policy engine (`policy`), each request's state (`state`), the ClientContract's `access` section (`client`) |
| `ward` | an admission provider (`AvAdmissionProvider`), such as Aventara Ward | a `seed` that runs around every request's state, and an `observer` that may `admit` (refuse or slow a caller before the policy) and `observe` each outcome |
| `realtime` | a realtime provider (`AvRealtimeProvider`), such as Aventara Realtime | an `observer` told every commit (`committed`), and the ClientContract's `realtime` section (`client`) |

```text
import { access } from "./access"; // export const access = createAccess({ … }), from "@aventara/access/auth"
import { createWard } from "@aventara/ward";
import { createRealtime } from "@aventara/realtime";

createFramework({
  ...aventaraConfig,
  adapter,
  extensions: { access, ward: createWard({ … }), realtime: createRealtime({ … }) },
})
```

Every slot is optional and independent, and `extensions: {}` changes nothing. Each product's README has its options.

- **Access.** The value is the instance `createAccess({ betterAuth, policies, … })` returns (`@aventara/access/auth`), usually exported from `src/access.ts`. With Access as a plugin of a Better Auth you build yourself (`@aventara/access/better-auth`), it is `accessOf(auth)`. `createAccessEngine` (`@aventara/access`) is the policy engine alone, not a provider: it goes in `policy: { engine }`, never in the slot. Access 1.0.0-rc.12 is not yet a full slot provider: it has no `bind`, `flush` or `close`, so its slot does nothing when the host starts, flushes or stops, and it has no `cacheIdentityOf`. Its README still shows the root `access` key; put the same value in `extensions.access`.
- **Ward.** `createWard({ … })` from `@aventara/ward`, which needs `@aventara/core` 1.0.0-rc.27.
- **Realtime.** `createRealtime({ … })` from `@aventara/realtime`.

- **Root only and closed.** `extensions` goes on the root configuration, never in `application`, `client` or `agent`. Its keys are exactly `access`, `ward` and `realtime`: there is no other slot and no way to add one.
- **Matched by shape.** The framework imports no product. A slot is anything with the members the framework reads ([Configuration reference](/docs/config-reference#extensions)), read once, when the framework is constructed.
- **`policy` stays a root key**, for an engine you write without a provider. It is refused beside `extensions.access`, which brings its own.
- **The access provider moved.** Before 1.0.0-rc.27 it was the root `access` key, which is now refused: `CONFIG_MOVED_PROPERTY`, "access moved in 1.0.0-rc.27: use extensions.access" ([Upgrading](/docs/upgrading#from-100-rc26-to-100-rc27)). Nothing else about the provider changed, and the ClientContract and its hash stay as they were.

## The order

The slots run in one fixed order. Nothing in the configuration changes it.

| Phase | Order |
|---|---|
| Start (once) | Ward's `bind`, then Access's, then Realtime's, each awaited |
| Each request's state | Ward's `seed(input, next)`; inside it, `next()` runs Access's `state(input)`, else the host's own `state`, else `{}` |
| Admission (each client or agent operation) | the policy's principal, then the Framework Validation Layer, then your `observers`' `admit` in list order, then Ward's `admit`, then the policy, then the guards |
| Each outcome | your `observers`' `observe` in list order, then Ward's `observe` |
| Each commit | your `observers`' `committed` in list order, then Realtime's `committed` |
| Flush | Realtime's `flush`, then Access's, then Ward's |
| Stop | Realtime's `close`, then Access's, then Ward's (the reverse of the start) |

- **Ward runs before Access twice.** At the seed, Ward's `seed` runs before Access's `state`, so a caller Ward refuses costs no session lookup. At admission, Ward's `admit` runs before the policy.
- **Your observers run before the slots'.** A refusal from your own `admit` spares Ward's charge. Keep your `admit` cheap; heavy checks belong in guards, which run after Ward and the policy ([Operation observers](/docs/operation-observers)).
- **Ward only adds to the state.** Its `seed` answers just the keys it adds (`{ ward: … }`); the framework adds them to a copy of the inner state, so the policy and the guards read the inner state's keys unchanged. A `seed` that answers a key the state already has, or does not call `next` exactly once, answers `A3000`. With Ward, keep the state a plain object: the copy does not keep a class instance's private fields.
- **A slot's observer is never also in `observers`.** The same object in both would be asked twice; it is refused at startup.

## Start, flush and stop: `bind`, `flush` and `close`

Each slot may have three lifecycle members. The framework calls them; your code rarely does.

| Member | What it does | Called |
|---|---|---|
| `bind(framework)` | The serve-time start: checks the product's secrets, opens its connections (or defers them to first use), starts its timers. | by the host, before it serves; never by `createFramework`, `aventara-build` or `next build` |
| `flush(framework?)` | Writes out everything the slot has accepted for writing (its queue, writes in flight, pending retries), and returns at once when nothing is pending. | after each request on Next.js; at shutdown on NestJS |
| `close(framework?)` | The stop: ends what `bind` started and writes out what the slot holds. | at shutdown on NestJS; by your own shutdown code |

`flush` and `close` take the framework as an **optional** argument. The framework always passes it; your own code, such as the Next.js shutdown recipe below, may call them without it. A provider written against these types handles `undefined` by flushing or closing everything it holds.

### When the hosts start the slots

- **NestJS** starts them while it builds the application, before it listens, in an application context too (a worker that writes must reach Realtime). A `bind` that fails stops `NestFactory.create`, with the product's error as the cause.
- **Next.js** starts them in `ready()` (call it from `instrumentation.ts`) and on every serving path before it runs: route calls, `avClient` and `avApp` calls, and calls through `@/aventara/universal`. **Nothing starts during `next build`**, and `ready()` does not run there ([Next.js host](/docs/nextjs-host#startup-instrumentationts)). A prerendered page's call that would seed the state through `extensions.access` or `extensions.ward` is refused, with a sentence saying to make the page dynamic.
- **A custom host** (`AvProtocol.bind` used directly) starts nothing; each product starts itself on first use, by its own rule.

A failed start answers each request `A3000` (the product's error is reported, never sent) and is tried again after a delay: 1 s, doubling up to 30 s, with jitter. Calls that arrive inside the delay are answered `A3000` at once. A `bind` that has not settled after 10 s fails the attempt. A slot whose `bind` succeeded stays started; a retry starts only the slots that failed.

### Flushing and stopping

- **NestJS**, with `app.enableShutdownHooks()` (the CLI writes it into `main.ts`): on SIGTERM, before the HTTP server closes, it closes Realtime first (its clients are told to reconnect, so the server can drain), then flushes every slot, within one 10-second limit. After the server closed, it closes Access and Ward. Keep your database's disconnect in `onApplicationShutdown`, as the scaffold's `PrismaService` does, so it is still open for the flush ([NestJS host](/docs/nestjs-host#shutdown)).
- **Next.js** has no shutdown hook. After each request it flushes the slots through Next's `after()`, which `next start` awaits on SIGTERM and Vercel runs under `waitUntil`. An app that serves Realtime streams on `next start` adds one SIGTERM listener: [SIGTERM with Realtime streams](/docs/nextjs-host#sigterm-with-realtime-streams-on-next-start). Make the providers once per process, on `globalThis`, so that listener reaches the providers the framework started: [Extensions: providers once per process](/docs/nextjs-host#extensions-providers-once-per-process).

## Diagnostics

A failure in a slot's lifecycle happens outside any request, so it reaches your `diagnostics` sink as its own kind, `AvExtensionDiagnostic`:

| Member | Value |
|---|---|
| `kind` | `"extension"` |
| `slot` | `"access"`, `"ward"` or `"realtime"` |
| `phase` | `"bind"`, `"flush"`, `"close"`, or `"quiesce"` (a NestJS shutdown that reached its limit with a slot still running) |
| `error` | the failure; for a `bind`, the framework's error naming the slot, with the product's error as its `cause` |
| `code` | `"A3000"` |
| `requestId` | minted for the report |

It names no request, so it has **no `origin`**. A sink that reads `diagnostic.origin` rules this kind out first, and an exhaustive `switch` over `diagnostic.kind` needs a case for it:

```ts
import type { AvDiagnostic } from "@aventara/core";

export function report(diagnostic: AvDiagnostic): void {
  if (diagnostic.kind === "extension") {
    console.error(`Aventara ${diagnostic.code} on extensions.${diagnostic.slot}.${diagnostic.phase}`, diagnostic.error);
    return;
  }
  console.error(`Aventara ${diagnostic.code ?? diagnostic.kind} (${diagnostic.origin}, request ${diagnostic.requestId})`, diagnostic.error);
}
```

It is reported once for each failed start attempt, for each `flush` or `close` that rejects, and when a NestJS shutdown reaches its limit. NestJS's log line names the slot and the phase (`A3000 on extensions.access.flush (request …)`).

## Startup refusals

Every refusal is a configuration diagnostic in the one `AvConstructionError` the framework throws:

| Case | Code | Path |
|---|---|---|
| a root `access` key | `CONFIG_MOVED_PROPERTY` | `access` ("access moved in 1.0.0-rc.27: use extensions.access") |
| a root `ward`, `realtime` or `rt` key | `CONFIG_UNKNOWN_PROPERTY` | `ward`, … ("ward is not a root key: use extensions.ward") |
| `extensions` that is not an object | `CONFIG_INVALID_TYPE` | `extensions` |
| a key other than `access`, `ward` and `realtime` | `CONFIG_UNKNOWN_PROPERTY` | `extensions.<key>` |
| `extensions` in `application`, `client` or `agent` | `CONFIG_UNKNOWN_PROPERTY` | the overlay's `extensions` |
| `policy` beside `extensions.access` | `CONFIG_INVALID_VALUE` | `policy` |
| a slot member of the wrong kind (a `bind`, `flush`, `close`, `seed`, `admit` or `observe` that is not a function) | `CONFIG_INVALID_TYPE` | `extensions.<slot>.…` |
| a commit observer on `ward`, or an `admit` or `observe` on `realtime` | `CONFIG_INVALID_VALUE` | `extensions.<slot>.observer.…` |
| `extensions.realtime.client` that is not plain data, or holds a bad `url` or a live read of a variant other than a `find` | `CONFIG_INVALID_TYPE`, `CONFIG_INVALID_VALUE` | `extensions.realtime.client.…` |
| a slot's observer also listed in `observers` | `CONFIG_INVALID_VALUE` | `observers.<index>` |

The host's own `state` option beside `extensions.access` is refused by the host (NestJS while it builds the application, Next.js when `Aventara()` is called), and is a type error.

## At build time

`aventara-build` and `next build` construct the framework and compile its Contracts, and never start a slot. Whatever a product's factory does when it is called runs at build, so the products build lazily: give them a client that connects on first use (a function that returns the client, or one created in `bind`), never a client that connects where the configuration module creates it. A product's secrets and connections belong to `bind`, so a build needs neither.

## See also

- [Configuration reference](/docs/config-reference#extensions): the `extensions` key and `extensions.access`.
- [Authentication and guards](/docs/authentication-and-guards#an-access-provider-sign-in-and-policy-from-one-object): an access provider.
- [Operation observers](/docs/operation-observers): your own `admit`, `observe` and `committed`.
- [Next.js host](/docs/nextjs-host#extensions-providers-once-per-process) and [NestJS host](/docs/nestjs-host#shutdown).
- [Upgrading](/docs/upgrading#from-100-rc26-to-100-rc27): moving `access` to `extensions.access`.
