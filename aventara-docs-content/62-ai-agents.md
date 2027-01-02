---
title: Working with AI agents
description: How Aventara keeps an AI coding agent on track - the agent skill and AGENTS.md section the CLI writes (shown in full, to copy), precise types, an error catalog with a docs link per code, one way per task, the generated client, and a local MCP endpoint for your coding agent.
order: 1
section: ai
---

# Working with AI agents

An AI coding agent does well on a codebase where each task has one right place, mistakes fail loudly at the exact spot, and every error says what to do. Aventara is built that way, and it hands your agent the rules in a form it reads.

- **A skill for your agent.** `aventara new` and `aventara init` write an agent skill into your project, and a short section of `AGENTS.md` that points agents to it. Both are shown in full below, so you can also copy them by hand.
- **Types as the guardrail.** A wrong configuration key or call is a type error at that key, not a runtime surprise.
- **Errors an agent can act on.** Every code has a cause, a fix and a docs link, in code, in a file and on [Error codes](/docs/error-codes).
- **One way per task.** [Which stage do I use?](/docs/which-stage) maps each task to the one stage that fits.
- **A generated client that cannot drift.** The frontend client is generated from the server's contract, and a stale one is refused.

## The skill aventara writes

`aventara new` and `aventara init` write these files, for the Aventara version they install:

```text
AGENTS.md
.claude/skills/aventara/
  .aventara-skill.json
  SKILL.md
  reference/avz.md
  reference/client-setup.md
  reference/client.md
  reference/config.md
  reference/errors.md
  reference/recipes.md
  reference/stages.md
```

- `SKILL.md` follows the Agent Skills format: a `name`, a `description` whose words tell the agent when to load it, and the rules. Claude Code reads skills from `.claude/skills/`; other agents find it through `AGENTS.md`.
- `reference/config.md`, `reference/stages.md`, `reference/recipes.md`, `reference/avz.md`, `reference/client.md` and `reference/client-setup.md` are the detail the rules point to. Every code block in them is compiled against the release before it ships.
- `reference/errors.md` is `ERRORS.md` from the installed `@aventara/core`: every code with its cause and fix, generated from the same catalog as [Error codes](/docs/error-codes).
- `.aventara-skill.json` records what was written (a hash per file), so a refresh can tell which files you changed.
- The commands in the skill follow the project's package manager: `npm run aventara:prepare` and `npx tsc` with npm, `pnpm run aventara:prepare` and `pnpm exec tsc` with pnpm (shown below in npm's form). `aventara new` and `aventara init` use the one they install with; `aventara skill` takes it from the nearest lockfile, up to the repository's root, so an app inside a pnpm workspace gets pnpm's forms. With no npm or pnpm lockfile it follows the package manager that ran it (`pnpm dlx` gives pnpm's forms, anything else npm's).

To refresh them after upgrading, run `aventara skill` in the project, with the CLI at your `@aventara/core` version:

```bash
npx @aventara/cli@1.0.0-rc.26 skill
```

It reads the installed `@aventara/core`'s version and `ERRORS.md` (it runs none of your packages), then:

- rewrites the skill's files it wrote before;
- keeps a skill file you changed, and says so; `aventara skill --force` replaces it;
- adds the Aventara section to `AGENTS.md`, or replaces only the text between its markers. The rest of `AGENTS.md` is yours and is never touched, and no second section is added. It never writes `CLAUDE.md`.

## The AGENTS.md section

Appended to your `AGENTS.md`, or written as a new one:

```markdown
<!-- aventara:start -->
## Aventara

This project's API is built with Aventara (https://aventara.razor34.dev/framework). Before changing `src/aventara.config.ts`, `src/resources/` or `prisma/schema.prisma`, read `.claude/skills/aventara/SKILL.md` and follow its rules.
Every error code (`A2004`, `V1000`, `COMPILER_…`) is explained in `.claude/skills/aventara/reference/errors.md`.
Refresh these files after upgrading Aventara: `npx @aventara/cli@<your @aventara/core version> skill`.
<!-- aventara:end -->
```

## SKILL.md

````markdown
---
name: aventara
description: Build and change this project's Aventara API (NestJS or Next.js, Prisma, @aventara/core). Use when editing src/aventara.config.ts, src/aventara/config.ts, src/resources/*.resource.ts or prisma/schema.prisma; when exposing or hiding Resources, fields or operations (exposed, exemptions); when adding guards, pipes, field validators (AvZ), computed fields (compute.create/update/read), hooks, interceptors, filters, transactions, forceTransaction, an outbox, ctx.$state or the agent layer; when caching reads (cache stage, avCache) or loading several calls at once (avClient.all, POST /_all, avLazy, grouping, limits.maxAll); and when an Aventara code appears (A2004, V1000, CONFIG_*, COMPILER_*, AvConstructionError, AvValidationError).
---

# Aventara

Aventara turns the Prisma schema into a typed API: every model is a Resource with standard operations (`find`, `create`, `update`, `delete`, `upsert`), served at `api` (`/api`) and called from the generated frontend client. You configure the models' operations; you do not wrap them in controllers. Logic that is not one of those operations (a health check, a report, a webhook) goes in your own Nest controller or service, which calls `framework.application` and sits behind Nest guards. Written for `@aventara/core` 1.0.0-rc.26.

There is one way to do each task. Follow these rules; the reference files hold the detail:

- `reference/config.md`: the configuration tree, where every key goes, exposure, limits.
- `reference/stages.md`: which stage fits a task, the order stages run in, the rules.
- `reference/recipes.md`: complete, type-checked examples for the common tasks.
- `reference/client.md`: calling the API from frontend and server code: what a call returns, which error class each code throws (`error.cause.issues`), transactions with `$ref`, several calls in one request (`avClient.all`, `POST /_all`), hooks (`onCall`, `onSuccess`, `onError`), aborting, `avLazy`, `grouping: false`, cached reads. A separate frontend gets its own skill, `.claude/skills/aventara-client/`, from `avclient init` (refresh it with `avclient skill`): a `SKILL.md` that holds `reference/client.md`'s content, and `reference/client-setup.md`.
- `reference/client-setup.md`: a separate frontend's `framework.client.ts`, regenerating its client, and the stale-client error (`A2005`).
- `reference/avz.md`: every `AvZ` check and Json shape builder.
- `reference/errors.md`: every code (`A…`, `V…`, `CONFIG_…`, `COMPILER_…`) with its cause and fix.

For anything these files do not cover, read the docs, which are Markdown for agents: `https://aventara.razor34.dev/framework/llms.txt` lists every page, `https://aventara.razor34.dev/framework/markdown/<slug>` is one page; Aventara Access has the same under `/access/` instead of `/framework/`. Read the page before guessing.

If `@aventara/access` is installed, write its own skill with `npx avaccess skill` (into `.claude/skills/aventara-access/`) and follow it for policies and the `extensions.access` key.

## Where things are

| File | What it is |
|---|---|
| `prisma/schema.prisma` | The data model. Every model is a Resource, named exactly as the model. |
| `src/aventara.config.ts` | `aventaraConfig`: the configuration, a plain value `as const`, without `adapter`. Keep the `as const`. |
| `src/aventara.adapter.ts` | The adapter's description, `describePrismaAdapter({ discovery, provider, driver })`. |
| `src/resources/<name>.resource.ts` | One Resource's configuration, an exported `defineResource(...)`. `aventara:prepare` gathers every one into `aventaraResources`: no spread to write, no config edit. |
| `src/generated/aventara/` | Generated by `aventara:prepare`: `discovery.artifact.ts` (with its types, `discovery.artifact.types.ts`) and, beside it, `resources.generated.ts`, `computed-fields.generated.ts`, `config-facts.generated.ts` (with `config-facts.types.generated.ts`) and `contracts.generated.ts`. When Prisma's client output is `src/generated` itself, these files live in `src/aventara/` instead (the `--out` of `aventara-prisma7-generate` in the `aventara:prepare` script, and where `src/aventara.config.ts` imports `aventaraResources` from). Never edit them. |
| Prisma's client output | Generated by `aventara:prepare` (`prisma generate`), at your schema generator's `output`. Never edit it. |
| `src/app.module.ts` | `AventaraModule.forRootAsync(...)` builds the framework from `aventaraConfig` and the adapter (the description plus the Prisma client). |

In a Nest application context (`NestFactory.createApplicationContext`: a script, CLI, worker or microservice) there is no HTTP platform: `AventaraModule` still provides the Framework (`AVENTARA_FRAMEWORK`), mounts no routes and logs one line saying so. That line is expected, not an error.

### In a Next.js project

A Next.js app (`@aventara/next`, App Router under `src/app/`) keeps everything Aventara in one folder, `src/aventara/`. Everything else on this page applies; read these paths for the NestJS ones above.

| File | What it is |
|---|---|
| `src/aventara/config.ts` | `aventaraConfig`, as `src/aventara.config.ts` above. Its `api` (`/api`) is the folder of the route file. |
| `src/aventara/adapter.ts` | The adapter's description, as `src/aventara.adapter.ts` above. |
| `src/aventara/server.ts` | `Aventara({ ...aventaraConfig, adapter, prebuilt, state })`, exporting `handlers`, `avClient`, `avApp` and `ready`. Import it as `@/aventara/server`, in server code only. It replaces `app.module.ts`: `state` seeds `ctx.$state` from each request's headers (`reference/recipes.md`, The signed-in user). |
| `src/aventara/client.ts`, `src/aventara/universal.ts`, `src/aventara/generated/` | Generated by `aventara:prepare` (`aventara-build --client`): the browser client (`@/aventara/client`), the universal entry and the generated modules. Never edit them; they are in `.gitignore`. |
| `src/app/api/[...aventara]/route.ts` | Exports every method of `handlers`: the client layer over HTTP at `api`, which the browser client calls and anyone who reaches the app can call too. The client layer's guards and the policy run there; a check written only in a Server Action does not (`reference/recipes.md`, Checks that hold on every call). Keep it while browser code calls `@/aventara/client`, `@/aventara/universal` or `$access`. |
| `src/instrumentation.ts` | Awaits `ready()` on the Node.js runtime, so a bad configuration stops `next start`. |
| `src/prisma.ts` | `prisma()`, the app's one Prisma client, made on first use. |
| `next.config.ts` | Keeps `serverExternalPackages: ["@aventara/core", "@aventara/prisma7-adapter"]`: Node.js loads them once per server process, so every route and page shares one core, one Framework and one Prisma client. Keep the line. |

Server Components and Server Actions call `avClient.<Resource>.<family>.<variant>(args)` (checked as the caller) or `avApp` (trusted code); Client Components call the generated `avClient` from `@/aventara/client` (a named export: `import { avClient } from "@/aventara/client"`). `avClient` runs the same client layer the route serves, so a rule that must hold goes in that layer (a guard, the policy), never only in the Server Action that calls it. A browser that sends the app no cookies (the Pi Browser on iOS) makes Server Components and Server Actions see an anonymous caller: load signed-in data in the browser, with the token in `onCall` (`reference/recipes.md`, A browser that sends no cookies). A script (a seed, a backfill) cannot import `@/aventara/server`: `reference/recipes.md`, Server code. There is no separate frontend to regenerate: `aventara:prepare` writes the browser client too, and `next build` runs it first. An `mcp` endpoint on Next.js needs `authorization`.

Data a Server Component prefetches for a Client Component goes through TanStack Query, with the query written once over `@/aventara/universal` (it runs on both sides): the server dehydrates it with `avDehydrate` from `@aventara/next`, the browser revives it with `avHydrate` from `@/aventara/client` (`Date`, `bigint`, `Uint8Array` and `AvDecimal`, which React cannot pass as they are), and the Client Component reads it through the same query, which is where its type comes from. To hand data as props instead (an SWR `fallback`), type the prop `AvDehydrated<T>` (from `@/aventara/client`): `avDehydrate(data)` is an `AvDehydrated<typeof data>`, and `avHydrate(prop)` is the `T` again, so no cast is written; a plain object is refused where an `AvDehydrated<T>` is expected. Pass `avHydrate(fallback)` to SWR, never `fallback` itself: SWR's `fallback` is typed `any`, so the compiler cannot catch it. Read the data you dehydrate through `@/aventara/universal`, not `@/aventara/server`: the server entry types a decimal as core's `AvDecimal`, but `avHydrate` revives it as the browser client's. Both patterns: `reference/recipes.md`, Prefetched data in a Client Component. Transactions on the server: `avClient.tx` with `avClient.transaction([...])` (the client layer), or `avApp.appTx` with `avApp.transaction([...])` (the application layer). They need the built Framework, which `instrumentation.ts`'s `await ready()` gives; elsewhere, `await ready()` first.

