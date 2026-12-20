---
title: Which stage do I use?
description: How the pipeline stages differ (guards, pipes, validators, compute, interceptors, hooks, filters and the Resource transaction stages), when each runs against the transaction, what a throw does, what each sees and can change, a short decision guide, a worked example, and common tasks mapped to the stage that fits them.
order: 24
section: guides
---

# Which stage do I use?

Aventara has several places to run your own code around an operation, and most tasks have one place that fits. This page says how the stages differ, gives a short decision guide and a worked example, maps common tasks to their stage, shows the order the stages run in, and lists the rules that are easy to miss. [Pipelines](/docs/pipelines) is the full reference.

## Pick a stage

Ask what your code needs to know, and when.

- **It needs only the request** (who calls, which operation, what was sent): a **guard**. For one field the caller sends, a field write guard.
- **It reshapes what was sent** (a tenant filter, a default): a **pipe**. For one field's value, a field pipe.
- **It judges one value** (length, range, format): a **validator**.
- **It fills in a field's value**: **compute**.
- **It checks stored rows before the write, and must still hold at commit** (a ticket must still be open): a **`before` hook**, with `forceTransaction: true` on the operation.
- **It needs a value the operation computes or writes** (a recomputed total, the new row's id): an **`after` hook**. It gets the written row's identifiers as `ctx.$written` with or without a transaction; set `forceTransaction: true` when a throw must roll the write back, or when the hook's own writes must commit with it. When the value is settled only after several steps, or another step can still change it, use the Resource's **transaction `after` hook** (`resources.<R>.transactions.pipelines.hooks.after`), which runs after every step. A throw there rolls the whole transaction back.
- **It wraps the execution** (timing, `try`/`catch`, `AsyncLocalStorage`, an answer from a cache, a different result): an **interceptor**. It cannot retry: `next()` runs once. With a policy, it cannot turn a failed write into a success either: the call fails with the write's error.
- **It turns an error into an answer**: a **filter**. It cannot turn a failure into a success.
- **It judges the whole plan** (at most one delete per plan): a Resource **transaction guard**.

A value write compute sets is known before the write: a `before` hook reads it in `ctx.$write`. A value only the write itself produces (a total the database or another hook recomputes, a generated id) exists only after it, so only an `after` hook can check it.

## The stages side by side

### What each stage is for

| Stage | For | Not for |
|---|---|---|
| Guard (`guards`) | admission: may this caller run this operation with these arguments | a rule on stored rows that must hold at commit; a figure the operation computes. It runs before anything is written. |
| Field write guard (`fields.<f>.pipelines.guards`) | refusing a caller who sends one field | reading rows; a field the caller did not send |
| Pipe (`pipes`) | reshaping the arguments: scope a query, add a default | refusing (use a guard); reading rows (it sees only the call) |
| Field pipe (`fields.<f>.pipelines.pipes`) | normalizing one sent value (trim, lower-case) | anything that needs `ctx`: it gets none |
| Validators (`fields.<f>.pipelines.validators`) | a declarative rule on one value | a rule across fields or rows; a directive's operand (`$increment`) |
| Compute (`fields.<f>.pipelines.compute`) | a field's value, per record | side effects: its `ctx` can only read |
| Interceptor (`interceptors`) | wrapping the execution: timing, `try`/`catch`, `AsyncLocalStorage`, a cached or different answer | admission (guards run before pipes change the arguments); retrying (`next()` runs once) |
| `before` hook (`hooks.before`) | a rule on stored rows just before the write; on `create.one`, `update.first` and `update.unique`, setting fields of the row | a value the write itself produces: it does not exist yet |
| `after` hook (`hooks.after`) | a check on what the write produced; side effects (an outbox event, a counter, an audit row); on single-row writes, answering the values it changed | undoing a write outside a transaction: without `forceTransaction` the write has already committed |
| Filter (`filters`) | mapping an error to the caller's answer | recovering: it returns an `AvError` or passes the error on, never a success |
| Transaction stages (`resources.<R>.transactions.pipelines`) | rules over the whole plan; checks and side effects after every step | one step's arguments as the caller sent them (they see `ctx.$plan`, `$ref`s unresolved) |

### When it runs, and what a throw does

A plain call without `forceTransaction` opens no transaction: each write commits as it runs. (With a policy, a write the policy checks after it runs gets a one-step transaction of its own, without transaction stages, when the operation's effective `transactionsStyle` is `"server"` or `"interactive"`. Do not rely on it: set `forceTransaction`.) With `forceTransaction` on the operation, or as a step of a [transaction plan](/docs/transactions), the stages split around `BEGIN`.

| Stage | With `forceTransaction`, or in a plan | A throw or a refusal there |
|---|---|---|
| Guard, field write guard, pipe | before `BEGIN` | refuses the call; no transaction is opened, and no interceptor or hook runs. A thrown error still goes to the operation's filters |
| Field pipe, validators | before `BEGIN` for the caller's literal values; inside, at the step, for a `$ref` value, and the validators also for what compute or a `before` hook set | before `BEGIN`: refuses with nothing opened. Inside: rolls back |
| Compute (write) | inside, at the step | rolls back |
| Interceptor, `before` hook, `after` hook | inside, around the step's write | rolls back every step |
| Filter | where the failure happened, before `ROLLBACK` | the error it returns is the answer; the transaction still rolls back |
| Transaction guard, pipe, interceptor, `before` hook | inside, after `BEGIN`, before the steps | rolls back; a guard's `false` answers `A4001` |
| Transaction `after` hook | inside, after every step, before `COMMIT` | rolls back every step |
| Transaction filter | after the transaction interceptors unwind, before `ROLLBACK` | the error it returns is the answer |

Without a transaction, an `after` hook runs after the write has committed. A throw there still answers the caller with an error, but the write stays.

### What it sees, and what it can change

"Join the transaction" holds with `forceTransaction` or in a plan. Without a transaction, every `ctx` call runs on its own and a write commits at once.

| Stage | Sees | Its `ctx` calls | Can change |
|---|---|---|---|
| Guard | `ctx.$args` as the caller sent it (in a plan, `$ref`s unresolved), `ctx.$state`, `ctx.$transport` | run on their own, outside any transaction: a write commits at once | nothing but `ctx.$state` |
| Field write guard | the sent value, and the guard's `ctx` | as a guard's | nothing but `ctx.$state` |
| Pipe | the arguments as the pipes so far left them | as a guard's | the arguments, by returning new ones (the only operation stage that does; a transaction pipe can change a step's `args`) |
| Field pipe | the one value; no `ctx` | – | that value |
| Validators | the one value; no `ctx` | – | nothing |
| Compute (write) | `data` (this record, built so far) and `ctx.$args` | reads only, inside the transaction when there is one | the field's value |
| Interceptor | `ctx.$args`, `ctx.$write` as it entered, and what `next()` resolves | join the transaction | the answer (output validation still holds it) |
| `before` hook | `ctx.$args` (`$ref`s resolved), `ctx.$write`: compute's values and the earlier hooks' | join the transaction | the row's fields, with `{ data }`; other rows through `ctx` |
| `after` hook | the answer (frozen, as the caller selected it), `ctx.$write`, on a single-row write `ctx.$written` | join the transaction, so a read sees the uncommitted write | other rows through `ctx`; the answer's values, with `{ result }` on single-row writes |
| Filter | the error, `ctx.$args`, `ctx.$write` when the failure came after compute | run where the failure happened; inside a transaction they roll back with it | which error answers |
| Transaction stages | `ctx.$plan` (frozen, `$ref`s unresolved), no `ctx.$operation` or `ctx.$args`; the `after` hook also every step's answer, in plan order | join the transaction | a transaction pipe: a step's `args`, never the steps |

`ctx.$state` is the one thing a stage can write in place (compute only reads it). A plan's steps and its transaction stages share it, so an operation's `after` hook can leave a note there for the transaction's `after` hook.

A `ctx` call is raw: it runs validation, field pipes, validators and compute, and none of your guards, pipes, hooks, interceptors, filters or transaction stages ([Calling the framework from a stage](/docs/pipeline-context#calling-the-framework-from-a-stage)).

## Operation stages and transaction stages

Operation stages (`pipelines` at the layer, a Resource, a family or a variant) run once per operation. Transaction stages (`resources.<R>.transactions.pipelines`) run once per transaction that has a top-level step on Resource R, however many steps there are.

- **They run only in a transaction.** A plan with a step on R runs them, and so does a plain call of an operation with `forceTransaction`, as a one-step transaction. A plain call without it runs none. A Resource reached only through a nested write is not touched.
- **They see the plan, not one call.** `ctx.$plan` is the plan, frozen: each step `{ resource, family, variant, args }`, or `{ sql }`. A `$ref` in it is unresolved.
- **The transaction `after` hook runs after every step.** It is told every step's answer, in plan order, as each caller selected it, and it runs after every step's own `after` hooks. A figure no single step can know until the others have run is checked here. What it returns is not read: it cannot change the answer.
- **A transaction interceptor calls `next()` exactly once.** `next()` runs the steps. Calling it twice, or resolving without calling it, rolls the transaction back and answers `A3002`. An operation interceptor may answer without calling `next()`; a second call answers `A3000`.
- **A failure in a transaction stage belongs to the whole transaction.** It goes to the transaction filters, the transaction rolls back, and the answer names no step (`cause.operation` is absent).

`forceTransaction` can be set on a variant, a family, a Resource (`resources.<R>.forceTransaction`) or a layer. On a Resource or a layer it forces every write there, never a read. An explicit `false` on a Resource or an overlay narrows a wider `true`: a Resource's `false` wins over its layer's `true`, and an overlay's over the root's. A family's or a variant's `true` always forces. See [`forceTransaction`](/docs/pipelines#forcetransaction).

## A worked example: approval for a final amount

A caller may change an order on their own only while its total stays within their approval limit. The total is recomputed by the write (from its lines, discounts and credits), so the figure the rule needs exists only after the write, and in a plan only after the last step that changes the order.

- The guard checks what the request alone can tell: is the caller allowed to change orders at all?
- The order's `after` hook notes which order the request changed, in `ctx.$state`.
- The Resource's transaction `after` hook reads each noted order inside the transaction, after every step, and throws with the figure when the total is over the limit. The throw rolls every step back.
- The client shows the figure, gets a manager's approval, and sends the same request again under a session with a higher limit.

```ts
// src/resources/order.resource.ts
import { AvError, type AvTransactionAfterHook, defineResource } from "@aventara/core";
import { discovery } from "../generated/aventara/discovery.artifact.js";

type Model = typeof discovery.model;

declare module "@aventara/core" {
  interface AvState {
    approvalLimit?: number; // seeded by the host from the session
    changedOrders?: number[]; // the orders this request changed
  }
}

// Once per transaction with a top-level Order step: after every step, before COMMIT.
const totalWithinLimit: AvTransactionAfterHook<Model> = async (_results, ctx) => {
  const limit = ctx.$state.approvalLimit ?? 0;
  for (const id of ctx.$state.changedOrders ?? []) {
    // Inside the transaction: the total as the steps left it, not yet committed.
    const order = await ctx.Order.find.unique({ where: { id }, select: ["total"] });
    // A decimal is an AvDecimal, a class instance: `details` takes plain JSON only, so send its text.
    const total = order.total.toString();
    if (Number(total) > limit) {
      // Rolls back every step. The caller gets the figure it needs approval for.
      throw new AvError("A4002", {
        message: "This order's total needs a manager's approval.",
        details: { orderId: id, total, limit },
      });
    }
  }
};

export const order = defineResource<Model>()("Order", {
  operations: {
    update: {
      unique: {
        // A plain call runs as a one-step transaction, so the transaction stages run for it too.
        forceTransaction: true,
        pipelines: {
          // The request only: no figure is known yet.
          guards: [(ctx) => ctx.$state.approvalLimit !== undefined],
          hooks: {
            after: [
              (_result, ctx) => {
                // A later step may still change the total, so only note the order here.
                // An order updated twice in one plan is noted once.
                const noted = ctx.$state.changedOrders ?? [];
                if (!noted.includes(ctx.$written.id)) ctx.$state.changedOrders = [...noted, ctx.$written.id];
              },
            ],
          },
        },
      },
    },
  },
  transactions: { pipelines: { hooks: { after: [totalWithinLimit] } } },
});
```

- The caller gets `A4002` with `cause.details` (`{ orderId, total, limit }`, the total as text), and nothing of the request is saved.
- `details` must be plain JSON: objects, lists, strings, finite numbers, booleans and `null`, at most 1,000 characters of JSON and 16 levels deep. A class instance (an `AvDecimal`, a `Date`) or a `bigint` anywhere in it, or a value over those limits, drops the whole of `details`: the caller gets none, and only the `diagnostics` sink hears why. Send a decimal as its text.
- Note the order in every operation that can change its total, a line's create, update and delete included, each under `forceTransaction`. A transaction `after` hook runs only for a Resource with a top-level step in the transaction, so register it on each of those Resources too. A plan that touches two of them runs it twice, which repeats the same check.
- When one operation's own write settles the figure and no other step can change it, an `after` hook of that operation under `forceTransaction` is enough. It reads the row through `ctx`, using `ctx.$written.id`.
- Under PostgreSQL's default isolation, two transactions can both pass a check before either commits. When two requests can race on one order, see [Check, then act](/docs/pipelines#check-then-act).

### Not this: a trial transaction in a guard

Do not open a `ctx.$transaction` in a guard, run the writes, read the figure and throw to roll the trial back, only to learn the figure before the real call.

- The trial's calls are raw `ctx` calls: none of your hooks, interceptors or transaction stages run in it. When the figure comes from one of them, the trial sees a different figure from the one the real call writes.
- The trial is not the real transaction. A guard runs before `BEGIN`, so another request can change the rows between the trial's rollback and the real write.
- The work runs twice, and the trial holds its locks while it runs.
- When the trial commits by mistake, its writes stay, and the request can no longer answer `A2013`.

Let the real transaction compute the figure, and check it in an `after` hook before `COMMIT`, as above.

## By task

| You want to | Use | Where it goes |
|---|---|---|
| Check a permission | a guard | `pipelines.guards`, at the layer, a Resource, a family or a variant |
| Limit which rows and fields a caller may read or write, per caller | a [policy](https://www.npmjs.com/package/@aventara/core#a-policy-engine) | the root `policy` key: an engine that answers `can`, `scopeOf` and `fieldsOf`. It runs before your guards. |
| Refuse a write to one field | a field write guard | `resources.<R>.fields.<f>.pipelines.guards` |
| Normalize input (trim, lower-case, add a default, scope a query) | a pipe, or a field pipe for one field's value | `pipelines.pipes`, or `resources.<R>.fields.<f>.pipelines.pipes` |
| Enforce a rule on a value (length, range, pattern, format) | a validator | `resources.<R>.fields.<f>.pipelines.validators` |
| Fill in or derive a field's value | compute | `resources.<R>.fields.<f>.pipelines.compute` (`create`, `update`, `read`) |
| React after a write (an event, an audit row, a counter) | an `after` hook that writes through `ctx.<Resource>` or `ctx.$sql`, with `forceTransaction` on the operation when those writes must commit with it | `pipelines.hooks.after` |
| Wrap the execution (timing, caching, `try`/`catch`, `AsyncLocalStorage`) | an interceptor; it cannot retry, because `next()` runs once (a second call answers `A3000`) | `pipelines.interceptors` |
| Turn an error into an answer for the caller | a filter | `pipelines.filters` |
| Check a whole transaction (at most one delete per plan, for example) | the Resource's transaction stages | `resources.<R>.transactions.pipelines` |
| Enforce a rule that reads the database and must still hold at commit (a ticket must still be open) | a `hooks.before` stage with `forceTransaction: true` on the operation, or the Resource's transaction stages; a guard may check it first for a quick refusal ([Request rules versus row rules](/docs/pipeline-triggers#request-rules-versus-row-rules)) | `resources.<R>.operations.<family>.<variant>.pipelines.hooks.before` |
| Fill in a value from a rule that needs the database at commit (`NEW.x := …`) | a `hooks.before` stage that returns `{ data: { … } }`, with `forceTransaction: true`; on `create.one`, `update.first` and `update.unique` | `resources.<R>.operations.<family>.<variant>.pipelines.hooks.before` |
| Check a figure the operation computes or writes (a recomputed total over a limit) | an `after` hook with `forceTransaction: true` on the operation; the Resource's transaction `after` hook when the figure is settled only after several steps ([A worked example](#a-worked-example-approval-for-a-final-amount)) | `pipelines.hooks.after`, or `resources.<R>.transactions.pipelines.hooks.after` |
| Get the created or updated row's id after the write | `ctx.$written` in an `after` hook, whatever the caller selected | `pipelines.hooks.after` |
| Answer the values an `after` hook changed (a recomputed total) | the hook returns `{ result: { … } }`, merged into the caller's answer; on `create.one`, `update.first`, `update.unique` and `upsert.unique` ([Answering what an after hook changed](/docs/pipelines#answering-what-an-after-hook-changed)) | `resources.<R>.operations.<family>.<variant>.pipelines.hooks.after` |
| Read what a write will write, compute's values included | `ctx.$write` (`ctx.$args` is what the caller sent) | an interceptor or a hook of a create, an update or an upsert |
| Share request information between stages (the signed-in user) | `ctx.$state` | seeded by `AventaraModule`'s `state` option, or by a call's `{ state }` option |
| Call another operation from a stage | `ctx.<Resource>.<family>.<variant>(args)` | the `ctx` every stage gets (compute can only read) |

Some details behind the rows:

- A guard returns `false` to refuse with `A4001`, or throws an `AvError` to answer with another code. See [Authentication and guards](/docs/authentication-and-guards).
- A guard runs before the transaction opens, and its `ctx` reads do not join it. A rule it checks against the database can change before the write commits (check-then-act), so it is never the only check of such a rule. See [Check, then act](/docs/pipelines#check-then-act).
- A field pipe is a pure function of one value and gets no `ctx`. An operation pipe gets the whole arguments and `ctx`, and returns new arguments.
- Validators are declarative `AvZ` checks. They are part of the contract, so the generated client runs the client-visible ones before it sends a request. See [Field validators](/docs/field-validators).
- Compute gets a read-only `ctx`: it can call `ctx.<Resource>.find.*` and read `ctx.$state`, and nothing that writes. See [Computed fields](/docs/computed-fields).
- An interceptor's `next()` runs everything below it, the hooks included, so an `AsyncLocalStorage` store you enter there is visible to every hook and to the adapter call. Guards, pipes, write compute and validators have already run by the time any interceptor starts.
- A filter returns an `AvError` to answer with, or `undefined` to pass the error on to the next filter.

## The order

Every operation runs its stages in this order:

```text
framework validation -> guards -> pipes -> validators (the caller's values) -> write compute -> re-check (validators of what compute set or changed) -> interceptors (enter) -> hooks.before -> operation -> hooks.after -> interceptors (unwind) -> filters
```

With the levels filled in:

```text
validate the arguments against the contract, required create fields included
                  (a field a compute.create fills is not required yet)
-> guards         layer -> Resource -> family -> variant (root, then overlay, at each),
                  then the write guards of each field the caller sent
-> pipes          the same levels, then the field pipes
-> validators     every value the caller sent, a field with a compute stage included
-> compute        create or update: fill the values to write
-> re-check       Aventara's own checks on the output, then the validators on what compute set or changed
-> interceptors   enter, outer to inner
-> hooks.before   outer to inner; values one returns are merged into the row and re-checked
-> operation      one adapter call, then compute (read) on the returned rows
-> hooks.after    inner to outer
-> interceptors   unwind, inner to outer

on a failure after validation: filters, inner to outer; the first one that handles it wins
```

A call that a guard, a pipe's output or a validator refuses runs no interceptor and no hook. An error thrown in any stage still reaches the filters. So does a `find.unique`, `update.unique` or `delete.unique` that matches no row: it fails at the operation with an `AvNotFoundError`, and no `after` hook runs ([A unique operation that finds no row](/docs/pipelines#a-unique-operation-that-finds-no-row)).

### Inside a transaction

A transaction plan, or a call to an operation with `forceTransaction`, splits the stages around the database transaction:

```text
every step, in plan order: framework validation (required fields; a $ref counts as a value)
                           -> guards -> pipes -> validators   (every literal value it sent; $refs unresolved)
BEGIN
  each touched Resource's transaction guards, then pipes   (they see the whole plan)
  every touched Resource's transaction interceptors enter, then every touched Resource's hooks.before
    each step: resolve its $refs -> field pipes and validators on the resolved values -> compute
               -> validators on what compute set or changed -> interceptors -> hooks.before -> adapter call -> hooks.after -> interceptors
  every touched Resource's hooks.after (they see every step's result), then every touched Resource's
  interceptors unwind
COMMIT

on a failure: the step's own filters first; then the touched Resources' transaction interceptors unwind,
then their transaction filters run; then ROLLBACK
```

A step that is refused before `BEGIN` opens nothing. A step's guards and pipes run outside the transaction, so the `ctx` calls they make do not join it. The calls made by its interceptors and hooks do. See [Resource transaction stages](/docs/pipelines#resource-transaction-stages) and [`forceTransaction`](/docs/pipelines#forcetransaction).

## Rules that are easy to miss

- A Resource reached only through a nested write runs no transaction stages. Those run once per transaction that has a top-level step on the Resource. `Post.create({ data: { category: { $create: { ... } } } })` runs `Category`'s guards and field stages on the nested data, but not `Category`'s transaction stages, hooks or interceptors. A plain call without `forceTransaction` runs no transaction stages at all. See [Relations and nested writes](/docs/relations-and-nested-writes).
- Validators do not judge a directive's operand, because the operand is not the field's value. `{ $increment: 500 }` is not checked against the field's `AvZ.lte(100)`. `$push` entries are judged. If the stored result must stay in range, check it in a guard or with a database constraint.
- Calls through `ctx` are raw. A `ctx.<Resource>` call runs the framework's own validation, field pipes, field validators and compute, and none of your stages: no guards, pipes, hooks, interceptors or filters at any level, no field write guards, no transaction stages and no `forceTransaction`. So a hook's call never re-enters the hook that made it. The calls are application-origin: the `application` overlay's exposure applies to them and the `client` overlay's does not. See [Calling the framework from a stage](/docs/pipeline-context#calling-the-framework-from-a-stage).
- `ctx.$args` is the call in every stage: what the caller sent, as the pipes shaped it. A value write compute filled, or a `before` hook returned, is in `ctx.$write`, never in `ctx.$args`. In compute, `data` is the record being written and `ctx.$args` the caller's call. See [The four values](/docs/pipeline-triggers#the-four-values).
- `ctx.$state` is the only thing a stage can change in place. It is one object per request, shared by every stage and inherited by `ctx` calls. Compute can read it but not write it. See [Request state](/docs/pipeline-context#request-state).
- The arguments are read-only. A pipe changes them by returning new ones, and once the validators have run (every value the caller sent before write compute, what compute set or changed after it), nothing can change them, so what the validators checked is what the adapter writes. An `after` hook gets a frozen copy of the result; to answer with a different result, use an interceptor. See [Read-only data](/docs/pipelines#read-only-data).
- A required create field the caller left out is refused before the guards, so no pipe can fill it. Give the field a `compute.create` stage or a database default instead. See [Computed fields](/docs/computed-fields).
- Without a transaction, a write has already committed when its `after` hook runs. Set `forceTransaction` on the operation when the hook's writes must commit or roll back with it.
- A stage's `ctx` belongs to its request. A `ctx` call made after the request's answer is fixed (a fire-and-forget `void audit(ctx)` that awaits something before its write, a write in a `setTimeout`) is refused with `A3000` and runs nothing. Await the call in the stage, or make it through `framework.application`. A call already under way when the answer is fixed runs on, and the request then answers `A3001`, not `A2013`. See [A ctx call belongs to its request](/docs/pipeline-context#a-ctx-call-belongs-to-its-request).

## See also

- [Pipelines](/docs/pipelines): every stage, the levels and the full order.
- [The pipeline context](/docs/pipeline-context): `ctx`, `ctx.$state`, `ctx.$sql`, `ctx.$transaction` and recipes.
- [Field validators](/docs/field-validators) and [Computed fields](/docs/computed-fields)
- [Transactions](/docs/transactions)
