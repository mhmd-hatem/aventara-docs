---
title: Who may call your API
description: Keep scripts and other servers off your API where you can, let your own servers in with a secret, and limit how often anyone may call. What Aventara checks for you, what it cannot tell apart, and recipes for NestJS and Next.js.
order: 31
section: guides
---

# Who may call your API

Aventara has no setting that lets browsers in and keeps scripts out. This page shows how an app handles it today, with code for NestJS and Next.js:

- [**Browsers only**](#1-browsers-only): refuse a request that does not come from a page on one of your sites.
- [**Browsers and your own servers**](#2-browsers-and-your-own-servers): let in requests that carry a service secret too.
- [**Open**](#3-open): any caller with valid credentials, which is the default.
- [**Rate limits**](#4-rate-limits): how often any caller may call, whichever of the three you pick.

## What you can and cannot tell apart

Over HTTP, a browser and a script look the same. Headers such as `Origin`, `Sec-Fetch-Site` and `User-Agent` are what a browser sends, but a script can send the same values. Every check on this page makes scripted calls harder, not impossible.

What really protects your data is the same for every caller: what the signed-in user may do. A script that holds a user's session can do exactly what that user can do in the app, and no more. Your [policy](/docs/policies) (or your Aventara Access rules) and your [guards](/docs/authentication-and-guards) decide that, for every request, browser or not. Write them as if anyone may call every route the client layer serves.

| What Aventara does today | Where |
|---|---|
| A request over HTTP is always the client layer (or the agent layer on the MCP endpoint). Nothing the caller sends can choose another layer, so a script gets the client layer's exposure, limits and stages, as a browser does. | `AvProtocol.bind` in `@aventara/core/protocol` |
| The MCP endpoint without `authorization` answers callers on the same machine only. | [MCP](/docs/mcp#authorization) |
| Aventara Access reads a session cookie on a request that may change something only when it comes from a site Access trusts. That blocks cross-site request forgery (another site's page posting with your user's cookie). It does not block scripts: a request with neither `Origin` nor `Sec-Fetch-Site` counts as not a browser and passes the check, and a bearer token never goes through it. | [Access: trusted origins](https://aventara.razor34.dev/access/docs/hosts#trusted-origins-and-wildcards) |
| Requests per caller are not limited on data routes. Access limits its sign-in and sign-up verbs only. | [Rate limiting](/docs/limits-and-safety#rate-limiting) |

## Where your check can run

The check has to run before Aventara answers. Each host has one place for it that every protocol request passes through, and the `state` option sees every request's headers.

| | NestJS | Next.js |
|---|---|---|
| Runs before every protocol route | `app.use(...)` in `main.ts` ([what runs on Aventara routes](/docs/nestjs-host#what-runs-on-aventara-routes)) | a wrapper around `handlers` in the route file, or `src/proxy.ts` |
| Does not run on them | Nest guards, interceptors and pipes; `MiddlewareConsumer` middleware on Express | |
| Sees the headers, to set who the caller is | the `state` option of `AventaraModule` | the `state` option of `Aventara()` |
| Not affected | calls through `framework.application` and `framework.client` in your own code | `avClient` and `avApp` in Server Components and Server Actions (they run in process, not over HTTP) |

With `extensions.access` configured, the host's `state` option is refused (Access's own `state` reads the request), so put the check in `app.use` or the route file.

## 1. Browsers only

A browser marks every `fetch` it sends: `Origin` on a request from another origin and on any `POST`, and `Sec-Fetch-Site` on every request in current browsers. Refuse a request to your API path that has neither, or whose `Origin` is not one of your sites.

1. Require a trusted `Origin`, or, without one, `Sec-Fetch-Site: same-origin`. Refuse when both are missing.
2. Keep user sessions in cookies, not bearer tokens, so a session cannot simply be copied into a script's `Authorization` header. The exception is a browser that sends your app no cookies, such as the Pi Browser on iOS ([A browser that sends no cookies](/docs/nextjs-host#a-browser-that-sends-no-cookies)): there the token comes from your own page, and the `Origin` check still applies.
3. Optionally, put a bot check on sign-in and on writes, such as [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/) or [Vercel BotID](https://vercel.com/docs/botid). Check its token in a guard or in your sign-in handler.

Set `APP_ORIGIN` to the site's public origin (`https://app.example.com`) in production: the fallback `http://localhost:3000` refuses every browser `POST` from the deployed site, because a browser sends `Origin` on every `POST`.

The limit, plainly: a user who signs in can copy what their browser sends, including these headers, and script their own session. The check stops casual scripts and stolen-key reuse from other sites; it does not stop a determined user. That user is still bound by your rules.

**NestJS** (Express), after `app.enableCors(...)` so a preflight from a trusted origin is answered:

```ts
// src/main.ts
import type { NextFunction, Request, Response } from "express";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  // ... app.enableCors(...) as the scaffold writes it

  // Your sites: the app's own origin and the frontends CORS_ORIGINS lists.
  const trusted = new Set([
    process.env.APP_ORIGIN ?? "http://localhost:3000",
    ...(process.env.CORS_ORIGINS ?? "").split(",").filter(Boolean),
  ]);
  app.use("/api", (req: Request, res: Response, next: NextFunction) => {
    // The ClientContract: `avclient generate` fetches it with no Origin.
    if (req.method === "GET" && req.path === "/_contract") return next();
    const origin = req.headers.origin;
    const site = req.headers["sec-fetch-site"];
    const fromBrowser = origin !== undefined ? trusted.has(origin) : site === "same-origin";
    if (fromBrowser) return next();
    res.status(403).json({ data: null, code: "A4001", cause: { message: "This API answers the app's own pages only." } });
  });

  await app.listen(process.env.PORT ?? 3000);
}
```

On Fastify, `app.use` hands the middleware Node's own `req` and `res`, so `res.status(...).json(...)` throws (`TypeError: res.status is not a function`, a 500). Write the refusal with Node's API instead: `res.statusCode = 403; res.setHeader("content-type", "application/json"); res.end(JSON.stringify({ data: null, code: "A4001", cause: { message: "…" } }));`.

**Next.js**: wrap the handlers in the route file. Server Components and Server Actions call `avClient` in process and do not pass through it.

```ts
// src/app/api/[...aventara]/route.ts
import { handlers } from "@/aventara/server";

const trusted = new Set([process.env.APP_ORIGIN ?? "http://localhost:3000"]);

const fromBrowser = (headers: Headers): boolean => {
  const origin = headers.get("origin");
  if (origin !== null) return trusted.has(origin);
  return headers.get("sec-fetch-site") === "same-origin";
};

const browsersOnly =
  (handler: (request: Request) => Promise<Response>) =>
  (request: Request): Promise<Response> =>
    fromBrowser(request.headers) || (request.method === "GET" && new URL(request.url).pathname === "/api/_contract")
      ? handler(request)
      : Promise.resolve(
          Response.json(
            { data: null, code: "A4001", cause: { message: "This API answers the app's own pages only." } },
            { status: 403 },
          ),
        );

export const GET = browsersOnly(handlers.GET);
export const POST = browsersOnly(handlers.POST);
export const PUT = browsersOnly(handlers.PUT);
export const PATCH = browsersOnly(handlers.PATCH);
export const DELETE = browsersOnly(handlers.DELETE);
```

A server-rendered frontend that calls the API from its own server (a separate app's Server Components calling your NestJS API, for example) sends no `Origin` either, so it is refused too. Treat it as one of your servers (recipe 2).

`avclient init` and `avclient generate` fetch `GET <api>/_contract` with no `Origin`, so both recipes let that one route through. It is the contract any browser on your site can already read.

## 2. Browsers and your own servers

Let in the browser requests of recipe 1, and requests that carry a secret only your servers know.

- Keep the secret in each server's environment, never in a `NEXT_PUBLIC_` variable or anything the browser bundle can read.
- Compare it in constant time (`timingSafeEqual`).
- Rotate it: accept the old and the new value while you roll the new one out, then drop the old one.
- Give the service its own principal, and grant it only what it needs. Without Access, set it in `state` and let your policy's `principal` return it. With Access, create a user for the service, grant that user in your rules, and have the service call with a bearer token for it (a JWT from `GET /api/auth/token`, or an API key), as [Access: hosts](https://aventara.razor34.dev/access/docs/hosts#instead-of-turning-the-csrf-check-off) describes for "another server calling this one". The secret then only says the request comes from your servers; the bearer says who it is.

**NestJS**: the same `app.use` as recipe 1, letting in the secret too and marking the request, and, without Access, the service principal in `state`:

```ts
// src/main.ts
import { timingSafeEqual } from "node:crypto";
import type { NextFunction, Request, Response } from "express";

// SERVICE_KEYS: the current secret, and the previous one while you rotate ("new,old").
const serviceKeys = (process.env.SERVICE_KEYS ?? "").split(",").filter(Boolean).map((key) => Buffer.from(key));
const isServiceKey = (sent: string | string[] | undefined): boolean => {
  if (typeof sent !== "string") return false;
  const given = Buffer.from(sent);
  return serviceKeys.some((key) => key.length === given.length && timingSafeEqual(key, given));
};

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  // ... app.enableCors(...) as the scaffold writes it
  const trusted = new Set([
    process.env.APP_ORIGIN ?? "http://localhost:3000",
    ...(process.env.CORS_ORIGINS ?? "").split(",").filter(Boolean),
  ]);
  app.use("/api", (req: Request, res: Response, next: NextFunction) => {
    // The ClientContract: `avclient generate` fetches it with no Origin.
    if (req.method === "GET" && req.path === "/_contract") return next();
    if (isServiceKey(req.headers["x-service-key"])) {
      (req as Request & { service?: string }).service = "billing";   // read by `state` below
      return next();
    }
    const origin = req.headers.origin;
    const fromBrowser = origin !== undefined ? trusted.has(origin) : req.headers["sec-fetch-site"] === "same-origin";
    if (fromBrowser) return next();
    res.status(403).json({ data: null, code: "A4001", cause: { message: "This API answers the app's own pages and services only." } });
  });
  await app.listen(process.env.PORT ?? 3000);
}
```

```ts
// src/app.module.ts, without Access: the service is its own principal
import { Module } from "@nestjs/common";
import { AventaraModule } from "@aventara/nest";
import { createPrismaAdapter } from "@aventara/prisma7-adapter";
import type { Request } from "express";
import adapter from "./aventara.adapter.js";
import { aventaraConfig } from "./aventara.config.js";
import { PrismaModule, PrismaService } from "./prisma.service.js";

declare module "@aventara/core" {
  interface AvState {
    service?: string;
  }
}

@Module({
  imports: [
    PrismaModule,
    AventaraModule.forRootAsync({
      imports: [PrismaModule],
      inject: [PrismaService],
      // The scaffold's useFactory, with `state` returned beside `config`.
      useFactory: async (prisma: PrismaService) => ({
        config: { ...aventaraConfig, adapter: await createPrismaAdapter({ ...adapter, client: prisma }) },
        state: (req: Request & { service?: string }) => ({ service: req.service }),
      }),
    }),
  ],
})
export class AppModule {}
```

Have your policy's `principal` return the service when it is set ([Request state](/docs/nestjs-host#request-state-what-your-middleware-found) shows the same for a user).
**Next.js**: in the route file of recipe 1, let the secret in beside the browser check:

```ts
// src/app/api/[...aventara]/route.ts
import { timingSafeEqual } from "node:crypto";
import { handlers } from "@/aventara/server";

const trusted = new Set([process.env.APP_ORIGIN ?? "http://localhost:3000"]);
const serviceKeys = (process.env.SERVICE_KEYS ?? "").split(",").filter(Boolean).map((key) => Buffer.from(key));

const isServiceKey = (sent: string | null): boolean => {
  if (sent === null) return false;
  const given = Buffer.from(sent);
  return serviceKeys.some((key) => key.length === given.length && timingSafeEqual(key, given));
};

const allowed = (headers: Headers): boolean => {
  if (isServiceKey(headers.get("x-service-key"))) return true;
  const origin = headers.get("origin");
  return origin !== null ? trusted.has(origin) : headers.get("sec-fetch-site") === "same-origin";
};

const browsersAndServices =
  (handler: (request: Request) => Promise<Response>) =>
  (request: Request): Promise<Response> =>
    allowed(request.headers) || (request.method === "GET" && new URL(request.url).pathname === "/api/_contract")
      ? handler(request)
      : Promise.resolve(
          Response.json(
            { data: null, code: "A4001", cause: { message: "This API answers the app's own pages and services only." } },
            { status: 403 },
          ),
        );

export const GET = browsersAndServices(handlers.GET);
export const POST = browsersAndServices(handlers.POST);
export const PUT = browsersAndServices(handlers.PUT);
export const PATCH = browsersAndServices(handlers.PATCH);
export const DELETE = browsersAndServices(handlers.DELETE);
```

Without Access, set the service principal in `Aventara({ state })` the same way: read `x-service-key` from `headers` and return `{ service: "billing" }` beside the user.

## 3. Open

The default: any caller with valid credentials may call every route the client layer serves, from a browser, a script or another server. This is right for a public API, or an app whose users may automate their own accounts.

What still protects you:

- **Your rules.** A caller does what its user may do, and nothing else ([Policies](/docs/policies), [Authentication and guards](/docs/authentication-and-guards)).
- **Exposure.** A script sees the client layer's contract only: what you hid there is not reachable ([Exposure](/docs/exposure)).
- **Limits.** Every request is bounded in rows, size, depth and filter size ([Limits and safety](/docs/limits-and-safety)).
- **Cross-site request forgery.** With Access, another site's page cannot use your user's cookie to change data.

Add rate limits (below) in every case.

## 4. Rate limits

Aventara does not count requests. Limit them per IP address and per signed-in user, at one of these places:

| Where | How |
|---|---|
| A proxy or edge in front of the app | Your CDN's or gateway's rate-limiting rules (Cloudflare, Vercel Firewall, nginx `limit_req`, an API gateway). Nothing in the app changes, and it works for serverless deployments. |
| NestJS, `app.use` | `express-rate-limit`, as [Rate limiting](/docs/limits-and-safety#rate-limiting) shows. Its default key is the IP address; a second limiter keyed on the user covers a user who spreads calls across addresses. |
| Next.js, the route file wrapper | A counter in a shared store (Redis, your database), checked before `handler(request)`. Keep it out of memory: serverless functions do not share it. Answer `Response.json({ data: null, code: "A2015", cause: { message: "Too many requests." } }, { status: 429 })` so the client throws `AvConflictError` with code `A2015`. |
| An [operation observer](/docs/operation-observers) | `admit` sees each client or agent operation after its principal is derived, before the policy and guards, and can refuse it with `A2015` and a `Retry-After`. It runs on NestJS and Next.js alike and counts per operation (each `/_all` entry and plan step), not per HTTP request. Keep the counter in a shared store when you run several instances. |

A per-user limiter on NestJS, after the middleware that finds the user:

```ts
// src/main.ts
import type { Request } from "express";
import { rateLimit } from "express-rate-limit";

type WithUser = Request & { user?: { id: string } };

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  // ... your auth middleware, which sets req.user
  // An Aventara envelope, so the client throws AvConflictError A2015 instead of AvTransportError.
  const tooMany = { data: null, code: "A2015", cause: { message: "Too many requests; try again later." } };
  app.use(rateLimit({ windowMs: 60_000, limit: 300, message: tooMany }));   // per IP address
  app.use(
    "/api",
    rateLimit({
      windowMs: 60_000,
      limit: 120,                                         // per signed-in user
      message: tooMany,
      skip: (req) => (req as WithUser).user === undefined,
      keyGenerator: (req) => (req as WithUser).user?.id ?? "anonymous",
    }),
  );
  await app.listen(process.env.PORT ?? 3000);
}
```

Behind a proxy, set Express's `trust proxy` so the limiter sees the client's address, not the proxy's.

## See also

- [Limits and safety](/docs/limits-and-safety)
- [Authentication and guards](/docs/authentication-and-guards)
- [Policies](/docs/policies)
- [NestJS host](/docs/nestjs-host#what-runs-on-aventara-routes)
- [Next.js host](/docs/nextjs-host#request-state)
- [MCP](/docs/mcp#authorization)