A call reads the database, so Next.js runs it at request time (Cache Components is on: `cacheComponents: true`). Give a page that calls `avClient` or `avApp` one of: the calling component inside `<Suspense fallback={…}>` (or a `loading.tsx`), `"use cache"` on a function that makes the call (the result is shared by every visitor, and Next refuses request data there: with `state` or `extensions.access` configured, pass the call's own `state` beside the principal, `avClient.Post.find.many(args, { as: null, state: {} })` for the anonymous view; a call that passes `state` reads no request), or `export const instant = false` to render the whole page at request time. Without one, `next build` fails naming these three: add one (no `connection()` is needed). A call that passes `state` skips the host's and Access's state seeding: its stages see only that `state` (no `ctx.$state.me` or user, no session or device marks, no `ctx.$state.mcp`), so a stage that needs the user is handed it (`{ as: me, state: { user: me } }`). Always pass `state` together with `as`.

## Scope and responsibilities

What each Aventara package owns:

| Package | Owns |
|---|---|
| `@aventara/core` | The API itself: Resources and their operations, exposure, validation, pipelines (guards, pipes, hooks, compute), transactions, and the Contracts. |
| `@aventara/prisma7-adapter` | Reading the Prisma schema and running the operations against the database (`prisma/schema.prisma` stays Prisma's file). |
| `@aventara/nest`, `@aventara/next` | Serving the API from the NestJS or Next.js app: its routes under `api`. Nothing else in the app. |
| `@aventara/client` | The typed client `avclient generate` writes for a separate frontend. |
| `@aventara/build`, `@aventara/cli` | `aventara-build` (the `aventara:prepare` step) and the `aventara` command that sets projects up. |
| `@aventara/mcp` | The MCP server for agents, when configured. |

Aventara Access (`@aventara/access`) is its own package for policies and has its own skill.

Everything else is plain application code and needs no special permission to write: your own controllers, services, modules, routes, pages, components, jobs, scripts, utilities, tests, styling, and business logic that is not an operation of a Resource. Write it as you would in any NestJS or Next.js project. A hook, guard or compute stage is plain TypeScript too; what Aventara decides is when it runs.

Rule of thumb: if the task is about what the data API exposes, how an operation validates, guards, computes or runs, or how the client calls it, it is Aventara's: use the configuration and the stages in this skill, and never replace them with a hand-written endpoint. Otherwise it is app code. Files marked as generated (`src/generated/aventara/`, `AvClient.ts`) are outputs: change their source and regenerate, never edit them.

## Rules

1. **Change the schema, then prepare.** After editing `prisma/schema.prisma` run your migration (`npx prisma migrate dev` or `npx prisma db push`), then `npm run aventara:prepare`. Run `aventara:prepare` again after adding or removing a Resource file, and after adding, moving or removing a `compute` stage; the server warns `generated types are stale` (`AVENTARA_STALE_GENERATED_TYPES`) until you do. Restart the server and regenerate the frontend client (`npm run avclient:generate` in the frontend) whenever the client contract changed: the schema, exposure, field validators, limits, operations, the client layer's `transactionsStyle`, a Json field's `AvZ` shape, a `cache` stage, or which fields compute fills.
2. **Configure, never wrap.** Do not write a Nest controller, service or REST route for a model. Every model already has its operations; shape them with `exposed`/`exemptions` and pipelines. Server code calls `framework.application.<Resource>.<family>.<variant>(args)`.
3. **Expose with exemptions.** `exposed: true` (the root's default; an overlay that lists `exemptions` must say it) exposes everything the adapter offers and `exemptions` lists what to hide; `exposed: false` exposes nothing and `exemptions` lists what to expose. Hide at the root what no caller may reach; hide in `client` what only your server code may reach. An overlay (`application`, `client`, `agent`) only narrows the root's view: to expose something in one overlay only, expose it at the root and hide it in the other.
4. **Pick the stage from the table below.** Each task has one stage. Do not authorize in an interceptor, transform in a guard, or write other rows from a compute stage.
5. **Never cast types away.** No `as`, no `!`, no `any`, no `@ts-ignore` / `@ts-expect-error` to silence an Aventara type. The types are the contract: a type error names the exact key that is wrong (a misspelled field, an overlay granting what the root hid, a missing required field). Fix the key. A stage's `ctx` calls and `ctx.$args` inside a stage read the root's definitions from the generated `config-facts.generated.ts`: a Json field the root shapes reads as its shape and the root's `VIRTUAL` inputs are in `ctx.$args.data` (a field the root's or the `application` overlay's `compute.create` fills is optional in a `ctx` create, from `computed-fields.generated.ts`). Run `aventara:prepare` after changing a `definition` or a compute stage. One exception: in a transaction plan a step's guards, pipes and filters see a field that can take a reference as `string | AvTransactionReference<string>`, so narrow it with a type guard (`typeof title === "string"`); never cast. To get typed arguments in a stage, register it on the operation (`resources.<R>.operations.<family>.<variant>.pipelines`) inside a `defineResource` block; to type `ctx.<Resource>` calls, give the stage type your model (`AvAfterHook<Model>`).
6. **Annotate stages in the `as const` config.** An inline arrow in `aventaraConfig` has no contextual type (TS7006). Declare it with its stage type (`const requireUser: AvGuard = (ctx) => …`) or move it into a `defineResource` block, where stages are typed from where they sit. A compute stage's type names the field's value type too (`const slug: AvComputeCreate<Model, string> = ({ data }) => …`); without it the stage returns `unknown` and is refused.
7. **Fill server-side values with `compute.create`.** A required field the caller must not send (an owner id, a slug, a hash) gets `pipelines.compute.create`; that also makes it optional on create. A pipe cannot fill a missing required field: the framework refuses the create (`A2004`, `V1000`) before any pipe runs. Hiding a required field from a layer that still creates the Resource needs a `compute.create`, or startup fails with `COMPILER_HIDDEN_REQUIRED_FIELD`. A nested create counts only while the layer still creates or updates the parent that carries it; the error names that chain (`where "Activation" is created nested through "Technician.activations" when "Technician" is updated`), so exempt that relation (`fields: { activations: ["create", "update"] }`) or the parent's operation.
8. **Validate values with `AvZ`.** Length, range, pattern, format and closed-set rules are field validators (`AvZ.maxLength(80)`, `AvZ.email()`, `AvZ.oneOf(["draft", "live"])`); a closed set the types should name is a Prisma `enum` instead, and an enum field takes no validator, an enum list only a length (`AvZ.minItems`, `AvZ.maxItems`); the type error says so. They are part of the contract, so the generated client checks them before sending. A rule across the call's fields is a guard or a pipe. A rule that reads the database (an order must still be open) can change between a guard's check and the write, because guards run before the transaction opens: re-check it in `hooks.before` with `forceTransaction: true` (or in the Resource's transaction stages), where a throw rolls back. A guard may check it first for a quick refusal, never as the only check. When two requests can race on one row, make the write the check: the expected state in the write's `where`, `update.first` on its own, `update.unique` (identifier plus filters) inside a plan that must roll back when it loses (`reference/recipes.md`, Compare-and-set).
9. **Read the user from `ctx.$state`.** Declare it once (`declare module "@aventara/core" { interface AvState { user?: … } }`), set it from `AventaraModule`'s `state` option (Next.js: `Aventara`'s `state`) for remote requests or a call's `{ state }` option (server code), and read `ctx.$state.user` in every stage. Never parse headers again in each stage. Nest guards, interceptors and pipes (`APP_GUARD`, Passport's `AuthGuard`, `@nestjs/throttler`) never run on Aventara's routes (`<api>/_*`), and on Express neither does `MiddlewareConsumer` middleware: only `app.use(...)` does. Find the user in `app.use` middleware and hand it over with `state`; authorize in Aventara guards. A `state` function may throw `new AvError("A4001", "…")` to refuse with `403`; one that rejects with an object whose `status` or `statusCode` is the number `401` or `403` (Better Auth's `APIError` for a bad API key) answers `401 A4000` or `403 A4001` too, on HTTP and in-process calls, with nothing of the rejection sent. A thrown `AvError` answers its own code; on HTTP any other rejection is `500 A3000`, and in process it rejects the call unchanged. A call's `{ as: principal }` names only who the policy checks: it fills no `ctx.$state`. A Next.js `avClient` call with `as` alone still reads the request's state; one that passes `state` reads no request, and its stages see that `state`. Pass both when the request does not carry the user (`"use cache"`, a caller you identified yourself). There is no built-in rate limit: add one with `app.use(rateLimit(…))`. CORS is not access control.
10. **Side effects that must commit with the write: `forceTransaction` + an `after` hook.** Set `forceTransaction: true` on the operation and write the related rows (an outbox event, a counter) through `ctx.<Resource>` or `ctx.$sql` in its `after` hook. Without it the write has already committed when the hook runs.
11. **Errors are codes.** Branch on `code` or the error class (`AvNotFoundError`, `AvValidationError`, …), never on a message. Throw `new AvError("A4000", "Sign in first.")` from a stage to answer a code. Which class each code throws: `reference/client.md`, Errors. Look up any code in `reference/errors.md` (or `AvErrorCatalog[code]` from `@aventara/core`); a startup diagnostic carries its `docs` URL.
12. **Do not edit generated files.** Prisma's client, the files beside the discovery artifact (`src/generated/aventara/`, or `src/aventara/` when Prisma's client output is `src/generated`) and the frontend's generated client are rebuilt by `aventara:prepare` and `avclient generate`.
13. **The configuration runs at build time.** `aventara:prepare` ends with `aventara-build`, which runs `src/aventara.config.ts` without a database client and compiles the Contracts. Keep it a value with no `adapter`, and keep its top level free of side effects (no connection, no request). A `CONFIG_…` or `COMPILER_…` problem fails `aventara:prepare` with the diagnostics startup would print.
14. **Load together; write atomically in a transaction.** Calls made in the same tick already go out as one `POST <api>/_all`: use `Promise.all`, or `avClient.all({ key: call }, { settle, signal })` for one typed value per key (strict by default; `settle: true` never rejects for one key). It is not atomic: writes that must hold together, or use another's result, go in `avClient.transaction([...])`. Never write a batching route or loader. Details: `reference/client.md`.
15. **Cache a read with the `cache` stage, `for` written first.** `pipelines: { cache: cache({ for: "user", maxAge: 60 }) }` on a `find` (root or `client` layer, Resource, `find` family or variant; the most specific wins). `for`: `"user"` (the default: only the caller's browser keeps it), `"anonymous"` (a CDN shares it among anonymous callers) or `"everyone"` (a CDN shares it with every caller): pick the narrowest that is true. Write `for` even when it is the default `"user"`: it states who the answer is for (the one exception to rule 16). Where React's `cache` is imported too, `import { cache as avCache } from "@aventara/core"`. Details: `reference/config.md`, Caching reads.
16. **Write only what changes behaviour.** Leave out what the framework already does: no option set to its default value (no `limits: { maxAll: 10 }`, no `grouping: true`, no `extends: "client"` on `agent`, no `exposed: true` at the root), no config key, stage or wrapper that repeats a built-in, and no type annotation the inference already gives (a stage inside a `defineResource` block is typed from where it sits). One exception: `cache({ for, maxAge })` always writes `for`, even the default `"user"`, because it reads as a sentence and states the audience.

## Which stage

| You want to | Use | Where it goes |
|---|---|---|
| Check a permission | a guard | `pipelines.guards`, at the layer, a Resource, a family or a variant |
| Refuse a write to one field | a field write guard | `resources.<R>.fields.<f>.pipelines.guards` |
| Normalize input (trim, lower-case, default, scope a query) | a pipe, or a field pipe for one value | `pipelines.pipes`, or `resources.<R>.fields.<f>.pipelines.pipes` |
| Enforce a rule on a value (length, range, pattern, format) | a validator | `resources.<R>.fields.<f>.pipelines.validators` |
| Fill in or derive a field's value | compute | `resources.<R>.fields.<f>.pipelines.compute` (`create`, `update`, `read`) |
| Check a rule that depends on stored rows (a status transition, stock not negative) | a `before` hook reading through `ctx`, with `forceTransaction` when it must hold at commit | `pipelines.hooks.before` |
| Set a value from such a rule (`NEW.x = …`) | a `before` hook returning `{ data: { … } }` (create.one, update.first, update.unique) | `pipelines.hooks.before` at the variant |
| React after a write with a side effect (audit row, notification, counter) | an `after` hook writing through `ctx` (the row's id is `ctx.$written`), with `forceTransaction` when it must commit with the write | `pipelines.hooks.after` |
| Hand back a row the caller needs in the answer (the created lines of an order) | a nested `$create` in the write's `data`, or a step of a transaction plan; never an `after` hook | the write's own arguments, or `framework.transaction([...])` |
| Wrap execution (timing, a server-side cache, retries, `AsyncLocalStorage`) | an interceptor | `pipelines.interceptors` |
| Let the browser or a CDN keep a read's answer | `cache({ for, maxAge })` | `pipelines.cache` on a `find`: layer, Resource, family or variant |
| Turn an error into an answer | a filter | `pipelines.filters` |
| Check a whole transaction | the Resource's transaction stages | `resources.<R>.transactions.pipelines` |
| Share request information (the signed-in user) | `ctx.$state` | `AventaraModule`'s `state` option, or a call's `{ state }` |
| Call another operation from a stage | `ctx.<Resource>.<family>.<variant>(args)` | the `ctx` every stage gets (compute can only read) |

Order: framework validation → policy admission (with a policy) → guards (then a nested write's targets') → pipes (operation, then field; then a nested write's targets') → field validators and Json shapes on every value the caller sent, a field with a compute stage included (`A2004`) → write compute (create/update) → re-check (Aventara's checks on pipe and compute output: `A3004`, `A3000`; then validators and Json shapes on what compute set or changed: `A2004`; then the root's validators on what compute or a pipe set in a field the caller's layer hides: `A3000`) → policy write check (with a policy, on compute's output) → interceptors → `hooks.before` (their returned values merged and re-checked) → its pass 2 (when a hook's values changed the write) → the operation (then compute read) → `hooks.after` → interceptors unwind → output validation; filters handle a failure. With `forceTransaction` or in a plan, framework validation, policy admission, guards, pipes and the validators of the caller's values run before `BEGIN` (`reference/stages.md`). `ctx` calls are raw: they run validation, field pipes, compute and validators, and none of your guards, pipes, hooks, interceptors or filters. `ctx.$args` is always the call as sent and piped; what the write writes, compute's values included, is `ctx.$write` (`reference/stages.md`).

## The shape of a configuration

```ts
// src/aventara.config.ts
import { type AvGuard, AvError } from "@aventara/core";
import { aventaraResources } from "./generated/aventara/resources.generated.js";

const requireUser: AvGuard = (ctx) => {
  if (ctx.$state.user === undefined) throw new AvError("A4000", "Sign in first.");
  return true;
};

export const aventaraConfig = {
  api: "/api",
  // Root: hidden from every caller.
  exemptions: {
    resources: { User: { fields: { passwordHash: "read" } } },
  },
  // Every defineResource() in src/resources/, gathered by aventara:prepare.
  resources: aventaraResources.root,
  // Remote callers (HTTP, the generated client).
  client: {
    exposed: true,
    exemptions: { resources: { User: { operations: { delete: true } } } },
    pipelines: { guards: [requireUser] },
  },
} as const;
```

`app.module.ts` joins the adapter to it: `config: { ...aventaraConfig, adapter: await createPrismaAdapter({ ...adapter, client: prisma }) }`, where `adapter` is the default export of `src/aventara.adapter.ts`.

## Calling the API over HTTP

The generated client does all of this for you. To call the API by hand (curl, a REST tool, a test), each operation is `POST <api>/_resources/<Resource>/<family>/<variant>`, where `<Resource>` is the model's name exactly as in `prisma/schema.prisma` (`User`, not `users`). Send two headers: `Aventara-Protocol-Version: 1` and `Aventara-Contract-Hash`, the hash `GET <api>/_contract` serves (its body's `protocol.hash`, and its `ETag`). The JSON body holds the operation's arguments: a create sends `{ "data": … }`.

```sh
HASH=$(curl -s http://localhost:3000/api/_contract | node -pe 'JSON.parse(require("fs").readFileSync(0, "utf8")).protocol.hash')
curl -X POST http://localhost:3000/api/_resources/User/create/one \
  -H 'Content-Type: application/json' \
  -H 'Aventara-Protocol-Version: 1' \
  -H "Aventara-Contract-Hash: $HASH" \
  -d '{ "data": { "email": "ada@example.com", "name": "Ada" } }'
```

It answers `201` with `{"data":{"email":"ada@example.com","id":"cmhfa2k1x0000l8v4b2c9d7e3","name":"Ada"},"code":"A1002","cause":null}`. Without the two headers the answer is `400 A2000`; a lower-case `user` is `404 A2001`; arguments outside `data` are `422 A2004`. After a schema or configuration change the hash changes and an old one is `409 A2005`: fetch it again. Several operations in one request: `POST <api>/_all` (`reference/client.md`, By hand).

## Deploying

- Migrations: `migrate dev` while developing, commit `prisma/migrations/`, and run `npx prisma migrate deploy` as a release step before the new server starts. `db push` is for development and prototypes only.
- CI: `npx aventara-build --check` exits `1` when a generated file is missing or stale (`--check --client` on Next.js).
- The server starts without a database: the contracts come from the discovery artifact, and a call that needs the database answers `A3001` until it is back.
- Vercel and other hosts whose file tracing leaves out `@prisma/client/package.json`: the Prisma adapter reads the version off the client instance instead, so its major check still runs. A startup warning `AVENTARA_PRISMA_VERSION_UNCHECKED` means it could read neither.
- Serverless and edge: pass `prebuilt: aventaraContracts` (from `contracts.generated.ts`) where the framework is created, so a cold start does not compile the Contracts. A file compiled from another configuration, model or core is not used: startup warns `AVENTARA_PREBUILT_STALE` and compiles the Contracts as without it. Run `aventara:prepare` in the build so the file is current.
- NestJS, while developing: a local `mcp: "/mcp"` with no `authorization` lets your coding agent read the contract and call the API on the development database (`claude mcp add --transport http my-api http://localhost:3000/mcp`). It answers callers on the same machine only; set `mcp.authorization` before deploying. On Next.js, `mcp` without `authorization` is a type error, and building the Framework (`ready()`, the first request) refuses it: Next.js adds `x-forwarded-for` to every request, so the endpoint would refuse every caller.

## Before you finish

- `npm run typecheck` passes with no casts added (the scaffold's script: `tsc --noEmit`, after `next typegen` in Next.js).
- The server starts: an `AvConstructionError` lists each problem as `{ code, path, message, docs }`; fix the key at `path`.
- After a schema or compute change you ran `npm run aventara:prepare`, and the frontend regenerated its client. `Type 'AvModel' does not satisfy the constraint 'AvAdapterModel'` in every Resource file means prepare failed: run it and fix the first error it prints.
- An answer of `500 A3000` hides the real error: it went to the configuration's `diagnostics` function (root key, `(d) => …`). Read it there.
- Tests: `reference/recipes.md`, Testing.

These files are generated by `aventara` for this project's Aventara version. Refresh them after upgrading: `npx @aventara/cli@<your @aventara/core version> skill`. A file you edited is kept, with a warning naming it, and stops receiving fixes (pass `--force` to replace it).
````

## The reference files

### reference/client.md

````markdown
# Calling the API

How frontend and server code call the operations: several calls in one round trip, aborting, `avLazy`, and how cached reads go out. The generated client is the default export of the file `avclient generate` writes (`api/AvClient.ts`, at the frontend's `generateAt`). In a Next.js app it is the named export `avClient`: `import { avClient } from "@/aventara/client"` in the browser, `import { avClient } from "@/aventara/server"` on the server; neither has a default export.

- `reference/client-setup.md`: `framework.client.ts`, pointing the client at a server, regenerating it after the server changed, CI, and the stale-client error (`A2005`).
- What each Aventara package owns and what is your app's code: the aventara skill's "Scope and responsibilities" section (`.claude/skills/aventara/SKILL.md` in the server project).

For anything not covered here, read the docs, which are Markdown for agents: `https://aventara.razor34.dev/framework/llms.txt` lists every page, `https://aventara.razor34.dev/framework/markdown/<slug>` is one page (`…/markdown/error-codes` explains every code).

## The query language is not Prisma's

The types catch each of these; knowing them saves a round per guess.

| Prisma | Aventara |
|---|---|
| `select: { id: true, title: true }` | `select: ["id", "title"]`; an empty `select: []` is refused (`V1008`): leave `select` out for the default fields |
| `include: { author: true }`, `include: { author: { select: { name: true } } }` | a list: `include: ["author"]` (the default fields and the author), `include: [{ author: { select: ["name"] } }]`. `select` and `include` never go together (`V1008`): to pick the fields and a relation, put the relation in the `select` list, `select: ["id", "title", { author: { select: ["name"] } }]` |
| `where: { postId_userId: { postId, userId } }` (a compound `@@unique`) | flat: `where: { postId, userId }`, every field of one `@unique` or `@@unique` (`V1007` when one is missing) |
| `take`, `skip` | `limit`, `offset`; `cursor: { id }` needs an explicit `orderBy` (`V1009` without one) |
| `_count` | `"$count"` in a `select` list, or `find.count({ where })` |
| `orderBy: { comments: { _count: "desc" } }` | `orderBy: { comments: { $count: "desc" } }` (`V1006` for `_count`) |
| `where: { author: { is: null } }`, `{ author: { isNot: null } }` (a to-one relation) | `{ author: null }`, `{ NOT: { author: null } }` (`V1005` for `is`/`isNot`) |
| `where: { author: { is: { name } } }`, `{ author: { isNot: { name } } }` | the target's filter directly: `{ author: { name } }`, `{ NOT: { author: { name } } }` |
| `connect`, `create`, `set` (relations) | `$connect`, `$create`, `$connectOrCreate`, `$disconnect`, `$set`, `$update`, `$delete`, `$upsert` |
| nested `update` / `delete` / `upsert` on a relation | to-many: `{ $update: { where, data } }` (`where` required), `{ $delete: { where } }`, `{ $upsert: { where, create, update } }`, each an object or an array of them. To-one: `{ $update: { data } }` (`where` optional; a bare `{ $update: { active: false } }` is refused `V1012`, "$update requires a data object"), `{ $delete: true }` or `{ $delete: { where } }`, `{ $upsert: { create, update } }` (`where` optional) |
| `increment`, `push` | `{ $increment: 1 }`, `$decrement`, `$multiply`, `$divide`, `$push` |
| `undefined` in a `where` (ignored) | refused (`V1001`): leave the key out |
| `findMany`, `update` | `find.many`, `update.unique`; `update.first` writes one row a `where` matches |

## What a call returns

A call resolves to the data: the record, the list or the count. `find.first`, `update.first` and `delete.first` resolve `null` when no row matches, including when another writer changed the row between their read and their write (in a transaction, an `update.first` that also writes related rows throws `AvNotFoundError` then, and nothing is written); a `unique` operation that matches no row throws `AvNotFoundError` (`A2003`).

A `find.many` reads one page. `limit` is the page size, and the server's `limits.maxListLimit` (default `250`) is the largest page: without a `limit`, a `find.many` reads a page of `maxListLimit` rows, never every match. A larger `limit` is refused with `AvValidationError` `A2009` / `V1014`, at the top of a list and on a to-many relation in a `select` or `include`; it is never cut down to the page size. The generated client refuses it before it sends the call, with the server's code, path and message (the client contract carries `maxListLimit`); its issues name the oversized limits only, so any other problem of the call comes from the server once the limit is fixed. The type allows any number. A to-many relation in a `select` or `include` reads one page the same way, for each parent row: without a `limit`, a page of `maxListLimit` related rows (named alone, `"posts"`, too); read the rest with the relation's own `offset` or `cursor`. A relation selected for its `$count` alone reads no rows, and its count is the whole relation's. A client call (this client over HTTP, or in process on a Next server) is bound by the client layer's limit: the root's `maxListLimit` unless `client: { limits: { maxListLimit } }` sets its own (an MCP agent: the agent layer's: its own `agent: { limits: { maxListLimit } }`, else the layer it `extends`, the client's by default). Server code is bound too: `framework.application` (and `appTx`, `ctx` calls) reads the application layer's limits: the root's `maxListLimit` (default `250`) unless `application: { limits: { maxListLimit } }` sets its own. Read a long list in pages, with `offset` or with `cursor` and the same `orderBy`; a page shorter than the page size is the last one:

```ts
const rows: { id: number; title: string }[] = [];
for (let offset = 0; ; offset += 250) {
  const page = await avClient.Post.find.many({ select: ["id", "title"], orderBy: { id: "asc" }, limit: 250, offset });
  rows.push(...page);
  if (page.length < 250) break;
}
```

Order by a unique field so pages neither skip nor repeat rows. For a large table, page with `cursor: { id: last.id }` and `offset: 1` instead of a growing `offset`.

The types do not know the server's other limits either. A filter, projection or nested write deeper than `limits.maxNestingDepth` (default `12`) compiles, then is refused with `AvValidationError` `A2009` / `V1013`. In a `where`, each `AND`, `OR` and `NOT` is a level, as each relation is and each `not` nested in a field's filter (`{ title: { not: { not: … } } }`): drop an `AND` or `OR` around a single condition, or filter on a reference field (`authorId`) instead of through its relation. A request with more `where` nodes than `limits.maxBooleanNodes` (default `50`) is refused with `A2009` / `V1015`: each key of every `where` counts, the `where` of each nested `$update` or `$delete` included, even one that names its row by `id`, so a save that names many nested rows goes out as several calls (in one `transaction` if they belong together).

| Prisma type | In arguments and results |
|---|---|
| `DateTime` | `Date` |
| `BigInt` | `bigint` |
| `Decimal` | `AvDecimal`, from the generated client: `new AvDecimal("12.50")`, read with `toString()`; it does no arithmetic |
| `Bytes` | `Uint8Array` |
| `Float` | `number`, `Infinity`, `-Infinity` and `NaN` included |
| `Json` | the JSON value as it is; a non-finite number inside it is refused (`AvValidationError`, `V1004`) |

One operation carries one kind of non-finite `Float`: two different ones among `Infinity`, `-Infinity` and `NaN` (two fields, two rows, `data` beside `where`, two `OR` branches) are refused with `AvValidationError` (`A2004`, `V1004`). The same value repeated and one `in` list holding several work; send different ones in separate calls or plan steps.

The client converts to and from the strings on the wire for you. To type a component's props, import the generated types: each Resource's (`Post`, `PostWhere`, `PostCreateData`, …, each only when the operation it belongs to is exposed) and each enum, as a type and an `as const` object.

## Errors

Every outcome that is not a success throws. Branch on the class or on `error.code`, never on the message. Server code (`framework.application`, `ctx` calls) throws the same classes from `@aventara/core`.

| Class | Codes | When |
|---|---|---|
| `AvValidationError` | `A2004`, `A2007`, `A2009` | The arguments break a rule, a transaction `$ref` is wrong, or a limit is crossed. |
| `AvNotFoundError` | `A2003` | A `unique` operation matched no row. |
| `AvConflictError` | `A2008`, `A2013`, `A2015` | The operation was not applied. For a write: without `forceTransaction`, writes made before it may already be saved, such as the operation's own write when an after hook's call fails. Branch on `error.code`, never retry by the class alone: a duplicate or a missing parent (`A2008`: change the data), another writer changed the row first (`A2013`: read again and retry), or too many requests (`A2015`, HTTP 429, a rate limit: back off before retrying, never at once, at least the `Retry-After` seconds when the answer has them). |
| `AvAuthError` | `A4000`, `A4001`, `A4002` | Sign in first (`A4000`), or not allowed (`A4001`, `A4002`). |
| `AvContractMismatchError` | `A2005` | The client is stale: regenerate it (`reference/client-setup.md`). |
| `AvProtocolError` | `A2000`, `A2001`, `A2002`, `A2006`, `A2010`, `A2011`, `A2012` | A request the server cannot read or route. |
| `AvInternalError` | `A3000`, `A3001`, `A3002`, `A3003`, `A3004` | The server failed; the real error is in its log. |
| `AvTransportError` | none | No Aventara answer arrived: the network failed, or a proxy answered with its own page. `error.status` is the HTTP status, or `null`. |

`AvError` is the base class of every class in the table but `AvTransportError`. A stage (a guard, a pipe, a hook) may throw `new AvError(code, message)` with an `A2xxx` or `A4xxx` code of the table: the caller gets that code and your message, with that class, so a form can branch on it (`new AvError("A2015", "Ten posts a minute at most.")` from a `before` hook answers `429 A2015`, an `AvConflictError`). A `$access` call (Aventara Access) may also throw `AvAccessError`, which is not an `AvError`.

`$access` holds `can`, `me` and exactly the verbs the access provider declares (Aventara Access's `signIn`, `signUp`, `signOut`, `resetPassword`, or a provider's own), typed from their schemas. A verb's arguments are closed: an extra key (such as `oauth_query`), a missing one or a wrong type rejects with `AvValidationError` `A2004` before anything is sent. A verb without a result schema resolves nothing; an answer its schema does not describe throws `AvTransportError`. Never call a name the provider does not declare: it is no member.

An `AvValidationError` lists each problem in `error.cause.issues`: `{ path, code, message }`, plus `check` and `params` for a failed field validator (`check: "max_length"`, `params: { maximum: 80 }`). `path` is where in the call (`["arguments", "data", "email"]`), so a form can show `message` beside the field `path` ends with. The client runs the server's field validators before sending: a value they refuse throws this same error, and nothing is sent.

```ts
import avClient, { AvValidationError } from "./api/AvClient";

try {
  await avClient.User.create.one({ data: { email: "not-an-email" } });
} catch (error) {
  if (!(error instanceof AvValidationError)) throw error;
  for (const issue of error.cause.issues ?? []) console.log(issue.path?.at(-1), issue.message);
}
```

## Calls made together share one request

Calls made in the same tick (before the microtask queue settles) go out as one `POST <api>/_all`, an Operation Set. Each call still resolves or throws on its own. Write nothing for it: no batching endpoint, no loader.

```ts
import avClient from "./api/AvClient";

const [posts, published] = await Promise.all([
  avClient.Post.find.many({ where: { published: true }, select: ["id", "title"] }),
  avClient.Post.find.count({ where: { published: true } }),
]); // one POST /api/_all
```

- Each call runs exactly as alone: validation, exposure, policy, limits and pipelines are those of its own route, and so is its answer.
- Not atomic and in no order: the calls run concurrently, and a write that ran stays written whatever the others answered. Writes that must hold together, or a call that needs another's result, belong in a transaction (`avClient.transaction([avClient.tx.Post.create.one(…), …])`, `POST /_transactions`, when the client layer has transactions on).
- Reads and writes mix. A group larger than `limits.maxAll` (10) or `limits.maxRequestBytes` is split by the client.
- Always sent alone: a call with `headers` or `requestId` in its options, a call or client with `grouping: false`, a transaction, and a cached read (a `GET`). Headers every call needs (a token) go in `onCall`, set once, `new AvClient({ onCall })`, so the calls still group (see "Hooks" below); calls whose `onCall` additions differ never share a request.
- A server older than 1.0.0-rc.11 answers `/_all` with `A2002`; the client resends the calls one by one and stops grouping.

## Transactions

Writes that must commit together, or a step that uses an earlier step's result, go in one transaction. `avClient.transaction` and `avClient.tx` exist only when the server's client layer has transactions on (`transactionsStyle` is neither `"server"` nor `"none"`); check the generated client before writing one:

```ts
import avClient from "./api/AvClient";

const author = avClient.tx.User.create.one({ data: { email: "ada@example.com" }, select: ["id"] });
const post = avClient.tx.Post.create.one({ data: { title: "Hello", authorId: author.$ref("id") }, select: ["id"] });
const [user, created] = await avClient.transaction([author, post]); // one result per step, typed, in order
```

- `avClient.tx.<Resource>.<family>.<variant>(args)` describes a step and sends nothing. `avClient.transaction([...])` sends the steps once, as one `POST <api>/_transactions`; they all commit or none does.
- `step.$ref("field")` stands for that field of an earlier step's result, on a step whose result is one row (`create.one`, `find.unique`, `update.unique`, …). The field must be in that step's result: put it in its `select` (a field the result does not carry is refused, `A2007` / `V1010`). Write it in `data` at any depth (a field, a `$connect`), in a `where` or in a `cursor`, never in a projection's nested `where` or `orderBy`. Its type must fit where it is written; a mismatch is a type error.
- A Json field takes a `$ref` only as its whole value, from another Json field (one from another type is `A2007` / `V1011`). Inside a Json value nothing is a reference: a nested `$ref` is stored as the reference object (`{ $ref: { operation, fingerprint, path } }`), unresolved. The types accept both mistakes, so don't write them. A Json value can't have `$ref` as its own root key in any call: `meta: { $ref: "#/$defs/x" }` is read as a `$ref` directive and refused with `A2004` (`V1006`, or `V1001` for other shapes); nested one level down it is data. To build Json from an earlier step's result, add a `VIRTUAL` input field, write the `$ref` there, and build the Json in the Json field's `compute.create` / `compute.update`, which runs after references resolve.
- A step is any operation the contract lists. To delete or update many rows in a plan, use one `delete.count` / `update.count` step: it answers a number and is one step and one write. Prisma has no `delete.many` (`A2002` / `V1006`; the driver can't return deleted rows), so do not write one `delete.unique` per row: the plan holds `maxTransactionOperations` steps (20 by default, `A2009`). A `*.many` or `*.count` step cannot be a `$ref` source (`A2007` / `V1010`).
- A failing step rolls every step back and throws its error, with `error.cause.operation` the failing step's index.
- A step that may run only while the row still holds what the caller expects (two people approving one request): `update.unique` with the expected values beside the identifier, `where: { id, status: "PENDING" }`. A unique `where` takes the same filters as `update.first`'s next to the identifier. A row that no longer matches throws `AvNotFoundError` (`A2003`) and the plan rolls back.
- The client has no `tx` and no `transaction` when the server's client layer sets `transactionsStyle: "server"` or `"none"`; such a write goes in one server-side operation or a hook, or runs in server code.
- Server code: `framework.transaction([framework.appTx.…])`, the same `$ref`s. In Next.js, `avApp.appTx` with `avApp.transaction([...])`, or `avClient.tx` with `avClient.transaction([...])` from `@/aventara/server`, never mixed in one list.

## Hooks: `onCall`, `onSuccess`, `onError`

Three `AvClient` options see every call: operations, cached reads, a transaction (once), `$access` calls. `onCall` adds to the request; `onSuccess` and `onError` only watch.

```ts
import { AvAuthError, AvClient } from "./api/AvClient";

export const authed = new AvClient({
  onCall: () => ({ headers: { Authorization: `Bearer ${localStorage.getItem("token") ?? ""}` }, credentials: "include" }),
  onError: (_call, error) => {
    if (error instanceof AvAuthError) location.assign("/login");
  },
});
```

- `onCall(call)` runs when the call is made, before grouping, and may return or resolve to `{ headers, credentials, cache, keepalive, priority, referrerPolicy }`. Calls with equal additions share one `/_all`. An async one holds back only its own call: it is sent when its `onCall` settles, with the calls queued then, so calls group when their `onCall` settles together with equal additions. An `onCall` doing its own I/O per call (reading the token again each time) sends each call alone; to keep grouping, await one shared in-flight promise, cleared once it settles: `let inFlight; const token = () => (inFlight ??= readToken().finally(() => { inFlight = undefined; }));`. If `token()` rejects, the call is sent without `Authorization` (the hook warning fires) and will likely reach `onError` as a refusal. A hanging `onCall` stalls only its own call, and an abort settles that call at once. A call made inside a hook never waits on the call that ran it.
- Order: `onCall`'s headers, then the call's own `headers` option (wins), then the client's own (always win). `Content-Type`, `Accept` and the `Aventara-*` headers (canonical or lower-case), and `method`, `body`, `signal`, `redirect`, `mode`, are type errors in `onCall`; at runtime those headers in any case, invalid names and values with a line break, a control character, or a character outside Latin-1 are dropped with a warning (`AVENTARA_CLIENT_HOOK_HEADER_DROPPED`), once per header name for each `onCall`.
- `call` is `{ kind, label, resource, family, variant, requestId? }` for an operation (`kind: "transaction"` or `"access"` with `verb` otherwise); never the arguments. To type a hook declared on its own, import `AvCall` and `AvCallAdditions` from the generated client.
- `onSuccess(call, result)` and `onError(call, error)` are sinks returning `void` (any function fits, async too): side effects only, what they return is ignored and never awaited, so they never delay the caller, and they cannot swallow, change or retry a call. `onError` sees refusals, validation errors, transport failures (`AvTransportError`) and aborts, grouped or alone.
- A hook that throws or rejects is reported once as a warning (`AVENTARA_CLIENT_HOOK_THREW`) and skipped; the call goes on, with no additions when it was `onCall`.
- `fetch` only swaps the transport (tests, another runtime's fetch): it must return the `Response` unread. Do not put headers or a token in it. An entrypoint URL carrying credentials (`https://user:pass@…`) is refused by `avclient`: add them through `onCall`.
- Next.js: put the hooks in `src/aventara/client-options.ts` (or `.js`; no other extension) as `export default { onCall, onSuccess, onError } satisfies Pick<AvClientOptions, "onCall" | "onSuccess" | "onError">` (type from `@/aventara/client`), then run `aventara:prepare` (it runs `aventara-build --client`). Both `@/aventara/client` and `@/aventara/universal` use them, reading the default export when a hook runs, so the file may value-import from `@/aventara/client` (an error class); `fetch`, `grouping` and `entrypoint` there are type errors. A file with no default export leaves the client without hooks, with one warning (`AVENTARA_CLIENT_OPTIONS_NO_DEFAULT`). The file is bundled into the browser: no secrets or server-only imports; branch on `typeof window`. On the server, onCall's headers reach the in-process request but not `ctx.$state`, which comes from the request being served. `@/aventara/server` is not an AvClient and takes no hooks.

## Calls run when you make them

A call is checked, encoded and queued when it is made, as `fetch` is: a call never awaited still runs, and awaiting it twice sends it once. To describe a call now and make it later, wrap it in `avLazy`:

```ts
import avClient, { avLazy } from "./api/AvClient";

const drafts = avLazy(() => avClient.Post.find.many({ where: { published: false }, select: ["id"] })); // nothing sent
const list = await drafts; // sent now
```

| Where `avLazy` comes from | Awaited again |
|---|---|
| The generated client (browser) | Keeps its one answer. |
| `@aventara/core` (server code) | Calls again each time; it keeps no answer, so never hold one in module scope expecting a cache. |
| Next.js `@/aventara/universal` on the server | Keeps its answer within one request's React render only. |

## `avClient.all`

An object of calls in, one typed value per key out. The keys are yours and never sent.

```ts
import avClient, { AvNotFoundError } from "./api/AvClient";

// Strict (default): the first failure rejects `all` with that error and aborts its other calls.
const { list, total } = await avClient.all({
  list: avClient.Post.find.many({ select: ["id", "title"] }),
  total: avClient.Post.find.count({}),
});

// settle: true: every key settles on its own; `all` never rejects for one key.
const panels = await avClient.all(
  {
    posts: avClient.Post.find.many({ select: ["id", "title"] }),
    me: avClient.User.find.unique({ where: { email: "ada@example.com" }, select: ["id", "email"] }),
  },
  { settle: true },
);
if (panels.me.status === "rejected") {
  if (panels.me.reason instanceof AvNotFoundError) console.log("no such user");
} else {
  console.log(panels.me.value.email, list.length, total);
}
```

Strict is fail-fast, not atomic: a write that already ran stays written. Use strict when the page needs every value, `settle: true` when each panel renders or fails alone. Every entry must be a call (or an `avLazy`); a plain value does not compile.

## Aborting

Each call has its own abort: `{ signal }` in a call's options aborts that call only; `avClient.all({ … }, { signal })` aborts every call of that `all`, and a call inside it stops on whichever signal fires first.

```ts
import avClient from "./api/AvClient";

const page = new AbortController();
const search = new AbortController();

const result = avClient.all(
  {
    hits: avClient.Post.find.many({ where: { title: { contains: "rc" } } }, { signal: search.signal }),
    count: avClient.Post.find.count({}),
  },
  { signal: page.signal },
);
search.abort(); // only `hits` stops; strict `all` then rejects with its AbortError
```

- Aborted before the request is sent: the call is dropped. After: it rejects at once; the other calls of the same request go on.
- Calls grouped into the same request but not in that `all` are never touched. The HTTP request itself is aborted only when every call in it is.
- A started database query still finishes on the server (no cancel); a started write is written.
- Nothing aborts for you: no default timeout, no abort on navigation. Pass the signal your data library gives (TanStack Query's `queryFn` receives one: `queryFn: ({ signal }) => avClient.Post.find.many({}, { signal })`), or abort in an effect's cleanup.

## Turning grouping off

```ts
import avClient, { AvClient } from "./api/AvClient";

await avClient.Post.find.many({ select: ["id"] }, { grouping: false }); // this call, on its own route
const plain = new AvClient({ grouping: false }); // every call of this client
await plain.Post.find.count({});
```

Only for a reason: debugging in the network tab, per-route monitoring or rate limits, or a proxy that lets through `/_resources/…` but not `/_all`. A transaction takes no `grouping` option.

## On the server

Server code has the same `all`: `framework.serverClient.all` (NestJS, any host) and `avClient.all` from `@/aventara/server` (Next.js). `framework.application` and `avApp` have no `all`.

```tsx
// src/app/dashboard/page.tsx
import { avLazy } from "@aventara/core";
import { avClient } from "@/aventara/server";

export default async function Dashboard() {
  const { posts, published } = await avClient.all({
    posts: avClient.Post.find.many({ select: ["id", "title"] }),
    published: avLazy(() => avClient.Post.find.count({ where: { published: true } })),
  });
  return <p>{posts.length} posts, {published} published</p>;
}
```

- Nothing is grouped and nothing goes over HTTP: each call runs in process, in the request that made it, with that request's state and principal (`framework.serverClient` calls take `{ state }` like any server call).
- Any number of entries: `limits.maxAll` guards `POST /_all` only.
- A plain call has already started when made, so `all` can only await it. An `avLazy` entry is started by `all`: at most `limits.maxAllConcurrency` (4) at once, in key order, and none after a strict `all` failed or was aborted.
- Next.js `@/aventara/universal` groups in the browser only; on the server each of its calls runs on its own.

## The two limits

| Limit | Default | Bounds |
|---|---|---|
| `limits.maxAll` | `10` | Operations in one `POST /_all`. More is refused whole: `422 A2009` / `V1014`. The generated client splits for you. |
| `limits.maxAllConcurrency` | `4` | Operations of one set (HTTP or in process) running at once; the rest wait, in key order. At least `1`. |

Ordinary limits: set them at the root, override them in `client` or `application` (`limits: { maxAll: 20 }`). Do not grow the database pool for `/_all`; the concurrency limit keeps one request to its share.

## Cached reads from the client

A read with a `cache` stage (`reference/config.md`, "Caching reads") is sent by the generated client as `GET <api>/_resources/<R>/find/<variant>?q=<args>&v=<contract hash>`, alone, never in an Operation Set. Leave `requestId` off a cached cross-origin read (it adds a CORS preflight). A URL over 4096 characters goes as a `POST` and is not cached. The `POST` route stays for any client.

### Read your own write

A cached read answered `private, max-age=N` can come from the browser's HTTP cache for N seconds, so a refetch right after your own write may return the data from before it. Two things fix it:

- The write's answer is already fresh, read from the database. Put it into local state (TanStack Query's `queryClient.setQueryData(key, row)`, SWR's `mutate(key, row, { revalidate: false })`) instead of reading the row back.
- A list, a count or another aggregate the write changed (a row an after-hook changed too) is read again with `{ fresh: true }`: the call is sent with `cache: "no-store"`, so the browser neither answers it from its cache nor stores the answer.

```ts
import avClient from "./api/AvClient";

const published = await avClient.Post.update.unique({ where: { id: 1 }, data: { published: true }, select: ["id", "published"] });
// `published` is the row as the write left it: set it in local state, no read needed.
const [posts, total] = await Promise.all([
  avClient.Post.find.many({ select: ["id", "title"] }, { fresh: true }),
  avClient.Post.find.count({}, { fresh: true }),
]);
```

- `fresh` is `true` or absent, and is typed only on a read the server caches. It sends no header and changes no URL, so the server answers it as any `GET`; nothing on the server keeps an answer (there is no server-side cache beyond the `Cache-Control` and `ETag` headers).
- Use it after a write, not on every read: a `fresh` read is never served from the browser's cache.
- Leave `maxAge` low only for data that goes stale on its own; do not shorten it to cover your own writes, and do not refetch twice or add `requestId` to dodge the cache (`requestId` adds a CORS preflight and does not skip the cache).
- Server code and `@/aventara/server` call in process: nothing there is cached by the browser, so `fresh` changes nothing.

## By hand (curl, a custom client)

`POST <api>/_all` takes the two identity headers and `{ "operations": { "<key>": { "resource": "Post", "family": "find", "variant": "many", "args": { … } } } }` (keys are identifiers; each entry is exactly those four members). It answers `200 A1000` with `data` holding each key's own envelope (`{ data, code, cause }`): read each key's `code`, not the status. With `Accept: application/x-ndjson` it streams one line per entry as it finishes, `{"key":"…","envelope":{…}}`; the generated client does this for you, so write it only in a client of your own. Too many entries: `422 A2009`; none: `422 A2004`.

A plan of your own, `POST <api>/_transactions` with `{ "operations": [ … ] }`, needs each step's `fingerprint`: compute it with `await AvProtocol.fingerprint({ resource, family, variant, args })` from `@aventara/core/protocol` over the step's wire-form `args`, the function the server checks it with. It is async: a step whose `fingerprint` is the unawaited promise serializes as `{}`, and a wrong fingerprint answers `422 A2007` / `V1017`. A layer with `transactionsStyle: "server"` or `"none"` has no such route (`404 A2002`).
````

### reference/client-setup.md

````markdown
# Setting up and regenerating the client

A separate frontend calls the API through a client generated from the server's client contract. In a Next.js app with Aventara inside it, `aventara:prepare` writes the browser client (`@/aventara/client`) instead, and nothing on this page applies.

## `framework.client.ts`

`avclient init` writes it in the frontend's root, with the `avclient:generate` script and `@aventara/client` as a devDependency:

```ts
// framework.client.ts
import { defineClientConfig, env } from "@aventara/client";

export default defineClientConfig({
  entrypoint: env("AVENTARA_API_URL"),
  generateAt: "./src/api",
});
```

- `entrypoint` is the server's URL with its `api` path (`http://localhost:3000/api`), with no credentials in it. `env("NAME")` reads the variable from the environment, then `.env.<mode>.local`, `.env.<mode>`, `.env.local` and `.env` (`mode` is `NODE_ENV`, else `development`). `avclient init` writes `AVENTARA_API_URL` into `.env`.
- The generated client calls the `entrypoint` it was generated with. To build a client for staging or production, set `AVENTARA_API_URL` to that server and regenerate. `new AvClient({ entrypoint })` points one client at another deployment that serves the same contract (a test server, SSR).
- `generateAt` is where the client goes: `avclient generate` owns `AvClient.ts` and `generated/` in it and touches nothing else there.
- `tsconfigFile` names the tsconfig that compiles the client, only when it is not the nearest `tsconfig.json` above `generateAt` (Vite's `tsconfig.app.json`).
- `accessOrigins`, the origins other than the entrypoint's that may receive the app's credentials: list the origin of Aventara Access, or of the Realtime provider, when it is not the entrypoint's (`["https://auth.example.com"]`). Without it `avclient generate` refuses with an error naming that origin and `accessOrigins`, because sign-in credentials (Access) or the client's `Authorization` (Realtime) would go there.

## Regenerate after the server changes

Run the frontend's `avclient:generate` script (it runs `avclient generate`) while the server runs: it reads the client contract from `entrypoint`. Regenerate after any change to the server's client contract: the schema, exposure, field validators, limits, operations, the client layer's `transactionsStyle`, a Json field's shape, a `cache` stage, or which fields compute fills.

A client generated before such a change is refused on its next call with `409 A2005`, thrown as `AvContractMismatchError`. The fix is always the same: regenerate against the server the client calls. Never edit the generated files to make a call fit.

- A failed run leaves the previous client as it was.
- `avclient generate` lists anything in `AvClient.ts` or `generated/` it did not write and asks before replacing it; `--yes` answers yes. Where nobody can answer (stdin is not a terminal, as in CI), it refuses and changes nothing: pass `--yes` there.
- Commit the generated client. Regenerating it needs a running server, so CI and teammates build from the committed copy.
- The generated files pass a default `biome check` as written (Biome 2.4 or later), so a project on Biome's default rules needs no exclusion for them. A rule or assist you turn on beyond the defaults, such as `useSortedKeys`, is not covered. Another linter or formatter should skip `AvClient.ts` and `generated/` under `generateAt` through its own ignore setting, such as `ignores` in an ESLint flat config or a `.prettierignore` line.
- The same contract always gives the same bytes.
````

### reference/avz.md

````markdown
# AvZ: field validators and Json shapes

`AvZ` (from `@aventara/core/avz`) builds two things: checks for a field's `validators`, and the shape of a `Json` field. Both are data in the contract, so the server and the generated client run the same checks. A check that does not fit the field's type is a type error.

## Checks

| For | Checks |
|---|---|
| Numbers, `BigInt`, `Decimal` | `lt`, `lte`, `gt`, `gte`, `positive`, `nonnegative`, `negative`, `nonpositive`, `multipleOf`; the bound in the field's type: a number on an `Int` or `Float`, a `bigint` on a `BigInt` (`AvZ.gte(0n)`), either on a `Decimal` |
| `DateTime` | `lt`, `lte`, `gt`, `gte` with a `Date` (`AvZ.gte(new Date("2020-01-01"))`) |
| Strings (on a list field, each entry) | `maxLength`, `minLength`, `length`, `regex`, `oneOf`, `includes`, `startsWith`, `endsWith`, `lowercase`, `uppercase` |
| String formats | `email`, `url`, `uuid`, `guid`, `cuid`, `cuid2`, `ulid`, `nanoid`, `xid`, `ksuid`, `emoji`, `ipv4`, `ipv6`, `cidrv4`, `cidrv6`, `base64`, `base64url`, `jsonString`, `e164`, `creditCard`, `iban`, `jwt`, `iso.datetime()`, `iso.date()`, `iso.time()`, `iso.duration()` |
| Lists | `maxItems`, `minItems` |
| `Bytes` | `maxSize`, `minSize`, `size` |

A value's patterns and formats run only after its bounds pass: a string its `maxLength` refuses is never read by its `regex`, and a list over its `maxItems` has none of its entries checked. Pair every `regex` with a tight `maxLength`, on a field and on a Json shape's string node alike: a regular expression that backtracks (`^(a+)+$`) can take seconds on a long string, and the length bound is what keeps it short. `oneOf` and the named formats need no such care.

## Json shapes

| Builder | Accepts |
|---|---|
| `AvZ.string()`, `AvZ.number()`, `AvZ.int()` (a safe integer), `AvZ.boolean()`, `AvZ.null()` | that scalar |
| `AvZ.literal(value)`, `AvZ.enum(["a", "b"])` | exactly that value, or one of the list |
| `AvZ.object({ … })` | an object with exactly these keys: another key is refused |
| `AvZ.optional(shape)` | inside `object` only: a key that may be left out |
| `AvZ.nullable(shape)` | the shape or `null` |
| `AvZ.array(item)`, `AvZ.tuple([a, b])` | a list, or a list of exactly these items |
| `AvZ.record(key, value)` | an object keyed by `AvZ.string()`, an `AvZ.enum` or a string `AvZ.literal` |
| `AvZ.union([a, b])`, `AvZ.discriminatedUnion("kind", [objectA, objectB])` | one of the options |

A `string`, `number`, `int` or `array` shape takes checks with `.check(…)`; an array takes `minItems`, `maxItems` and `uniqueItems` (no entry repeated, judged as JSON: object keys in any order are equal; a list field takes no `uniqueItems`). There is no `bigint` node: keep 64-bit amounts inside Json as strings. `AvZ.infer<typeof shape>` is the TypeScript type a shape describes.

```ts
// src/resources/post.resource.ts
import { defineResource } from "@aventara/core";
import { AvZ } from "@aventara/core/avz";
import { discovery } from "../generated/aventara/discovery.artifact.js";

type Model = typeof discovery.model;

const meta = AvZ.object({
  kind: AvZ.enum(["article", "video"]),
  tags: AvZ.array(AvZ.string().check(AvZ.maxLength(30))).check(AvZ.maxItems(10)),
  cover: AvZ.optional(AvZ.nullable(AvZ.string().check(AvZ.url()))),
});
export type PostMeta = AvZ.infer<typeof meta>;

export const post = defineResource<Model>()("Post", {
  fields: { meta: { definition: { json: meta } } },
});
```

A shape is checked on every write and types the generated client. Changing one changes the contract: run `aventara:prepare` and regenerate the frontend client.
````

### reference/config.md

````markdown
# Configuration reference

`aventaraConfig` in `src/aventara.config.ts` is one object `as const`, without `adapter`. Every name in it (Resource, field, operation) is checked against your model by TypeScript, again by `aventara-build` (in `aventara:prepare`) and again at startup.

## The tree

```text
root
  api            "/api": where the protocol is mounted (root only)
  mcp            "/mcp" or { path, authorization: { servers, resource?, audiences?, verify } }: turns MCP on (root only); verify(token) resolves the caller or null (any falsy value refuses), and what it resolves is ctx.$state.mcp.claims; set resource to the endpoint's public URL and an aud it returns must hold it (or an audiences entry), else 401; without resource no audience is checked and a warning says so
  adapter        joined in app.module.ts, never written here: await createPrismaAdapter({ ...adapter, client }) (root only)
  prebuilt       serverless and edge only, joined where the framework is created: aventaraContracts (root only); a stale file is not used (AVENTARA_PREBUILT_STALE)
  policy         { engine, principal }: a policy engine checks every client and agent request (root only)
  extensions     { access?, ward?, realtime? }: Aventara's products in fixed slots (root only); access is an access provider such as Aventara Access, its policy plus each request's state (not with policy, nor with the host's state option); a slot's observer runs after observers. A root access key is refused: it moved to extensions.access
  diagnostics    (d: AvDiagnostic) => void: the real error behind every A3xxx (root only)
  misuse         (e: AvMisuseEvent) => void: refused unreadable server-side input (root only)
  observers      [{ admit?, observe?, committed? }]: told about every operation, admit may refuse first (root only)
  observerHeaders  ["x-tenant"]: more request headers observers' admit is told beside the safe ones (user-agent, x-forwarded-for, forwarded, x-real-ip, origin, referer, content-type, content-length, accept, accept-language, aventara-request-id, aventara-protocol-version, aventara-contract-hash, host, x-forwarded-host, x-forwarded-proto, ward-challenge); any case; told verbatim; never authorization, cookie, cookie2, proxy-authorization or set-cookie (root only); headers only: principal and ctx.$state reach observers as they are
  application    overlay for your server code (framework.application, appTx, ctx calls)
  client         overlay for remote callers (HTTP, the generated client)
  agent          overlay for AI agents over MCP, plus extends: "client" | "application" | "root"
  -- the layer keys, at the root and in every overlay --
  exposed            true: exemptions hide; false: exemptions are all that is exposed
  exemptions         { resources: { <R>: true | { operations?, fields? } } }
  transactionsStyle  "interactive" | "server" | "none"   (see Transactions)
  limits             { maxListLimit, maxNestingDepth, maxTransactionOperations, maxTransactionWrites, maxBooleanNodes, maxJsonDepth, maxRequestBytes, maxAll, maxAllConcurrency }
  forceTransaction   true: every write of the layer runs as a one-step transaction (a read never does)
  pipelines          { guards, pipes, hooks: { before, after }, interceptors, filters, cache }   cache: find only, never in application or agent (see Caching reads)
  resources
    <Resource>
      managedElsewhere               root only: true when another service owns and migrates the table: read and joined, never written
      pipelines                      every operation of the Resource
      forceTransaction               true: every write of the Resource runs as a one-step transaction (a read never does)
      operations
        <family>                     find | create | update | delete | upsert
          pipelines                  every variant of the family
          forceTransaction           true: a plain call runs as a one-step transaction (needs transactionsStyle "interactive" or "server")
          <variant>                  e.g. create.one, find.many
            pipelines                that one operation (typed ctx.$args)
            forceTransaction
      transactions
        pipelines                    once per transaction with a top-level step on the Resource
      fields
        <field>
          definition                 root only: add a virtual field, or give a Json field its AvZ shape
          pipelines
            validators               AvZ checks
            pipes                    (value) => value
            compute                  { create, update, read }
            guards                   (value, ctx) => boolean
```

## How a layer combines with the root

| Key | Rule |
|---|---|
| `exposed` + `exemptions` | Narrowing only. An overlay starts from the root's view and can hide more, never bring back what the root hid. |
| `transactionsStyle` | Override: the overlay's value when present, else the root's. |
| `limits` | Override per limit. |
| `pipelines` (every level) | Additive: the root's stages run, then the overlay's. Nothing removes a stage. |
| `pipelines.cache` | Not additive: the most specific level wins (variant, family, Resource, layer); at one level the `client` layer's replaces the root's. |
| field `validators` | Additive. |
| field `compute` | Chained: the root's stage runs, then the overlay's, which receives the root's result as `value`. |
| field `definition` | Root only (`CONFIG_FORBIDDEN_IN_OVERLAY` in an overlay). |
| `managedElsewhere` | Root only (`CONFIG_FORBIDDEN_IN_OVERLAY` in an overlay). |
| `forceTransaction` | Override, the narrower setting wins: a Resource's value over the layer's, an overlay's over the root's, and `false` turns a wider `true` off. A family's or variant's `true` is never turned off by a wider level. A layer or Resource value forces writes only. Under an effective `transactionsStyle: "none"` in that layer a `true` anywhere is a startup error (`CONFIG_INVALID_VALUE`) and a type error; `"server"` allows it. To keep forced transactions while refusing client plans, set `client: { transactionsStyle: "server" }` (Transactions, below). |

An override wins when present, not when truthy (`false` overrides). An explicit `undefined` is refused: leave the key out. The `agent` layer narrows the layer it `extends` (default `"client"`).

## Exposure

| Value in `exemptions` | Under `exposed: true` (Omit) | Under `exposed: false` (Pick) |
|---|---|---|
| `true` | hide the entry and everything under it | expose the entry and everything under it |
| `false` | nothing (same as leaving it out) | nothing |
| a list | hide the listed entries one level down | expose only the listed entries |
| (a Resource's `fields`) | `"read"` or an object, never a list or `true`: `fields: { id: true, name: true }` (`CONFIG_INVALID_TYPE` otherwise) | the same |
| an object | go one level deeper | go one level deeper |
| `"read"` (a field, or a Resource's `fields`) | hide every read capability of the field (each field's, on `fields`); its writes stay | expose every read capability the layer above offers, and no write |

| Level | Names you can list |
|---|---|
| `operations` | `find`, `create`, `update`, `delete`, `upsert` |
| a family | `find`: `first`, `unique`, `many`, `count`; `create`: `one`, `many`, `count`; `update`: `first`, `unique`, `many`, `count`; `delete`: `first`, `unique`, `count`; `upsert`: `unique` |
| a scalar field | `select`, `filter`, `order`, `orderNulls`, `create`, `update` |
| a relation field | `select`, `include`, `filter`, `order`, `pagination`, `reducers`, `create`, `update` |
| `pagination` tokens | `limit`, `offset`, `cursor` page a to-many relation read in a `select` or `include`: the relation's options object is an item of the list, `include: ["category", { discounts: { orderBy: { createdAt: "desc" }, limit: 1 } }]`, and in a `select` the same object is a list item beside the field names. A list always pages, with no opt-out: a to-many relation a layer keeps readable keeps every token the adapter offers, and a layer that hides one (Omit) or leaves one out (Pick) is refused at startup with `CONFIG_INVALID_VALUE`, naming the layer, the Resource and the field. To take a relation away, hide the relation itself. A to-one relation takes none. `order` (`orderBy`) and `filter: ["nested"]` (`where`) are separate capabilities; `reducers` grants `$count` |
| `"read"` names | a scalar's `select`, `filter`, `order`, `orderNulls`; a relation's `select`, `include`, `filter`, `order`, `pagination`, `reducers` |
| a capability's tokens | `filter`: operators (`equals`, `in`, `contains`, …); `create`/`update`: directives (`$increment`, `$push`, …); relation `create`/`update`: `$create`, `$connect`, `$connectOrCreate`, `$disconnect`, `$set`, `$update`, `$delete`, `$upsert` |

Prisma has no `delete.many`. Common shapes:

- Write-only field: `fields: { passwordHash: "read" }`.
- Read-only for remote callers: `client.exemptions…fields: { likeCount: ["create", "update"] }`.
- Hide a Resource from remote callers: `client.exemptions.resources.AuditLog: true`. Hide the relations that point at it too, or startup fails with `COMPILER_DANGLING_RELATION`.
- Read-only Resource for remote callers (Pick): `client: { exposed: false, exemptions: { resources: { Category: { operations: { find: true }, fields: "read" } } } }`. `fields: "read"` names every field, relations included: expose the Resources its relations point at too (or name the fields instead, as an object: `fields: { id: true, name: true }`), or startup fails with `COMPILER_DANGLING_RELATION`. Under `exposed: false` a relation into it that you grant `$create`, `$connectOrCreate`, `$upsert` or `$update` is refused at startup (`COMPILER_READ_ONLY_NESTED_WRITE`), so let the relation only link (`author: { select: true, create: ["$connect"] }`).
- No nested write into a Resource the layer cannot write. The fields decide with the operations: no create operation and no field writable on create means no `$create`/`$connectOrCreate`/`$upsert` into it, the same on update for `$update`/`$upsert`; no delete operation means no `$delete`. Hiding only the create operation keeps nested creates ("created only through its parent"). Under `exposed: true` the relations into it lose those directives on their own (startup succeeds; the Contract and hash change; a directive sent anyway is `V1006`). Under `exposed: false` a grant of one (by `true`, the member, or naming it) fails startup with `COMPILER_READ_ONLY_NESTED_WRITE`: grant only the linking directives, `posts: { update: ["$connect", "$disconnect", "$set"] }`.
- A public client that reaches only what the frontend calls: `client: { exposed: false, exemptions: { resources: { Post: { operations: { find: ["many", "unique"] }, fields: { id: ["select", "filter"], title: ["select"] } } } } }`. A unique operation needs its identifier exposed with its `filter`, since a unique `where` filters on it (`COMPILER_MISSING_IDENTIFIER`); a field a layer may not filter on, a write-only secret say, is no identifier there.

A hidden field disappears from that layer's inputs, outputs, filters, ordering and the generated client. A client exemption changes the contract hash: regenerate the frontend client.

A field the root hides is in no Contract, so no stage on it ever runs. A server-owned reference (`ownerId`, filled by `compute.create`) must therefore be hidden from the `client` (and `agent`) layer, never at the root: hidden at the root, its compute stage would not run and a caller who writes the relation (`owner: { $connect }`) would set the owner. `createFramework` refuses a `compute.create`/`compute.update` stage, a field pipe, a guard or a validator on a field the root hides (`CONFIG_INVALID_VALUE`, at the stage's path in its layer). A `compute.read` stage on it is not refused: nothing reads the field.

## A model managed elsewhere

When another service owns a table and migrates it (Better Auth's `user`, say, or another service's schema in the same
database), mark its model `managedElsewhere: true` at the root. Aventara then reads it and joins through it, and no
standard operation writes it:

- it has no `create`, `update`, `delete` or `upsert`, and its fields take no write;
- a relation into it keeps only `$connect`/`$disconnect`, and only where your model holds the key (`authorId`);
- the client and agent layers leave it out, with every relation into it; your server code reads and joins it;
- a stage on one of its write families is refused at startup (`COMPILER_UNAVAILABLE_OPERATION`), and so is any
  `client.resources` or `agent.resources` entry for it (`COMPILER_UNKNOWN_RESOURCE`): nothing there would run;
- a delete whose `onDelete` would cascade into it or null its reference is refused at startup (`CONFIG_INVALID_VALUE`);
  hide that delete at the root or make the reference `onDelete: Restrict`;
- a create only the hidden relation could satisfy is refused (`COMPILER_HIDDEN_REQUIRED_FIELD`): expose the reference
  field.

Still yours: a key update follows the owner's foreign key (`ON UPDATE`), and `ctx.$sql` or a stage calling Prisma can
still write the table.

Keep Prisma from migrating it too: list it in `prisma.config.ts` as an external table (Prisma 7.10:
`experimental: { externalTables: true }`, `tables: { external: ["auth.user"] }`), and give the model its
`@@schema("auth")` when the owner keeps it in another PostgreSQL schema. If the owner's own `_prisma_migrations` table
sits in a schema your datasource lists, list it as external as well, or `prisma migrate` stops with
`migration persistence is not initialized`.

## Limits

| Limit | Default | Exceeded |
|---|---|---|
| `maxRequestBytes` | `1048576` | `A2010` |
| `maxNestingDepth` | `12` | `A2009` / `V1013` |
| `maxListLimit` | `250` | the largest page a `find.many` or a to-many relation (per parent) reads, and its page when it sends no `limit`: a larger `limit` is `A2009` / `V1014` |
| `maxTransactionOperations` | `20` | steps in one transaction plan, reads and `$sql` steps included: `A2009` / `V1014` (`POST /_all` is bound by `maxAll` instead, and is not atomic) |
| `maxTransactionWrites` | `20` | `create`/`update`/`upsert`/`delete` steps in one plan, each `$sql` step counted as a write: `A2009` / `V1014` |
| `maxBooleanNodes` | `50` | `A2009` / `V1015` |
| `maxJsonDepth` | `64` | `A2009` / `V1021` |
| `maxAll` | `10` | operations in one `POST /_all`: `A2009` / `V1014` (the generated client splits; in-process `all` ignores it) |
| `maxAllConcurrency` | `4` | operations of one set running at once; the rest wait (at least `1`) |

`POST /_all` is not a transaction: `maxAll` bounds it, not the two plan limits, and its writes do not roll back together.

`maxNestingDepth` counts every relation, nested write and `AND`/`OR`/`NOT` level of a request, and each `not` nested in a field's filter. `maxBooleanNodes` counts every key of every `where` in one request, in one tally: the root `where` (not on a `unique` operation), each returned relation's `where`, and each nested `$update`/`$delete` `where`, even one that names its row by a unique key alone. At the default `50`, an update naming 51 nested rows by `id` is refused: split it into calls in one transaction. The generated client's types know none of these limits: a call over one compiles and is refused at run time.

A policy's row conditions (an engine's `scopeOf` answer, a per-row field grant, an `exists` question) are held to the root's `maxNestingDepth`, `maxBooleanNodes` and `maxJsonDepth` too, never a layer's own. The engine is told these limits when the Framework is built (`hosted({ held, limits })`) and should refuse a rule over any of them there, so `createFramework` fails with the engine's error naming the rule. A condition an engine lets through is still checked when a request uses it, and answers that request `A3000`, while callers the rule does not cover are answered as usual.

## Policies: what a hidden row still reveals

A to-many relation leaves out the rows the caller may not read. A to-one relation cannot leave out its row, so a policy that hides the target row (a draft) and not the parent gives that row away three ways:

- Reading the relation (in `select` or `include`) refuses the whole read with `403 A4002`, not `null`, even when the relation is optional. A parent whose relation is empty answers `null`, so the difference shows that a hidden row is there.
- A filter `{ NOT: { loreEntry: null } }` matches the parent of a hidden row, so a `count` or a list tells the same.
- The reference field (`loreEntryId`) is a plain field: reading it returns the hidden row's id.

To close it, either govern the relation and its reference field together (the engine's `governed` list, then a field grant to the callers who may see them), so every read or filter of either is refused for the others, whatever is behind it; or rule the target readable wherever the parent is. To list the links for everyone, read them from the to-many side (`LoreEntry.races`), which leaves unreadable rows out. With Aventara Access, its skill has the rules for both.

## Transactions

| `transactionsStyle` | The server opens transactions (`forceTransaction`, a policy-checked write, `ctx.$transaction`) | Callers send plans (`/_transactions`, `avClient.transaction`, `framework.transaction`) |
|---|---|---|
| `"interactive"` (the adapter's default) | yes | yes |
| `"server"` | yes | no: no `/_transactions` route, no generated `tx`, a plan answers `404 A2002` |
| `"none"` | no: `forceTransaction` is a startup error | no |

To keep remote callers from sending multi-step plans while forced writes still run atomically, set `client: { transactionsStyle: "server" }`. Keep each invariant in a `before` hook of the forced operation, inside its transaction; a guard runs before `BEGIN`.

## Caching reads

A read with a `cache` stage is also served as a `GET` the browser, or a CDN, may keep for `maxAge` seconds; the generated client sends it that way. Without one, every read is a `POST` and nothing caches it.

```ts
// src/resources/post.resource.ts
import { cache, defineResource } from "@aventara/core";
import { discovery } from "../generated/aventara/discovery.artifact.js";

type Model = typeof discovery.model;

export const post = defineResource<Model>()("Post", {
  // Post.find.unique, .first, .count: each caller's own browser keeps its answer.
  pipelines: { cache: cache({ for: "user", maxAge: 30 }) },
  operations: {
    // Post.find.many: anonymous callers share one answer a CDN may keep.
    find: { many: { pipelines: { cache: cache({ for: "anonymous", maxAge: 60 }) } } },
  },
});
```

- `cache({ for, maxAge })` is data, not a function that runs. Always write `for`, and write it first, even for the default `"user"`: it is the promise the read makes, and nothing checks it. This is the one exception to writing only what changes behaviour (SKILL.md rule 16).
- `maxAge` is whole seconds.
- Where: `pipelines.cache` at the root or the `client` layer (every find), a Resource (every find of it), its `find` family, or one `find` variant. Anywhere else (a write family or variant, `transactions`, the `application` or `agent` layer) fails startup with `CONFIG_INVALID_VALUE` at its path.
- Precedence: the most specific level wins (variant, family, Resource, layer); at one level the `client` layer's stage replaces the root's. It never adds up.
- A module that also imports React's `cache` (Next.js) imports ours as `import { cache as avCache } from "@aventara/core"`.
- Adding, changing or removing a stage changes the contract hash: regenerate the frontend client.

| `for` | Promise | A `200` carries |
|---|---|---|
| `"user"` (default) | The answer is this caller's own. | `Cache-Control: private, max-age=…`, `Vary: Authorization, Cookie` |
| `"anonymous"` | Every anonymous caller gets the same answer. | `public` to an anonymous caller (a CDN may keep it), `private` to a signed-in one; `Vary: Authorization, Cookie` |
| `"everyone"` | Every caller gets the same answer. | `Cache-Control: public, max-age=…`: a CDN hands it to anyone |

Pick the narrowest true one. `"everyone"` only when nothing makes the answer differ by caller: no guard, pipe, compute or policy that reads the caller, or a CDN serves one caller's answer to all. Anonymous means: with a policy, the principal it derives is `null`/`undefined`; without one, no `Cookie` and no `Authorization` header. Callers who sign in with a header of their own (`X-Api-Key`) need a policy, or no `"anonymous"`/`"everyone"`.

Also: the arguments land in the URL (server and proxy logs, history), so never cache a read whose arguments are secret; prefetches run the read and its stages; Aventara keeps no server-side copy; a stage tells the two routes apart by `ctx.$transport.method` (`"GET"` or `"POST"`). Behind a CDN: honor `Vary` (or bypass on `Cookie`/`Authorization`) and keep `Set-Cookie` off `GET <api>/_resources/…`.

## Fields

- Add a virtual field at the root: `definition: { type: { scalar: "string" }, nullable: false, list: false, lifecycle: ["VIRTUAL"], capabilities: { select: true } }` plus a `compute.read` stage. A write-only virtual input says `capabilities: { select: false, create: [], update: [] }`; with `nullable: false` a create must send it (`A2004`, `V1000`, and the client types require it) unless a `compute.create` fills it.
- Type a `Json` column: `definition: { json: AvZ.object({ … }) }`; every write is checked against it and the client types follow it. Every check and shape builder: `reference/avz.md`.
- A `compute.create` stage makes its field optional on create, and must return a value when the caller sent none.
- A `compute.read` stage with no `dependsOn` declares no field it reads, so it computes from the same inputs for every row: such a value usually belongs in response metadata or `ctx.$state`, not in a field.

## Scalars

| Prisma type | In your code (`framework.application`, stages) | On the wire (HTTP, `framework.client`) |
|---|---|---|
| `DateTime` | `Date` | ISO-8601 UTC string |
| `BigInt` | `bigint` | base-10 string; a JSON number is refused (`V1001`) |
| `Decimal` | `AvDecimal` (from `@aventara/core`; holds the digits, does no arithmetic) | decimal string |
| `Bytes` | `Uint8Array` | base64 |
| `Float` | `number`, `Infinity`, `-Infinity` and `NaN` included | a JSON number; `Infinity`, `-Infinity` and `NaN` as the strings `"Infinity"`, `"-Infinity"`, `"NaN"` |

- A validator bound is written in the field's own type: `AvZ.gte(0n)` on a `BigInt`, a `Date` on a `DateTime`.
- An `AvZ` Json shape has no `bigint` node, and `AvZ.int()` is a safe integer only: keep 64-bit amounts inside Json as strings.
- `bigint` and `Date` are not JSON-serializable: a Nest controller that returns a server-side result holding one answers `500`. Convert first (`value.toString()`, `date.toISOString()`).
- On SQLite a `Decimal` is a 64-bit float (15 significant digits); use `BigInt` minor units for money there.
- On SQLite a `Float` `NaN` is stored as NULL: refused on a required column, stored as NULL on a nullable one, and `equals: NaN` or `not: NaN` matches no row.
- One kind of non-finite `Float` per operation (Prisma 7): two different ones among `Infinity`, `-Infinity` and `NaN` in one operation (two fields, two rows of a `create.many`, `data` beside `where`, two `OR` branches, `gt` beside `lt`) are refused with `422 A2004` (`V1004`), because Prisma 7 would send all of them as the first. The same value repeated, one `in` list holding several, and separate operations or plan steps work.
- `framework.client` takes wire values: a `Float` `Infinity` is the string `"Infinity"` there, and the number is refused (`V1003`).

## The adapter's options and the database

Transaction options belong to the adapter, never to `aventaraConfig`: `createPrismaAdapter({ ...adapter, client, transactionOptions: { maxWait, timeout, isolationLevel } })`. Prisma's defaults are `maxWait` 2000 ms and `timeout` 5000 ms: keep slow work (a printer, a network call) out of a transaction's hooks, or raise `timeout`. `driver` must name the driver adapter the Prisma client was built with (`@prisma/adapter-better-sqlite3`, `@prisma/adapter-pg` or `@prisma/adapter-d1`); another one throws in `createPrismaAdapter`.

To switch the database (SQLite to PostgreSQL, say) or the driver, change these together, then run `aventara:prepare`:

- the schema's `datasource` `provider`, and `DATABASE_URL` in `.env` (and in every deployment) to the new database's URL;
- `prisma/migrations/`: Prisma writes migrations for one provider, which `migration_lock.toml` records, and `migrate` refuses another. Start a new history for the new database (move the old folder aside, then `prisma migrate dev`) rather than reusing the old one;
- `describePrismaAdapter({ provider, driver })` in the adapter's description file: `provider` is `"sqlite"` or `"postgresql"`, `driver` the matching driver adapter package;
- the Prisma client's own driver adapter (`src/prisma.service.ts`, or `src/prisma.ts` in Next.js), and the installed `@prisma/adapter-…` package;
- the `aventara:prepare` script's `aventara-prisma7-generate --provider … --driver …` flags. Moving the schema or Prisma's client `output` changes its `--schema` or `--client` the same way.

| | SQLite | PostgreSQL |
|---|---|---|
| `isolationLevel` | `Serializable` only | every level but `Snapshot` |
| String `mode` | `"default"` only (case-insensitive for ASCII) | `"default"`, `"sensitive"`, `"insensitive"` |
| Json filters | no `path` | `path` |
| Connections | one, shared by every request (see the Transactions page of the docs) | a pool |

On SQLite (`@prisma/adapter-better-sqlite3`) an open transaction holds the one connection, so a plain operation or `ctx.$sql` outside a transaction runs in a transaction of its own and waits for it to end: past `maxWait` it answers `A3002`, and `timeout` bounds it too. A plain call made inside a transaction's async context (a stage calling the root `framework` instead of its `ctx`) joins that transaction and warns `AVENTARA_PRISMA_SQLITE_TRANSACTION_JOINED`: call through `ctx` instead.

## Startup

A wrong configuration throws one `AvConstructionError` before the server listens: `stage` (`configuration`, `discovery` or `contract-compilation`) and `diagnostics`, each `{ code, path, message, docs }`. `path` names the key; `reference/errors.md` explains each code.
````

### reference/stages.md

````markdown
# Stages reference

## The stages

| Stage | Key | Receives | Sees | Returns |
|---|---|---|---|---|
| Guard | `guards` | `(ctx)` | `$args`: the call as sent | `true`/`undefined` to allow, `false` to deny (`A4001`); or throw an `AvError` |
| Pipe | `pipes` | `(args, ctx)` | `args` = `$args`: the call as the pipes so far left it | new arguments, or `undefined` to keep them; the only stage that changes arguments |
| Hook | `hooks.before`, `hooks.after` | before `(ctx)`; after `(result, ctx)` | `$args`: the call; `$write` (create, update, upsert): what is written; after hooks of a single-row write also `$written`, the row's identifiers | before: nothing, or on `create.one`, `update.first`, `update.unique` `{ data: { … } }` to set fields of the row; after: nothing, or on `create.one`, `update.first`, `update.unique`, `upsert.unique` `{ result: { … } }` to answer the values the hook changed |
| Interceptor | `interceptors` | `(ctx, next)` | `$args`; `$write` as it was when it entered | the result of `next()`, called exactly once |
| Filter | `filters` | `(error, ctx)` | `$args`; `$write` when the failure came after write compute | an `AvError` to answer with, or `undefined` to pass it on |
| Validators (field) | `fields.<f>.pipelines.validators` | `AvZ` checks | the value | data, part of the contract |
| Field pipe | `fields.<f>.pipelines.pipes` | `(value)` | the sent value; no `ctx` | the new value, or `undefined` to keep it |
| Compute (field) | `fields.<f>.pipelines.compute` | `create`/`update`: `({ field, value, data, ctx })`; `read`: `({ field, value, record, ctx })`, or `{ dependsOn, compute }` around it to name the stored fields it reads | `data`: this record of the write, built so far (earlier compute stages' values in it); `ctx.$args`: the call, the caller's own values; `record`: the row as read | the field's value, typed by the field, or `undefined` to keep the current one |
| Field write guard | `fields.<f>.pipelines.guards` | `(value, ctx)` | the sent value; `$args` as for guards | `false` refuses when the caller sends the field |

A relation field takes write guards only. Stage types to annotate with: `AvGuard`, `AvPipe`, `AvBeforeHook`, `AvAfterHook`, `AvInterceptor`, `AvFilter`, `AvFieldPipe`, `AvFieldGuard`, `AvComputeCreate`, `AvComputeUpdate`, `AvComputeRead`, and `AvTransactionGuard`, `AvTransactionPipe`, `AvTransactionBeforeHook`, `AvTransactionAfterHook`, `AvTransactionInterceptor`, `AvTransactionFilter`. Pass your model (`AvAfterHook<Model>`, `type Model = typeof discovery.model`) when the stage calls `ctx.<Resource>`. Such a stage, declared once and registered on several operations, reads `ctx.$args`, `ctx.$write` and `ctx.$written` as `unknown`: they are typed where a stage is written on one variant. Share the logic, not the stage: a function over `ctx: AvContext<Model>` and the values it needs, called from a one-line hook on each variant (`reference/recipes.md`, One after hook on two operations). A compute stage's type also takes the field's value type: `AvComputeCreate<Model, string>` for a string field, `AvComputeUpdate<Model, number>` for an int one. `AvComputeCreate` or `AvComputeCreate<Model>` alone returns `unknown`, which no field takes.

## Levels

| Level | Key | Runs for |
|---|---|---|
| Layer | `pipelines` | every operation of the layer |
| Resource | `resources.<R>.pipelines` | every operation of R |
| Family | `resources.<R>.operations.<family>.pipelines` | every variant of the family |
| Variant | `resources.<R>.operations.<family>.<variant>.pipelines` | that operation; `ctx.$args`, `ctx.$write` and `ctx.$written` are typed |
| Field | `resources.<R>.fields.<f>.pipelines` | field f's value |
| Resource transactions | `resources.<R>.transactions.pipelines` | once per transaction with a top-level step on R |

The root's stages run for every origin; an overlay's only for its own (`ctx.$origin`: `"application"`, `"client"` or `"agent"`). Register a stage once, at the outermost level it applies to: a root stage copied into an overlay runs twice. Registering a stage does not expose an operation.

## Order

```text
framework validation (required create fields included, top level and nested; a field compute.create fills is not required yet)
-> policy admission   only with a policy: may this action run, on which rows and fields; before any guard, never filtered
-> guards       layer -> Resource -> family -> variant (root, then overlay, at each), then field write guards,
                then each nested write target's Resource and family guards and field write guards
-> pipes        the same levels, then field pipes, then nested targets' field pipes
-> validators   field validators and Json shapes on every value the caller sent, a field with a compute stage included (A2004),
                top level then nested targets'
-> compute      create or update (write compute), then nested targets'                 ctx.$write exists from here
-> re-check     Aventara's own checks on the pipe and compute output, top level and nested targets' in one pass (A3004, A3000),
                then validators and Json shapes on the values compute set or changed, top level then nested targets' (A2004),
                then the root's validators on a value compute or a pipe set in a field the caller's layer hides (A3000)
-> policy write check (pass 1)   only with a policy: the checks on compute's output, the row read as it is; never filtered
-> interceptors enter, outer to inner                                                   each told ctx.$write as it stands
-> hooks.before  outer to inner; a returned { data } is merged into ctx.$write.data and re-checked as compute's output is
-> policy write check (pass 2)   only when a hook's { data } changed ctx.$write: the same checks on it, against pass 1's row
-> operation    one adapter call, then compute read on the returned rows
-> hooks.after                                                                          ctx.$written on a single-row write
-> interceptors unwind
-> output validation, then the response
on a failure after validation: filters, inner to outer; the first that handles it wins
```

An interceptor that returns rows it built itself (`rows.map((row) => ({ ...row }))`) owns their values: a `Float` there must be finite, or the call answers `500 A3000`. A stored `Infinity`, `-Infinity` or `NaN` passes only in the rows `next()` returned, unchanged where it stands; change another field of those rows in place instead of copying them.

With a policy, one request changes a given record in one place: two nested entries that may change the same record answer `A2004` (`V1012` at the second one), and so do two `$connectOrCreate` of one new record. Name each record once, every one by the same unique key (`id`). Save a whole list as `{ $delete: { where: { id: { notIn: keep } } }, $upsert: [{ where: { id }, create, update }] }`. Send any other second change as its own step of one transaction.

A call refused by policy admission, a guard, the re-check, a validator or the policy write check's pass 1 runs no interceptor and no hook. A refusal of pass 2, or of a before hook's values, is the call's answer whatever an interceptor or a filter makes of it, with pass 1's code. With a policy, so is any failure of the write itself, since part of it may stand: an interceptor sees the error and cannot answer for it, a conflict (`A2008`) included. A `unique` operation that matches no row fails at the operation (`AvNotFoundError`, `A2003`); no `after` hook runs.

With `forceTransaction` (or as a step of a transaction plan), framework validation, policy admission, guards, pipes and the validators of every literal value the caller sent run before the transaction; a refusal there opens nothing. Then: `BEGIN -> the Resource's transaction stages -> validators of $ref values (and of what a transaction pipe changed) -> write compute -> re-check (values compute set or changed) -> policy write check (pass 1) -> interceptors -> hooks.before -> pass 2 (a hook's values) -> adapter call -> hooks.after -> interceptors -> output validation -> COMMIT`. A refusal inside, an output that fails output validation (`A3000`) included, rolls the transaction back. The hooks' `ctx` calls and `ctx.$sql` join it; the guards' and pipes' calls do not. So a guard's database check can be stale by the time the write commits (check-then-act): re-check a rule that must hold at commit in `hooks.before` or a transaction stage. `forceTransaction` needs transactions: under an effective `transactionsStyle: "none"` it is a startup error (`CONFIG_INVALID_VALUE`). Besides a family or variant, `forceTransaction: true` may be set on a layer (`forceTransaction`, every write of that layer) or a Resource (`resources.<R>.forceTransaction`, every write of it; a read is never forced this way). An explicit value wins like `limits`: the Resource's over the layer's, an overlay's over the root's, so `forceTransaction: false` turns a wider `true` off. A family's or variant's `true` is not turned off by them.

## The pipeline's values

| Name | What it is | Where |
|---|---|---|
| `ctx.$args` | the call: the arguments as the caller sent them and the pipes shaped them. Never compute output, never a before hook's values | every operation stage, compute included |
| `ctx.$write` | what the write writes: `$args` after write compute and the values `before` hooks returned, exactly what the adapter is handed, shaped as `$args` | create, update, upsert: interceptors (as they entered), `hooks.before` (with earlier hooks' values), `hooks.after`, filters after compute |
| compute's `data` | this record of `$write`, built so far | write compute |
| `ctx.$written` | the written row's identifiers (`{ id }`), whatever the caller selected; `undefined` when a `first` write matched nothing | `hooks.after` of `create.one`, `update.first`/`unique`, `upsert.unique`, `delete.first`/`unique` |
| `result` | the answer: the caller's `select`, read compute applied, with earlier after hooks' `{ result }` merged in | `hooks.after`'s first parameter, what `next()` resolves |
| `ctx.$plan` | the transaction plan | Resource transaction stages |

```ts
// src/resources/post.resource.ts
import { AvError, defineResource } from "@aventara/core";
import { discovery } from "../generated/aventara/discovery.artifact.js";

type Model = typeof discovery.model;

export const post = defineResource<Model>()("Post", {
  fields: {
    // `data` is this record as built so far; the caller's own values are `ctx.$args`.
    slug: { pipelines: { compute: { create: ({ data }) => String(data.title).toLowerCase() } } },
  },
  operations: {
    create: {
      one: {
        pipelines: {
          hooks: {
            // A BEFORE ROW trigger: set a field of the row being written.
            before: [(ctx) => ({ data: { status: ctx.$write.data.published === true ? "LIVE" : "DRAFT" } })],
            after: [
              async (_result, ctx) => {
                // The created row's id, even when the caller did not select it.
                await ctx.Post.update.unique({ where: { id: ctx.$written.id }, data: { views: 0 }, select: ["id"] });
                // What the hook changed, merged into the caller's answer: no second read.
                return { result: { views: 0 } };
              },
            ],
          },
        },
      },
    },
    update: {
      unique: {
        pipelines: {
          hooks: {
            before: [
              (ctx) => {
                // What the caller asked for (`$args`), and what will be written (`$write`).
                if (ctx.$args.data.published === false && ctx.$write.data.title === undefined) {
                  throw new AvError("A2004", "Send a title when you unpublish.");
                }
              },
            ],
          },
        },
      },
    },
  },
});
```

- A before hook's `{ data }` holds the row's own scalar fields only, no relation or nested write. Hooks run in stage order (layer, Resource, family, variant; root, then overlay at each): a later hook's value replaces an earlier one's, and every hook's replaces write compute's. The values are judged as compute's are: the field validators (`A2004`), the root's on a hidden field (`A3000`), Aventara's own checks (`A3004`), then the policy write check's pass 2: the policy's rules, not the caller's field write grants, as for compute. They may set any writable scalar, identifiers included, as pipes and compute may (setting the primary key moves the row). Any other return, or a value on another operation, answers `A3004`.
- An after hook's `{ result }` is merged into the answer, so a hook that changed the row hands back the new values. The merge goes through relations only: a to-one relation recurses into the row the answer holds (a value for a relation read as `null` or not read, or one naming another row's identifier, answers `A3004`), and a to-many relation is a list whose elements each name the related row's identifier and are merged into the answer's element with that identifier (an element without it answers `A3004`; one the answer does not hold is dropped). The related rows' identifiers are read with the write whatever the caller selected. In a `$count` relation (`{ data, count }`) the elements are matched in `data` and `count` stays as read; return a plain list, never the envelope. Every other value replaces whole (a Json, a `Date`, bytes, a decimal), `null` sets null and a key left out keeps its value. The merged answer is then projected to the caller's `select`/`include` and the layer's exposure, and read compute runs on it: a field the caller did not select, or the layer hides, never reaches the caller. A policy's per-row read checks are not run again on the merged values: return only values the caller may read. An after hook is for side effects, not for rows the caller needs: a to-many row the answer did not hold is dropped, so create it with a nested `$create` in the write or as a plan step, where the answer carries it. Hooks run inner to outer (variant, family, Resource, layer); a later hook's result is merged over an earlier one's, and each hook is told the answer as merged so far. A value its field does not take, a result on a write that matched no row (`update.first` answering `null`), anything else a hook returns, or a result on another operation (a delete, a bulk write, a read) answers `A3004`. Without a transaction the write has committed by then: put the hook under `forceTransaction` so a refusal rolls it back.

## Which stage

Ask what the code needs to know, and when.

- **Only the request** (who calls, which operation, what was sent): a guard. It runs before `BEGIN`, and its `ctx` calls do not join the transaction.
- **Stored rows that must still hold at commit** (a ticket still open): `hooks.before` under `forceTransaction: true` (below).
- **A figure the operation computes or writes** (a recomputed total, the new row's id): an `after` hook under `forceTransaction: true`, before `COMMIT`; a throw rolls the write back, and `details` can carry the figure. When the figure is settled only after several steps, or another step can still change it, use the Resource's transaction `after` hook (`resources.<R>.transactions.pipelines.hooks.after`), which runs after every step and is told every step's answer.
- **Wrapping the execution** (timing, `try`/`catch`, `AsyncLocalStorage`, a cached or different answer): an interceptor. `next()` runs once, so it cannot retry: a second call answers `A3000`, a step's own interceptor inside a transaction included; a Resource transaction interceptor's (`resources.<R>.transactions.pipelines.interceptors`) answers `A3002` and the whole transaction rolls back.
- **Turning an error into the caller's answer**: a filter. It returns an `AvError` or passes the error on; it never turns a failure into a success.
- **The whole plan** (at most one delete per plan): a Resource transaction guard.

Where each one runs, in a plan or a `forceTransaction` call: a step's guards, pipes and validators (on the values as sent) run before `BEGIN`, so their refusal opens nothing and a `ctx` write they make commits on its own. Its interceptors and hooks run inside the transaction, before `COMMIT`, and a filter answering an error from there runs before `ROLLBACK`. A Resource's transaction stages (`resources.<R>.transactions.pipelines`) all run inside it, their guards and pipes after `BEGIN`, their `after` hooks once every step has run, before `COMMIT`.

`forceTransaction: true` goes on a variant, a family, a Resource (`resources.<R>.forceTransaction`) or a layer (`forceTransaction`); on a Resource or a layer it forces every write there, never a read. A Resource's or an overlay's explicit `false` narrows a wider `true` (the Resource's over the layer's, an overlay's over the root's); a family's or variant's `true` always forces.

Not this: a trial `ctx.$transaction` in a guard that runs the writes, reads the figure and throws to roll back, only to learn the figure before the real call. Its calls are raw (none of your hooks, interceptors or transaction stages run in it, so its figure can differ from the real one), another request can change the rows between its rollback and the real write, the work runs twice, and a trial that commits by mistake keeps its writes and costs the request its `A2013`. Let the real transaction compute the figure and check it in an `after` hook before `COMMIT`.

### An approval that depends on a figure the server computes

When a manager's approval or a limit depends on an amount the server recomputes (a settled total, a discount), the server's figure decides, never one the caller sends, and no call probes for it first:

1. The first call carries no approval. The check, an `after` hook (or a `hooks.before` that recomputes) under `forceTransaction: true`, or the Resource's transaction `after` hook, finds the amount needs approval and throws `new AvError("A4002", { message: "This needs a manager's approval.", details: { amountMinor: String(amountMinor) } })`. The transaction rolls back: nothing is written and nothing is consumed.
2. The caller reads the amount from `error.cause.details`, gets an approval for exactly that amount, and sends the call again with it (a header a guard reads from `ctx.$transport`, or what the host's `state` puts in `ctx.$state`).
3. The retried call carries the approval. A guard may read it (a `ctx.$transport` header or `ctx.$state`) and refuse a malformed one early, but it does not consume it: a guard's write commits before `BEGIN`, so a later rollback would still spend it.
4. Inside the transaction the same check recomputes the amount. An amount that no longer needs approval passes without one. When it does need one, the check consumes the approval with a compare-and-set `ctx` write (`reference/recipes.md`, Compare-and-set), such as `update.first` with `where: { id, usedAt: null, amountMinor }` and `data: { usedAt: … }`. A miss (`null`) means the approval is spent or was given for another amount: refuse again with the current amount in `details`. The consume joins the transaction, so the approval is spent only if the write commits: a refusal, an `A2013` or any rollback leaves it unspent, and a caller retrying after `A2013` still holds it. A concurrent second use waits (PostgreSQL: on the row; SQLite: for the connection), then misses; under a stricter isolation it answers `A2013`, and on SQLite past `maxWait` `A3002`, with the approval unspent either way.

If the approval lives in a system that cannot join the transaction (an auth service's own store), consuming it in a guard is the only option. Then it stays spent whatever the transaction does, and a retry after any failure, `A2013` included, needs a new approval.

## Request rules versus row rules

- **A guard checks the request:** may this caller do this operation (role, origin, tenant), and is the call well formed. It runs before the transaction, sees a plan step's `$ref`s unresolved in `ctx.$args`, and is cheap and early.
- **`hooks.before` checks the row:** any rule that depends on stored state (a status transition, "the base unit cannot be edited", stock not negative). It runs inside the transaction under `forceTransaction` or in a plan, just before the write, with `ctx.$args`' references resolved and no step of the request between the check and the write. It is the BEFORE ROW trigger. Two concurrent transactions can still both pass it under the database's default isolation: for a value two requests race on, use compare-and-set (`reference/recipes.md`).
- A guard may refuse early on stored state as an optimization, but it is never the authority: the same rule must hold in `hooks.before`.
- An update guard cannot pass `ctx.$args.where` to a `ctx` find: in a plan, `where.id` may be a `$ref` (`TS2322` is correct). Do the lookup in `hooks.before`, where `ctx.$args.where` is resolved:

```ts
// src/resources/ticket.resource.ts
import { AvError, defineResource } from "@aventara/core";
import { discovery } from "../generated/aventara/discovery.artifact.js";

type Model = typeof discovery.model;

export const ticket = defineResource<Model>()("Ticket", {
  operations: {
    update: {
      unique: {
        forceTransaction: true,
        pipelines: {
          hooks: {
            before: [
              async (ctx) => {
                // Inside the transaction, references resolved: a value, never a `$ref`.
                const stored = await ctx.Ticket.find.unique({ where: ctx.$args.where, select: ["status"] });
                if (stored.status === "CLOSED") throw new AvError("A4002", "A closed ticket stays closed.");
              },
            ],
          },
        },
      },
    },
  },
});
```

## Resource transaction stages

`resources.<R>.transactions.pipelines` takes every stage kind and runs once per transaction (a plan, or a `forceTransaction` call) that has a top-level step on R, after `BEGIN`. `ctx.$plan` is the plan, frozen: each step `{ resource, family, variant, args }` or `{ sql }`; there is no `ctx.$operation`. A transaction pipe may change a step's `args`, never the steps (`A3004`). There is no layer-wide transaction stage: put it on each Resource it guards. A nested write's target is not touched.

```ts
import type { AvTransactionGuard } from "@aventara/core";

// A client plan may delete at most one post.
export const onePostDeletePerPlan: AvTransactionGuard = (ctx) =>
  ctx.$origin === "application" ||
  ctx.$plan.filter((step) => step.resource === "Post" && step.family === "delete").length <= 1;

// resources: { Post: { transactions: { pipelines: { guards: [onePostDeletePerPlan] } } } }
```

## Rules that are easy to miss

- `ctx` calls (`ctx.<Resource>.<family>.<variant>(args)`) are raw: validation, field pipes, compute and validators run; guards, pipes, hooks, interceptors, filters and transaction stages do not. They are application-origin: the `application` overlay's exposure applies, the `client` overlay's does not. They resolve data directly and throw the `AvError` subclass of a failure. A `ctx` create need not write a field the root's or the `application` overlay's `compute.create` fills: the generated types state those fields (run `aventara:prepare` after changing compute); a field only the `client` or `agent` overlay computes is still required. A compute stage that runs for a `ctx` call is told that call: its `ctx.$args` and `ctx.$operation` are the raw call's own arguments and operation (a hook's `ctx.<Resource>.create.one(args)` runs that Resource's compute with `args`), never the request the hook runs in.
- A stage's `ctx` reads and its typed `ctx.$args` know the root's definitions through the same generated file (`config-facts.generated.ts`): a Json field the root shapes reads as its shape (a write takes it read-only, so a frozen value fits), and the `VIRTUAL` inputs the root adds are in a variant's `ctx.$args.data` (`ctx.$args.data.tenderedMinor`). A `ctx` create must write a non-null added input the `ctx` call can create, as any caller must.
- In a transaction plan, a step's guards, pipes and filters run before its `$ref` values are resolved: in their `ctx.$args` a field that can take a reference is the value or an `AvTransactionReference` (`string | AvTransactionReference<string>`), so narrow it (`typeof title === "string"`) first. Hooks and interceptors run after the references are resolved, in a plan and in a plain call alike: their `ctx.$args` and `ctx.$write` hold values (`ctx.$args.data.tenderedMinor` is a `bigint` there).
- `ctx.$args` is the call, never compute output: a field `compute.create` fills is `T | undefined` in it, at every stage. Read what is written, compute's values and the before hooks' included, from `ctx.$write` (`ctx.$write.data.slug`). In compute, `data` is the record as built so far; read the caller's own value from `ctx.$args`.
- `ctx.$written` is in `after` hooks of single-row writes only. Its fields are read with the write and left out of the answer, so the caller's `select` is answered as sent.
- `ctx.$args` is frozen. A pipe returns new arguments; an `after` hook gets a frozen result and returns `{ result }` to change it. To answer with an entirely different result, use an interceptor. A `Date` or bytes value cannot be frozen, so each stage gets its own copy: changing one in place changes nothing another stage sees, what is written or what the caller receives.
- ``await ctx.$sql<Row>`select id from "Post" where "authorId" = ${userId}` `` is a tagged template: each `${…}` is bound as a parameter, never spliced into the text. It resolves the rows as `Row[]` and runs in the current transaction (outside one, as a plain statement).
- `await ctx.$transaction(async (tx) => { … })` runs the work in a transaction, `tx` being this `ctx` bound to it, and resolves what the work resolves; a throw rolls it back. Inside an open transaction it joins it.
- `A2013` (`AvConflictError`) promises the caller that nothing was saved and the request may be sent again. A request never answers it once one of its writes through `ctx` has committed outside the transaction its failure rolls back: the write of an operation without `forceTransaction`, or a `ctx` call, `ctx.$sql` statement or `ctx.$transaction` run outside any transaction (a guard's or pipe's `ctx` write included, which commits before a forced operation's transaction opens). Every such `ctx.$sql` statement counts, even a read: read through `ctx.<Resource>.find` to keep `A2013`. A bulk update or delete that matched no row wrote nothing and does not count. A failed write whose outcome is unknown counts too, even when your stage catches the failure and carries on: a `ctx` call or `ctx.$sql` statement outside any transaction that fails `A3001` or `A3002` (an error the Adapter did not classify, or a failure of the Adapter's own transaction around the call, such as a timeout, a lost connection or an expired transaction; counted even when it wrote nothing), or a `ctx.$transaction` whose work resolved and whose `COMMIT` failed (`A3002`). A refusal the Adapter classified (such as `A2008`), a `ctx.$transaction` whose work threw and a `ctx.$transaction` that never opened wrote nothing. A `ctx` write that has started and not yet settled (one not awaited, as beside a failing call in `Promise.all`) counts too, since it may yet commit. The check runs when a filter returns `A2013`, when a failure no filter handled is answered, and once more when the request's answer is fixed: the call (or plan) has run its filters and, under `forceTransaction`, its rollback, and returns. From then on no `ctx` call of the request runs (next rule). A filter's `A2013` then handles nothing, the failure answers `A3001`, and the diagnostics sink gets a note saying why. To keep a busy database retryable when hooks write, set `forceTransaction: true`: the hooks' `ctx` writes join the operation's transaction and roll back with it. The guarantee covers writes through `ctx` only: a write made through `framework.application` or `framework.transaction` inside a stage is a request of its own, is not counted, and `A2013` can still be answered after it, with or without `forceTransaction`. Write through `ctx`.
- A stage's `ctx` belongs to its request. A `ctx` call (`ctx.<Resource>.<family>.<variant>()`, `ctx.$sql`, `ctx.$transaction`) made after the request's answer is fixed is refused: it runs nothing, code that awaits it gets `AvInternalError` (`A3000`), and the diagnostics sink gets the reason (an operation diagnostic naming the call, or for `ctx.$sql` and `ctx.$transaction` a transaction one). The framework's own refused promise is already marked handled, so a bare `void ctx.Audit.create.one(…)` leaves only the diagnostic; an async function of yours that awaits the call rejects with the `A3000`, and that rejection is yours to catch. The `tx` a `ctx.$transaction` hands its work is refused the same way once that work has settled. A call already under way at that moment runs on and counts as above, a `ctx.$transaction` included: its work runs to its end and commits. So a fire-and-forget audit through `ctx` that awaits anything before its write (`void audit(ctx)`, a `setTimeout`) writes nothing: await it in an `after` hook, where it commits with the request (inside its transaction under `forceTransaction`), or make it through `framework.application`, a request of its own that the answer does not wait for. `framework.application` and `framework.transaction` are never refused this way.
- `ctx.$transport` is set only for a remote call over HTTP: `method` and `headers`, with lower-cased header names (`ctx.$transport?.headers["x-request-source"]`). Server code's calls have none. Who the caller is belongs in `ctx.$state`, seeded once by the host's `state`.
- `ctx.$state` is the only thing a stage writes in place: one object per request, shared by every stage and inherited by `ctx` calls. Compute can read it, not write it.
- `compute.read` gets the row (`record`) frozen, with its own copy of each `Date` or bytes value: return the field's value. Writing into `record` throws and answers `A3000`; the answer is built from the row as read.
- A compute stage's return is typed by its field: a discovered field by its model type, an added `VIRTUAL` field by its `definition`, a Json field the root shapes by its shape and any other Json field as any JSON value. The added field's type and the shape come from `src/generated/aventara/config-facts.generated.ts`, which `aventara:prepare` writes: run it after changing a `definition`. A Decimal is an `AvDecimal`, a datetime a `Date`, and `null` fits only a nullable field. A wrong return is a type error (`TS2322`), as it is an `A3000` at run time. A stage with no `return` keeps the value, as `undefined` does. The inputs (`value`, `data`, `record`) stay `unknown`, so a stage that returns one (`return data.title`) needs `String(…)` or a check first. A bare enum literal (`() => "LIVE"`) can widen to `string`, in a `defineResource` block and inline: write `() => "LIVE" as const`. Type a Json value with a `type` alias, not an `interface`: an interface has no index signature, so it is no JSON value.
- Compute gets a read-only `ctx`: `find.*` calls only, no writes, no `$sql`, no `$transaction` (reaching one answers `A3000`). A helper that only reads can take `AvReads<Model>` (from `@aventara/core`), which a stage's `ctx` and `framework.application` both satisfy. Effects on other rows belong in an `after` hook under `forceTransaction`.
- A required create field the caller left out is refused before the guards; no pipe can fill it. Use `compute.create` or a database default.
- Each value is judged once. Every value the caller sent is judged after its field pipes and before write compute, a field with its own compute stage included, so compute never sees a value its own validators refuse; a bad value is refused even when compute would replace it. After compute, only a value compute set or changed is judged (a compute that returns `undefined` or the caller's value changes nothing): a result that fails a validator answers `A2004` when the caller's layer shows the field. For a field the caller's layer hides, the root's validators judge it, and a refusal is the server's defect: `500 A3000`, with an `AvComputedValueError` sent to `diagnostics`. Aventara's own re-check comes first: a pipe that returns a wrong type or an unknown key, or drops a required field, answers `A3004`, as does a pipe or compute that writes a reference twice; a compute that returns a wrong type or a value its field's `format` refuses (a relative path for `format: "url"`), or leaves a required field missing, answers `A3000`.
- Validators do not judge a directive's operand (`{ $increment: 500 }`); `$push` entries are judged.
- `pipelines.cache` runs nothing: it is data that lets a read be served as a cacheable `GET` (`reference/config.md`, Caching reads), and the one `pipelines` key that does not add up across levels. Every stage runs on that `GET` as on the `POST`; `ctx.$transport.method` tells them apart.
- Calls grouped into one `POST /_all` each run their own full pipeline, exactly as alone (`reference/client.md`).
- A Resource reached only through a nested write runs that Resource's guards and field stages, not its transaction stages, hooks or interceptors.
- Without a transaction, a write has committed when its `after` hook runs.
- A guard or pipe that throws a non-`AvError` answers `A3000` and the real error goes to `diagnostics`; throw `new AvError(code, message)` to answer a code. A thrown `A2004` may carry `issues: [{ path: ["arguments", …], code: "V1001", message }]`. The `path` is kept when it names a member the caller sent or a field the operation takes (a `data` or `where` field, an entry of a bulk create by index), even one the caller left out, so a guard can point at the field it wants filled; a path that names neither is dropped and the issue stays.
- A thrown `AvError` may carry `details`: `new AvError("A4002", { message: "This discount has ended.", details: { discountId, endedAt } })`. The client gets it as `error.cause.details`, exactly as written, typed as a JSON value. Only plain data is sent (objects, lists, strings, finite numbers, booleans, `null`), at most 1,000 characters of JSON and 16 levels deep; anything else is dropped and reported to `diagnostics`. The whole value is dropped, not the one member: a single `bigint` (or `Date`, or class instance) anywhere in it leaves the caller with no `details` at all, so send an amount as a string (`String(amountMinor)`). It is never sent for an `A3xxx` code or from an adapter. Put in it only what you would show the caller.
- A pipe's output is re-checked against the server's own contract before compute and validators see it: returning a field the Resource does not have, or a wrong type, answers `A3004`. Name pipes (`function scopeToTenant(…)`) so the server log names them.
````

### reference/recipes.md

````markdown
# Recipes

Every block here compiles against the Aventara release this skill was written for. Model names (`User`, `Post`, `Order`, `OutboxEvent`) are examples: use your schema's. The ids here are numbers; the scaffold's `User.id` is a `String` cuid, so write your schema's id type where a recipe names one.

## The signed-in user, for every stage

Declare what the request state holds, once:

```ts
// src/aventara.state.ts
declare module "@aventara/core" {
  interface AvState {
    user?: { id: number; role: "member" | "admin" };
  }
}
export {};
```

Seed it from what your auth middleware found, in `src/app.module.ts`. Run that middleware with `app.use(...)` in `main.ts`: Nest guards (Passport's `AuthGuard`, `APP_GUARD`) never run on Aventara's routes.

```ts
// src/app.module.ts
import { Module } from "@nestjs/common";
import { AventaraModule } from "@aventara/nest";
import { createPrismaAdapter } from "@aventara/prisma7-adapter";
import type { Request } from "express";
import adapter from "./aventara.adapter.js";
import { aventaraConfig } from "./aventara.config.js";
import { PrismaModule, PrismaService } from "./prisma.service.js";

type AuthedRequest = Request & { user?: { id: number; role: "member" | "admin" } };

@Module({
  imports: [
    PrismaModule,
    AventaraModule.forRootAsync({
      imports: [PrismaModule],
      inject: [PrismaService],
      useFactory: async (prisma: PrismaService) => ({
        config: {
          ...aventaraConfig,
          adapter: await createPrismaAdapter({ ...adapter, client: prisma }),
        },
        state: (req: AuthedRequest) => ({ user: req.user }),
      }),
    }),
  ],
})
export class AppModule {}
```

In Next.js, `state` goes in `Aventara({ … })` in `src/aventara/server.ts`. It gets `{ headers, request? }`, where `headers` are the request's (`next/headers` in a Server Component):

```ts
// src/aventara/server.ts
import "server-only";
import { Aventara } from "@aventara/next";
import { createPrismaAdapter } from "@aventara/prisma7-adapter";
import { userOf, type User } from "@/auth/session"; // your auth library
import { prisma } from "../prisma";
import adapter from "./adapter";
import { aventaraConfig } from "./config";

declare module "@aventara/core" {
  interface AvState {
    user?: User | null;
  }
}

export const { handlers, avClient, avApp, ready } = Aventara({
  ...aventaraConfig,
  adapter: () => createPrismaAdapter({ ...adapter, client: prisma() }),
  state: async ({ headers }) => ({ user: await userOf(headers.get("authorization")) }),
});
```

Keep the scaffold's `prebuilt` line beside it.

Server code passes it per call: `framework.application.Post.create.one({ data }, { state: { user } })`. Guards read it:

```ts
import { AvError, type AvGuard } from "@aventara/core";

export const requireUser: AvGuard = (ctx) => {
  if (ctx.$state.user === undefined) throw new AvError("A4000", "Sign in first.");
  return true;
};
export const adminOnly: AvGuard = (ctx) => ctx.$state.user?.role === "admin";
```

Put `requireUser` in `client: { pipelines: { guards: [requireUser] } }` (remote callers only), and `adminOnly` where it applies (`client: { resources: { Post: { operations: { delete: { pipelines: { guards: [adminOnly] } } } } } }`).

## A Resource in its own file, with a server-filled owner

`Post.authorId` is required; remote callers must not choose it. `compute.create` fills it from the signed-in user, which also makes it optional on create; the `client` exemption takes both `authorId` and the `author` relation out of the remote create and update inputs. Hiding only `authorId` is not enough: `author: { $connect: … }` would still let a caller set or move the owner.

```ts
// src/resources/post.resource.ts
import { AvError, defineResource } from "@aventara/core";
import { AvZ } from "@aventara/core/avz";
import { discovery } from "../generated/aventara/discovery.artifact.js";

type Model = typeof discovery.model;

const slugify = (text: string) =>
  text.toLowerCase().trim().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "");

export const post = defineResource<Model>()("Post", {
  fields: {
    title: { pipelines: { validators: [AvZ.regex(/\S/), AvZ.maxLength(200)] } },
    slug: {
      pipelines: {
        compute: {
          create: ({ data }) => slugify(String(data.title)),
          update: ({ data, value }) => {
            if (data.title !== undefined) return slugify(String(data.title));
            return typeof value === "string" ? value : undefined;
          },
        },
      },
    },
    authorId: {
      pipelines: {
        compute: {
          create: ({ value, ctx }) => {
            const user = ctx.$state.user;
            if (user !== undefined) return user.id;
            if (typeof value === "number") return value; // server code may pass the owner itself
            throw new AvError("A4000", "Sign in first.");
          },
        },
      },
    },
  },
});
```

Run `npm run aventara:prepare`: it adds `post` to `aventaraResources` (`resources.generated.ts`, beside the discovery artifact), which the configuration's `resources: aventaraResources.root` already takes, so `aventara.config.ts` needs no edit. Two files defining the same Resource stop `aventara:prepare` with both named. A Resource that gives a layer a block (`defineResource<Model>()("Post", { … }, { client: { … } })`) needs that layer's line once: `client: { resources: aventaraResources.client }`. Take `authorId`, `author` and `slug` out of the remote inputs in the `client` layer's `exemptions` (next recipe): exposure lives in a layer's `exemptions`, never in a `defineResource` block.

A caller still links the post's other relations as relations (`category: { $connect: { id } }`): Prisma takes one record's references one way at a time, so Aventara writes the computed `authorId` as `author: { $connect: { id } }` beside them, and an owner whose row is gone answers `A2003`. A computed reference that cannot be a link beside a relation write answers `500 A3004` (the diagnostic says "mixed reference forms"): a one-to-one owner (`userId @unique`, one profile per user; linking it would take the user from another row), a `null` at create, a field two relations share, part of a composite reference. There, have callers send the other references as fields (`categoryId`).

## Exposure: what each caller may reach

```ts
// in aventaraConfig (src/aventara.config.ts)
exemptions: {
  resources: {
    User: { fields: { passwordHash: "read" } },                         // write-only everywhere
  },
},
client: {
  exposed: true,
  exemptions: {
    resources: {
      AuditLog: true,                                                     // remote callers never see it
      User: { operations: { delete: true }, fields: { internalNotes: true } },
      Post: { fields: { authorId: ["create", "update"], author: ["create", "update"], slug: ["create", "update"] } }, // filled by the server; a caller writing `author` gets A2004 (V1006)
    },
  },
},
```

## Values: validators and a field pipe

```ts
// in a defineResource block's fields, or resources.<R>.fields
email: {
  pipelines: {
    pipes: [(value) => (typeof value === "string" ? value.trim().toLowerCase() : value)],
    validators: [AvZ.email(), AvZ.maxLength(254)],
  },
},
```

Validators are `AvZ` checks only (`minLength`, `maxLength`, `regex`, `email`, `uuid`, `gte`, `lte`, `multipleOf`, `maxItems`, …). A rule across two fields is a guard or a pipe. A rule that reads the database runs where it holds at commit: `hooks.before` under `forceTransaction` (Compare-and-set, below), with a guard as an optional early check.

## An outbox event that commits with the order

```ts
// src/resources/order.resource.ts
import { defineResource } from "@aventara/core";
import { discovery } from "../generated/aventara/discovery.artifact.js";

type Model = typeof discovery.model;

export const order = defineResource<Model>()("Order", {
  operations: {
    create: {
      one: {
        forceTransaction: true,
        pipelines: {
          hooks: {
            after: [
              async (_result, ctx) => {
                // `ctx.$written` is the created row's identifiers, whatever the caller selected.
                // Runs inside the order's transaction: a throw rolls the order back.
                await ctx.OutboxEvent.create.one({
                  data: { topic: "order.created", payload: { orderId: ctx.$written.id } },
                  select: ["id"],
                });
              },
            ],
          },
        },
      },
    },
  },
});
```

Orders are created by server code: `framework.application.Order.create.one({ data })`. Hide both from remote callers: `client.exemptions.resources: { OutboxEvent: true, Order: { operations: { create: true } } }`. A consumer reads new `OutboxEvent` rows (or, on PostgreSQL with a queue, the hook sends the event's id with ``ctx.$sql`…` ``).

## One after hook on two operations, and a value only your server writes

`Post.likeCount` is a summary only the server writes: the `client` layer hides it from writes (`client.exemptions.resources.Post.fields.likeCount: ["create", "update"]`), and the after hooks of `Like`'s writes recount it. A stage declared once with `AvAfterHook<Model>` and registered on both operations reads `ctx.$written` as `unknown`. Share a function instead, typed `AvContext<Model>`, and call it from a one-line hook on each variant, where `ctx.$written` is typed:

```ts
// src/resources/like.resource.ts
import { type AvContext, defineResource } from "@aventara/core";
import { discovery } from "../generated/aventara/discovery.artifact.js";

type Model = typeof discovery.model;

async function recountLikes(ctx: AvContext<Model>, likeId: number) {
  const like = await ctx.Like.find.unique({ where: { id: likeId }, select: ["postId"] });
  const likeCount = await ctx.Like.find.count({ where: { postId: like.postId } });
  await ctx.Post.update.unique({ where: { id: like.postId }, data: { likeCount }, select: ["id"] });
}

export const like = defineResource<Model>()("Like", {
  operations: {
    create: {
      one: { forceTransaction: true, pipelines: { hooks: { after: [(_like, ctx) => recountLikes(ctx, ctx.$written.id)] } } },
    },
    update: {
      unique: { forceTransaction: true, pipelines: { hooks: { after: [(_like, ctx) => recountLikes(ctx, ctx.$written.id)] } } },
    },
  },
});
```

`forceTransaction` makes the recount commit with the like. With Aventara Access, a policy can say the same by origin: deny the `client` and `agent` origins the update of `Post` (`deny("update", "Post", { if: { origin: "client" } })`, and the same for `"agent"`). The hook's `ctx` write has the `application` origin, so the deny does not stop it ([Rules](https://aventara.razor34.dev/access/docs/rules#how-the-rules-combine)).

## An idempotent create

A create that may be sent twice (an offline queue, a retry after a timeout) carries a key the client chooses, under a `@@unique`. The second create meets the constraint and throws `AvConflictError` with `A2008`: the row is already there, so the retry is done. `AvTransportError` means no answer arrived; send it again.

```ts
import avClient, { AvConflictError } from "./api/AvClient";

// Like has @@unique([postId, userId]): the same like sent twice is saved once.
export async function likePost(postId: number, userId: number) {
  try {
    await avClient.Like.create.one({ data: { postId, userId }, select: ["id"] });
  } catch (error) {
    if (error instanceof AvConflictError && error.code === "A2008") return;
    throw error;
  }
}
```

A stage refuses with a code of its own the same way: `throw new AvError("A2015", "Ten likes a minute at most.")` from a `before` hook reaches the caller as `429 A2015` (`AvConflictError`) with that message (`reference/client.md`, Errors).

## Checks that hold on every call (Next.js)

`src/app/api/[...aventara]/route.ts` serves the client layer over HTTP, and `avClient` from `@/aventara/server` runs the same client layer in process. A check written only in a Server Action (a role, an audit row) does not run when someone calls the route directly with their session. Put it where both run: a guard in the client layer, or a policy rule. Exposure cannot tell them apart: `client.exemptions` shapes the one Client Contract both use. To keep an operation off HTTP and still call it from Server Actions, guard it on `ctx.$transport`, which only a call that arrived as an HTTP request carries:

```ts
// src/aventara/in-process.guard.ts
import "server-only";
import type { AvGuard } from "@aventara/core";

// HTTP calls carry ctx.$transport: the route, /_all, /_transactions, the MCP endpoint,
// and @/aventara/universal on the server. avClient and avApp in process do not.
export const inProcessOnly: AvGuard = (ctx) => ctx.$transport === undefined;
```

Register it in the `client` layer on the operation's family, as here, or on the Resource, never on a variant: a nested write (a `$delete` of `Post` inside another Resource's update) runs only the target's Resource and family guards. `client: { resources: { Post: { operations: { delete: { pipelines: { guards: [inProcessOnly] } } } } } }` refuses `Post` deletes over HTTP with `403 A4001`, and over MCP while the agent layer extends `client` (its default), while `avClient.Post.delete.unique(...)` in a Server Action runs. `@/aventara/universal` answers through the protocol on the server too, so it is refused there as well. Deleting the route file takes the whole client layer off HTTP, and with it the browser client, `@/aventara/universal` in the browser and the browser's `$access`; `avClient` keeps working in process, and the MCP endpoint, served by its own route files, stays.

## A browser that sends no cookies (Next.js)

Some browsers send the app no cookies: the Pi Browser on iOS shows the app in a frame, where iOS blocks them. A page navigation then carries neither a cookie nor an `Authorization` header, so Server Components and Server Actions see an anonymous caller. Load signed-in data in the browser instead, through `@/aventara/client` with the session token in `onCall`, which `state` (or the access provider) reads from `Authorization`:

```ts
// src/aventara/client-options.ts
import type { AvClientOptions } from "@/aventara/client";

// Where your sign-in kept the session token (Better Auth's bearer plugin hands it over
// in the set-auth-token header).
const sessionToken = () => (typeof window === "undefined" ? null : localStorage.getItem("session_token"));

export default {
  onCall: () => {
    const token = sessionToken();
    return token === null ? {} : { headers: { Authorization: `Bearer ${token}` } };
  },
} satisfies Pick<AvClientOptions, "onCall">;
```

Run `aventara:prepare` after adding the file. Server code that acts for a user it identified itself names the user with `{ as }`, which sets only who the policy checks: the call's stages read `ctx.$state`, which `as` does not fill (an `avClient` call with `as` alone still reads the request's state, anonymous here). Pass the user there too, in the shape your `state` gives it: `avClient.Post.create.one({ data }, { as: me, state: { user: me } })`. A call that passes `state` reads no request.

## Two Aventara apps over one Prisma schema

Two apps (an app and its admin) can share one database and one `schema.prisma` in a package of their own. Each app is a full Aventara project: its own `prisma.config.ts` pointing at the shared schema, its own `generator` block with its own `output`, and its own `aventara:prepare` that passes the shared schema to the generate step (`--schema ../../packages/db/prisma/schema.prisma`). Each app's configuration exposes what that app serves: hide the other app's models from its client layer (`client.exemptions.resources.<Model>: true`). Run migrations from one place only, the package that holds the schema. `prisma generate` runs every generator in the schema, so each app's prepare also regenerates the other's client: run the two prepares one after the other (pnpm: `childConcurrency: 1`), not at once.

## Server code

Nest's injection carries no type argument, so a module of its own exports the framework's type once:

```ts
// src/aventara.framework.ts
import { createFramework } from "@aventara/core";
import { createPrismaAdapter } from "@aventara/prisma7-adapter";
import adapter from "./aventara.adapter.js";
import { aventaraConfig } from "./aventara.config.js";
import type { PrismaService } from "./prisma.service.js";

export const buildFramework = async (prisma: PrismaService) =>
  createFramework({ ...aventaraConfig, adapter: await createPrismaAdapter({ ...adapter, client: prisma }) });
export type AppFramework = Awaited<ReturnType<typeof buildFramework>>;
```

```ts
// src/post-reader.service.ts
import { Injectable } from "@nestjs/common";
import { AvNotFoundError } from "@aventara/core";
import { InjectFramework } from "@aventara/nest";
import type { AppFramework } from "./aventara.framework.js";

@Injectable()
export class PostReader {
  constructor(@InjectFramework() private readonly framework: AppFramework) {}

  async findOrNull(id: number) {
    try {
      return await this.framework.application.Post.find.unique({ where: { id }, select: ["id", "title"] });
    } catch (error) {
      if (error instanceof AvNotFoundError) return null;
      throw error;
    }
  }
}
```

A script or a backfill has no Nest or Next host: build the Framework the same way with `createFramework({ ...aventaraConfig, adapter: await createPrismaAdapter({ ...adapter, client }) })` and a `PrismaClient` you create, then call `framework.application`. Loading your app's TypeScript is the job of your TS runner (`tsx scripts/backfill.ts`), not Aventara's.

In a Next.js app a script cannot import `@/aventara/server`: it is the Next.js host, and `src/aventara/config.ts` starts with `import "server-only"`, which throws outside a server build. Run the script under the `react-server` condition, where `server-only` is empty (`npx tsx --conditions=react-server scripts/backfill.ts`, with `DATABASE_URL` set), and build the Framework from the same files:

```ts
// scripts/backfill.ts
import { createFramework } from "@aventara/core";
import { createPrismaAdapter } from "@aventara/prisma7-adapter";
import adapter from "@/aventara/adapter";
import { aventaraConfig } from "@/aventara/config";
import { prisma } from "@/prisma";

const framework = await createFramework({
  ...aventaraConfig,
  adapter: await createPrismaAdapter({ ...adapter, client: prisma() }),
});
const drafts = await framework.application.Post.find.count({ where: { published: false } });
console.log(`${drafts} drafts`);
await prisma().$disconnect();
```

`framework.application` calls resolve the data and throw the code's `AvError` subclass; `find.first` resolves `null` instead of throwing. Bulk delete or update inside a plan: `framework.appTx.<R>.delete.count({ where })` / `update.count`, one step and one write (Prisma has no `delete.many`; a `delete.unique` per row hits the 20-step limit). Several writes that must succeed together: `framework.transaction([framework.appTx.Post.create.one(…), …])`, using one step's result in another with `$ref` (`reference/client.md`, Transactions), or `ctx.$transaction(async (tx) => …)` inside a stage.

## Sums and group-bys

A Resource has `find.unique`, `first`, `many` and `count`, and no `aggregate` or `groupBy`; core adds them after 1.0. Until then, run the sum as a `select` in a `$sql` step. It is a read Aventara does not see: exposure, guards and the policy do not run on it, so decide who may ask for it before the query runs, and write nothing from it.

```ts
const since = new Date("2026-01-01");
const [rows] = await framework.transaction([
  framework.appTx.$sql<{ day: string; total: bigint }>`
    select to_char("createdAt", 'YYYY-MM-DD') as day, sum("total") as total
    from "Order" where "createdAt" >= ${since} group by day order by day`,
]);
```

The rows come back as the database returns them: a `sum` can be a `bigint` (or an `AvDecimal` on PostgreSQL `numeric`), which a JSON answer cannot carry, so convert it first. On SQLite a long report blocks the event loop; run it off the main thread.

## Server surfaces

| Call | Runs as | Values |
|---|---|---|
| `framework.application.<R>.<family>.<variant>(args, options?)` | the application layer: trusted code, no policy unless `{ as }` | application (`Date`, `bigint`, `AvDecimal`, `Uint8Array`) |
| `framework.serverClient.<R>…` | the client layer: the exposure, pipelines, limits and policy a remote caller gets | application |
| `framework.client.<R>…` | the client layer, as above | wire (ISO strings, decimal and bigint strings, base64) |
| `framework.transaction([...], options?)` with `framework.appTx`, `framework.clientTx` or `framework.serverClientTx` steps | one layer per plan: mixing `appTx` with client steps is `A2004` / `V1020` | as the matching call |

`options`: `{ requestId, state, as, signal }` (`signal` on `serverClient` calls). A server-side call has no HTTP request, so `ctx.$transport` is absent and a guard that reads headers sees none: pass the user with `{ state }`.

## Prefetched data in a Client Component (Next.js)

Write the query once over `@/aventara/universal`, which runs on the server and in the browser; the Client Component's data is typed by that query. The browser's `QueryClient` takes `defaultOptions: { hydrate: { deserializeData: avHydrate } }` (`avHydrate` from `@/aventara/client`), set once in your providers.

```ts
// src/app/posts/posts.queries.ts
import { queryOptions } from "@tanstack/react-query";
import { avClient } from "@/aventara/universal";

export const postsQuery = queryOptions({
  queryKey: ["posts"],
  queryFn: () => avClient.Post.find.many({ select: ["id", "title", "createdAt"] }),
  staleTime: 60_000, // the hydrated data is not refetched on mount
});
```

```tsx
// src/app/posts/post-list.tsx
"use client";
import { useQuery } from "@tanstack/react-query";
import { postsQuery } from "./posts.queries";

export function PostList() {
  const { data } = useQuery(postsQuery); // createdAt is a Date
  return <ul>{data?.map((post) => <li key={post.id}>{post.title}, {post.createdAt.toLocaleDateString()}</li>)}</ul>;
}
```

```tsx
// src/app/posts/page.tsx
import { avDehydrate } from "@aventara/next";
import { dehydrate, HydrationBoundary, QueryClient } from "@tanstack/react-query";
import { Suspense } from "react";
import { PostList } from "./post-list";
import { postsQuery } from "./posts.queries";

async function Prefetched() {
  const queryClient = new QueryClient(); // one per request
  await queryClient.prefetchQuery(postsQuery);
  return (
    <HydrationBoundary state={dehydrate(queryClient, { serializeData: avDehydrate })}>
      <PostList />
    </HydrationBoundary>
  );
}

export default function Page() {
  return <Suspense fallback={<p>Loading</p>}><Prefetched /></Suspense>;
}
```

With SWR, the data crosses as a prop. Type it `AvDehydrated<T>` (from `@/aventara/client`, a type only): `avDehydrate(data)` on the server is an `AvDehydrated<typeof data>`, and `avHydrate(fallback)` in the Client Component is the `T` again, with its `Date`, `bigint` and `AvDecimal`, so neither side writes a cast. A plain object, or data of another type, is a compile error on the prop. `T` is named from the read itself, so the server's read and the browser's are the one function.

```ts
// src/app/drafts/drafts.queries.ts
import { avClient } from "@/aventara/universal";

export const readDrafts = () =>
  avClient.Post.find.many({ where: { published: false }, select: ["id", "title"] });
```

```tsx
// src/app/drafts/drafts.tsx
"use client";
import useSWR, { SWRConfig } from "swr";
import { type AvDehydrated, avHydrate } from "@/aventara/client";
import { readDrafts } from "./drafts.queries";

export type DraftsFallback = AvDehydrated<{ drafts: Awaited<ReturnType<typeof readDrafts>> }>;

function DraftList() {
  const { data } = useSWR("drafts", readDrafts);
  return <ul>{data?.map((post) => <li key={post.id}>{post.title}</li>)}</ul>;
}

export function Drafts({ fallback }: { readonly fallback: DraftsFallback }) {
  return (
    <SWRConfig value={{ fallback: avHydrate(fallback) }}>
      <DraftList />
    </SWRConfig>
  );
}
```

```tsx
// src/app/drafts/page.tsx
import { avDehydrate } from "@aventara/next";
import { Suspense } from "react";
import { Drafts } from "./drafts";
import { readDrafts } from "./drafts.queries";

async function Prefetched() {
  return <Drafts fallback={avDehydrate({ drafts: await readDrafts() })} />;
}

export default function Page() {
  return <Suspense fallback={<p>Loading</p>}><Prefetched /></Suspense>;
}
```

The `fallback` key (`"drafts"`) is the `useSWR` key. Pass `avHydrate(fallback)` to `SWRConfig`, never `fallback` itself: SWR's `fallback` is typed `any`, so the compiler cannot catch it. TanStack Query's `serializeData: avDehydrate` and `deserializeData: avHydrate` take any data, as above.

## Compare-and-set: a status change two requests may race on

A guard's check runs before the transaction; even a `hooks.before` re-check inside it can be passed by two transactions at once under PostgreSQL's default isolation. Make the write itself the check:

```ts
const closed = await framework.application.Ticket.update.first({
  where: { id: ticketId, status: "OPEN" },
  data: { status: "CLOSED" },
  select: ["id", "status"],
});
if (closed === null) {
  // no open ticket with that id: already closed, or never there
}
```

`update.first` (and `delete.first`) runs two statements in one transaction, a read and then a write with the same `where` asserted again: the second of two racing calls resolves `null` (`A1001`, no row matched), whether its read missed or the row stopped matching before its write; nothing is written. One exception: in a transaction (a plan, `forceTransaction`, an update a policy checks, `ctx.$transaction`), an `update.first` whose data also writes related rows (`$create`, a nested `$update`) throws `AvNotFoundError` `A2003` when its row is lost that way, so the transaction rolls back what it wrote first. Under the database's default isolation that is the only losing outcome. With `isolationLevel` `RepeatableRead` or `Serializable` in the adapter's `transactionOptions` (or the call inside such a transaction with other writes), PostgreSQL may refuse the losing write instead: `AvConflictError` `A2013`, which may succeed if sent again. An `after` hook that must write the side effect (an event, a number from a counter) goes on `update.first` with `forceTransaction: true`. The update's answer is read before that hook runs. To answer with what the hook wrote, return it from the hook: `return { result: { number } }` is merged into the answer and projected to the caller's `select`, so a field the caller did not ask for, or the layer hides, is dropped. Never replace the result with a fresh `ctx` read in an interceptor: a `ctx` call is application-origin, so a read with the default fields carries fields the `client` layer hides and a remote caller gets `500 A3000`.

Inside a transaction plan that must be all-or-nothing, use `update.unique` with the expected state beside the identifier. Its `where` takes the same filters as `update.first`'s, next to the identifier, which stays required. A row that no longer matches is the unique miss, `AvNotFoundError` `A2003`, and the whole plan rolls back:

```ts
const [closed] = await framework.transaction([
  framework.appTx.Ticket.update.unique({
    where: { id: ticketId, status: "OPEN" },
    data: { status: "CLOSED" },
    select: ["id", "status"],
  }),
  framework.appTx.AuditLog.create.one({ data: { action: `ticket ${ticketId} closed` } }),
]);
```

Any filter `update.first` takes fits beside the identifier: `where: { id, status: "PENDING", expiresAt: { gt: new Date() } }`. Of two requests racing, one commits and the other's plan fails with `A2003` at the compare-and-set step (`cause.operation` is its index), writing nothing. `delete.unique`, `find.unique` and `upsert.unique` take the same `where`; an `upsert.unique` whose row misses the filter goes to its create branch: when `create` carries the identifier, it meets the unique constraint (`AvConflictError` `A2008`); when the identifier is generated (an autoincrement id left out of `create`), a second row is created. An `update.first` step that misses answers `null` instead, and the plan continues.

## Testing

- Through Nest: `Test.createTestingModule({ imports: [AppModule] }).compile()`, then `moduleRef.get(...)` or `createNestApplication()` and real HTTP.
- Assert on `code` or the error class, never the message: `await expect(call).rejects.toMatchObject({ code: "A2004" })`, `.rejects.toBeInstanceOf(AvValidationError)`.
- As a remote caller, in process: `framework.client` (wire values) or `framework.serverClient` (application values) run the client layer's exposure, pipelines and limits. A client plan: `framework.transaction([framework.clientTx.Post.create.one(…), …])`, held to the client's `maxTransactionOperations`.
- Without a database: `createFakeAdapter` from `@aventara/testing`. `execute` gets each operation as the framework hands it to the adapter, `{ resource, family, variant, arguments }`, and returns what the database would: a row, a list of rows, or a count (`null` for no match). The answer is still checked against the call's `select`. Its `operations` and `transactions` record what ran; `rollback: { snapshot, restore }` lets a rolled-back transaction undo your own in-memory state.

```ts
// src/post.guards.spec.ts
import assert from "node:assert/strict";
import { createFramework } from "@aventara/core";
import { createFakeAdapter } from "@aventara/testing";
import { aventaraConfig } from "./aventara.config.js";
import { discovery } from "./generated/aventara/discovery.artifact.js";

const adapter = createFakeAdapter({
  model: discovery.model,
  // The rows this test's one read answers.
  execute: (operation) => (operation.variant === "many" ? [{ id: 1, title: "Hello" }] : null),
});
const framework = await createFramework({ ...aventaraConfig, adapter });

// As a remote caller: the client layer's exposure and pipelines run.
const posts = await framework.serverClient.Post.find.many({ select: ["id", "title"] });
assert.deepEqual(posts, [{ id: 1, title: "Hello" }]);
assert.deepEqual(
  adapter.operations.map((operation) => `${operation.resource}.${operation.family}.${operation.variant}`),
  ["Post.find.many"],
);
```

- A shared function that takes a stage `ctx` (`accountSale(ctx, …)`, normally called from a hook): `await withStageContext(framework, (ctx) => accountSale(ctx, sale), { operation: { resource: "Order", family: "create", variant: "one" }, state })` from `@aventara/testing`. Pass the `operation` of the stage that calls it in production: the `ctx` is then the framework's real executor typed as that stage's, so `accountSale(ctx: AvContext<Model>)` is not retyped for the test. It runs in a transaction that rolls back when the callback returns (`outcome: "commit"` keeps the writes). Without `operation`, `ctx.$operation` is `undefined`, typed so, and a function typed `AvContext<M>` does not accept it: passing `operation` is how you call such functions.
- Making one adapter call fail: `framework.application` objects are frozen on purpose, so `vi.spyOn` on them throws. Wrap the adapter instead: `const faulty = createFaultyAdapter(await createPrismaAdapter(…))`, pass it to `createFramework`, then `faulty.fail({ resource: "PrintJob", family: "update", variant: "unique", error: new Error("lost"), times: 1 })` (`times`: a number, default 1, or `"always"`; `when: (operation) => …` picks by arguments). A raw `Error` answers `A3001`; throw `new AvError("A2013", "…")` to test a translated code. `faulty.calls` records every call and whether it failed.
- Never import `@aventara/core/internal` in tests: it is not public API and changes in any release.

## Agents (MCP)

```ts
// in aventaraConfig
mcp: "/mcp",
agent: {
  exposed: true,
  exemptions: { resources: { User: { operations: { delete: true } } } },
},
```

On NestJS, without `mcp.authorization` the endpoint answers callers on the same machine only (for your coding agent while developing); set `authorization: { servers, verify }` before deploying. On Next.js, `mcp` always needs `authorization`: without it the configuration is a type error, and building the Framework (`ready()`) refuses it. `servers` lists the OAuth authorization servers (https URLs) your agents get tokens from; `verify(token)` checks one bearer token and resolves the caller (the token's claims, say), or `null` to answer `401`. Set `authorization.resource` to the endpoint's public URL (`https://api.example.com/mcp`) and return the claims with their `aud`: Aventara refuses a token whose `aud` holds neither that URL nor one of `authorization.audiences` (for an `aud` that is a name, such as Entra ID's `api://…`). If `verify` checks the audience itself, check it against that same fixed URL, never against a URL read from the request, whose host a caller chooses. Without `resource`, no audience is checked and Aventara warns once at startup. What it resolves is each tool call's `ctx.$state.mcp.claims`, beside what the host's `state` seeds: declare it in `AvState` (`mcp?: { claims: … }`) and authorize agents from it in the `agent` layer's guards. A guard can tell an agent apart: `ctx.$origin === "agent"`.
````

### reference/errors.md

The same catalog as [Error codes](/docs/error-codes), as one Markdown table per kind. It ships in the package as `node_modules/@aventara/core/ERRORS.md`; copy that file.

## Types are the guardrail

Keep the configuration `as const`, and TypeScript checks every name in it against your model. A mistake is reported at the key that is wrong, in words. An overlay that exposes a field the root hid, for example, fails like this:

```text
Property '"Error: client cannot expose 'User.internalNotes': hidden by root"' is missing in type 'readonly ["select"]' but required in type '{ readonly "Error: client cannot expose 'User.internalNotes': hidden by root": true; }'.
```

So the skill tells agents never to cast a type away (`as`, `!`, `any`, `@ts-ignore`): the error names the fix. Calls are typed the same way: `select`, `where` and `data` are checked against the layer the call goes through, and a create that leaves out a required field does not compile.

## Errors an agent can act on

Every code Aventara answers or refuses with is in one catalog, `AvErrorCatalog`, exported by `@aventara/core`: its `kind`, `message`, `cause`, `fix` and `docs` URL. An agent, or your own error handling, can look any code up:

```ts
import { AvErrorCatalog, AvValidationError } from "@aventara/core";

export function explain(error: unknown): string {
  if (!(error instanceof AvValidationError)) return String(error);
  const issues = error.cause.issues ?? [];
  return issues
    .map((issue) => `${issue.path?.join(".")}: ${issue.message} (${AvErrorCatalog[issue.code].fix})`)
    .join("\n");
}
```

- A startup failure (`AvConstructionError`) lists each problem as `{ code, path, message, docs }`; `docs` is the code's entry on [Error codes](/docs/error-codes).
- A validation issue carries its `path` in the request and, for a [field validator](/docs/field-validators), the failed `check` and its `params` (`"check": "max_length", "params": { "maximum": 80 }`), so an agent can fix the value without guessing.
- The catalog ships as `ERRORS.md` in `@aventara/core`, and the skill's `reference/errors.md` is that file.

## One way per task

Most tasks have exactly one place in Aventara: a permission is a guard, a value rule is a validator, a server-filled field is `compute.create`, a side effect that must commit with the write is an `after` hook under `forceTransaction`. [Which stage do I use?](/docs/which-stage) is the table, and the skill's rules repeat it. Models need no controllers: every model already has its operations, shaped by [exposure](/docs/exposure).

## A client that cannot drift

The frontend client is generated from the server's contract (`avclient generate`), so its types are what the server accepts. Every request carries the contract's hash; after a schema or configuration change, a client generated before it is refused with `A2005` (`AvContractMismatchError`) instead of sending a request the server no longer understands. The fix is always the same: regenerate. See [Contract hash](/docs/contract-hash).

## Let your coding agent talk to your running app

With `mcp` on and no `authorization`, the MCP endpoint answers callers on the same machine only, which is what a coding agent next to your dev server is:

```ts
// in aventaraConfig (src/aventara.config.ts)
mcp: "/mcp",
```

Connect your agent to it. In Claude Code:

```bash
claude mcp add --transport http my-api http://localhost:3000/mcp
```

The agent can then read `aventara://contract` and call `find`, `create` and the other tools against your development database while it builds a feature: it checks its own queries against real data. It sees the agent view of your API, which is the client view unless you add an `agent` layer (`agent: { extends: "application" }` gives it what your server code sees). Before you deploy, set `mcp.authorization`: without it, any caller that is not local gets `403`. The full setup, the tools and authorization are on [MCP](/docs/mcp).

## Docs for agents

Every page of this documentation is plain Markdown, and the code blocks on it are compiled against each release before it ships.

Your app can also expose its own data to agents in production over MCP: see [MCP](/docs/mcp).
