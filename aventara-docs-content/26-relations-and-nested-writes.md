---
title: Relations and nested writes
description: Read related records with select and include, and create, link, update and unlink them in one call with nested directives.
order: 26
section: guides
---

# Relations and nested writes

A Prisma relation (`User.posts`, `Post.author`, `Post.category`) is a field of its Resource. You read it by naming it in `select` or `include`, and write it with directives such as `$create` and `$connect`. The examples use `User` (has many `Post`), `Post` (belongs to a `User`, optionally to a `Category`) and `Category`.

## Reading relations

With neither `select` nor `include`, a call returns every readable scalar field and no relations.

### include

`include` adds relations to the default scalars:

```ts
await avClient.User.find.first({ where: { id: 3 }, include: ["posts"] });
// {
//   avatar: null, createdAt: 2026-10-06T22:58:25.885Z, email: 'alan@example.com', id: 3, name: null,
//   passwordHash: '', role: 'USER', settings: null,
//   posts: [ { authorId: 3, bigViews: 0n, body: null, categoryId: 1, id: 6, price: AvDecimal {},
//             publishedAt: null, title: 'Enigma', views: 100 } ]
// }
```

### select

`select` names exactly what you want, scalars and relations mixed. A relation named as a string uses the target's default scalars; to customize it, use the object form:

```ts
await avClient.Post.find.first({
  where: { id: 1 },
  select: ["id", "title", { category: { select: ["name"] } }],
});
// { id: 1, title: 'Hello', category: { name: 'News' } }

await avClient.User.find.many({
  select: [
    "id",
    "name",
    { posts: { select: ["id", "title"], where: { views: { gt: 5 } }, orderBy: { views: "desc" }, limit: 2 } },
  ],
});
// [ { id: 1, name: 'Ada Lovelace', posts: [ { id: 1, title: 'Hello' } ] },
//   { id: 2, name: 'Grace Hopper', posts: [ { id: 3, title: 'Compilers' }, { id: 4, title: 'Navy stories' } ] },
//   { id: 3, name: null, posts: [ { id: 6, title: 'Enigma' } ] } ]
```

A to-many relation accepts its own `where`, `orderBy`, `limit`, `offset` and `cursor`, applied per parent row. `orderBy` needs the relation's `order` capability and `where` its `filter: ["nested"]`; `limit`, `offset` and `cursor` need `pagination` (see [Exposure](/docs/exposure#a-relation-needs-pagination-for-a-nested-limit)), and a to-one relation takes none of them. A to-many relation without a `limit` reads a page of `maxListLimit` rows (250 by default) for each parent row; read the rest with its own `offset` or `cursor`. Under many parent rows the Prisma 7 adapter reads it in chunks that fit the database's parameter limit ([Database limits](/docs/limits-and-safety#database-limits)). A to-one relation that is empty reads as `null`:

```ts
await avClient.Post.find.unique({ where: { id: 4 }, select: ["title", { category: { select: ["name"] } }] });
// { title: 'Navy stories', category: null }
```

`select` and `include` cannot be used together. A customized relation must be an object: `{ posts: ["id"] }` is refused with `V1008` ("Customized relation projection must be an object.").

### Going deeper

Relations nest, up to `maxNestingDepth` (12 by default):

```ts
await avClient.Category.find.many({
  select: ["name", { posts: { select: ["title", { author: { select: ["email"] } }] } }],
});
// [ { name: 'News',      posts: [ { title: 'Hello', author: { email: 'ada@example.com' } },
//                                 { title: 'Enigma', author: { email: 'alan@example.com' } } ] },
//   { name: 'Tutorials', posts: [ { title: 'Notes on engines', author: { email: 'ada@example.com' } },
//                                 { title: 'Compilers', author: { email: 'grace@example.com' } } ] } ]
```

To count related rows instead of loading them, use `$count` ([Counting](/docs/counting)). To filter or order parents by their relations, see [Filtering, sorting and paging](/docs/filtering-sorting-paging#filtering-through-relations).

[Exposure](/docs/exposure) can hide a relation, forbid including it, or narrow its pagination: [Exposing and hiding fields](/docs/exposing-and-hiding-fields).

## Writing relations

Inside `data` of a `create` or `update`, a relation field takes directives. You may also set the foreign key directly (`authorId: 1`), which is simpler when you have it. The two forms may sit in one record for different relations, with these rules:

- Not together with the same relation: setting `authorId` and `author: { $connect: … }` in one record names the reference twice and is refused before the database is asked: `422` `A2004` with a `V1012` issue at the relation, `Set "authorId" or "author", not both.` It holds for required and optional relations, for `create`, `update` and `upsert`, for nested writes at any depth and for each step of a transaction. Either one alone is fine.
- One relation through its field beside another written directly, such as `authorId: 1` beside `category: { $connect: { id: 2 } }`, is accepted at create and update, in nested writes too. Prisma takes one record's references either all as relations or all as fields, so Aventara writes each reference of such a record as a link (`author: { $connect: { id: 1 } }`) just before the database call. A reference to a row that does not exist then answers `A2003`, as a missing `$connect` does, not the `A2008` it answers when every reference is sent as a field.
- Some references cannot be written as a link, and a record that mixes the two forms there is still refused, `422` `A2004` with a `V1012` issue at the relation (`Use relation fields only, or reference fields only, in one record: "categoryId" is a reference field and "author" is a relation.`): a one-to-one reference on the side that holds it (`profileId @unique`), a reference that is `null` at create, a field two relations share, part of a composite reference, and a record that also sends an autoincrement `id`. Write all of that record's references as relations, or all through their fields. When your own pipe, compute stage or `before` hook wrote the reference, the caller gets `500` `A3004` instead ([Computed fields](/docs/computed-fields#a-reference-filled-on-the-server)).
- A field beside a relation that holds no reference on that side (`mentorId` beside `posts: { $create: … }` on an author) mixes nothing and is always accepted.
- Not back along the relation it is written through: in a `Post` created in `User.posts`, `author` and `authorId` are what the parent supplies. Writing either is refused before the database: `422` `A2004`, `V1012` at that field (`Relation "author" is the relation this Post is written through, from its other end ("User.posts"): the write it sits in supplies it.`). The same holds in `$connectOrCreate`, `$update` and `$upsert`, at any depth, and it is a type error in typed calls. A self-relation's other edge stays writable.

### Required relations and fields

A create must write every field the database requires and every required relation. The contract says which, per Resource, as `createRequirements` ([Resources and operations](/docs/resources-and-operations#what-a-create-requires)), and the types follow it: in the generated client, `framework.application`, `framework.client`, the transaction builders and a stage's `ctx`, a create that leaves one out does not compile.

A required relation is written one way or the other: the relation (`author: { $connect: … }` or `$create`), or the field that holds its reference (`authorId`). Neither is a type error, and so is both:

```ts
await avClient.Post.create.one({ data: { title: "Hi", authorId: 1 } });                     // ok
await avClient.Post.create.one({ data: { title: "Hi", author: { $connect: { id: 1 } } } }); // ok
// @ts-expect-error: write `author` or `authorId`
await avClient.Post.create.one({ data: { title: "Hi" } });
// @ts-expect-error: `author` and `authorId` both
await avClient.Post.create.one({ data: { title: "Hi", authorId: 1, author: { $connect: { id: 1 } } } });
```

When the reference has several fields (a composite key), the field way means all of them together. A create nested through a relation gets that relation from its parent, so a `Post` in `User.posts: { $create: … }` needs its `title` and nothing for its author. A `$ref` counts as a value. `create.many` and `create.count` records write no relation, so each one needs `authorId` (all the fields of a composite reference), and a record without it is refused with `V1000` at `data.<n>.authorId`.

What a layer hides is not asked of its callers: if the client layer hides `authorId`, a client create needs `author`; if it hides `author`, it needs `authorId`. Hiding both (or exempting their `create`) while the layer can still create posts is refused at startup (`COMPILER_HIDDEN_REQUIRED_FIELD`, see [Exposure](/docs/exposure#creates-need-what-they-require)). So is hiding `authorId` while the layer keeps `create.many` or `create.count`, even with `author` exposed: those records have no other way to name the author. Exempt the two variants in that layer, or keep `authorId`.

A field a [`compute.create`](/docs/computed-fields) stage fills is not required in the generated client, `framework.application`, `framework.client` and the transaction builders, whether the stage is written inline in `createFramework`, in a `defineResource` block, or in an overlay (where it counts for that layer only). A stage's `ctx` follows the compute its calls run: the root's and the `application` overlay's. `ctx.Post.create.one` does not ask for `slug` when one of those fills it, and still asks for a field only the `client` overlay computes ([Typing ctx calls](/docs/pipeline-context#typing-ctx-calls)). A request that gets past the types is refused the same way at runtime: `A2004` with `V1000` at the missing field (`Relation "author" is required to create Post: write it, or "authorId".`), or `V1012` for both.

| Directive | Meaning | On create | On update |
|---|---|---|---|
| `$create` | Create related records and link them. | yes | yes |
| `$connect` | Link existing records, by identifier. | yes | yes |
| `$connectOrCreate` | Link if found, otherwise create. | yes | yes |
| `$update` | Update the related record(s); on a to-many, every record matching a `where` (required); its `data` takes what `update.many`'s does: no relation writes on Prisma. Always an object with `data`: `{ data }` on a to-one, `{ where, data }` on a to-many. | | yes |
| `$upsert` | Update the match, otherwise create: `{ create, update }`, plus a `where` on a to-many. | | yes |
| `$delete` | Delete the related record(s); on a to-many, those matching a `where` (required): `{ where }`. On a to-one, `true` or `{ where }`. | | optional to-one, to-many |
| `$disconnect` | Unlink without deleting: `true` on an optional to-one, identifiers on a to-many. | | optional to-one, to-many |
| `$set` | Make the relation exactly this set. | | to-many |

Where an adapter's relation takes plain fields only in a nested write's `where`, as a to-many relation does with the Prisma 7 adapter, the `where` of `$update` and `$delete` is typed `AvScalarWhereInput`: each scalar field's filter and `AND`/`OR`/`NOT`, with no relation filter at any depth. A relation that advertises no directive for a write takes `AvNoAdvertisedMember`, which accepts `{}` and refuses every key. Both are exported from `@aventara/core`.

The directives a relation accepts are in the contract (`capabilities.create` / `update`), and exposure can narrow them. Directives are only valid in writes: in a `where` they answer `V1006`.

### With a policy: one request, one place per record

When a [policy](/docs/policies) is configured, one request may change a given record in one place. If two nested entries may change the same record, the call answers `422` `A2004` before anything runs; the `V1012` issue is at the second entry and names the first. Two entries are accepted when the request shows that they change different records: both name their record by the same unique key, with different values. Linking many records to one existing record (ten posts with one category) is fine. Saving a whole list is too: `{ $delete: { where: { id: { notIn: keep } } }, $upsert: [{ where: { id }, create, update }] }`.

| Refused with a policy | Send |
|---|---|
| Two `$connectOrCreate` of one new record (two posts sharing a new category; this worked on 1.0.0-rc.23) | a step that creates the category, then the write with `$connect` |
| The same record in two entries (`$connect` and `$upsert` of one post) | one entry, or two steps |
| Records of one Resource named by different keys anywhere in the request (one by `id`, one by `slug`; links too: `$connect` by `id` beside `$connectOrCreate` by `name`, or two new posts linking one author by `id` and by `email`), or one uuid in capitals and in lower case | the same key in every entry, spelled one way (for categories: existing and new ones both by `name`) |
| Two filters on one Resource, or a filter beside named records | the filter as its own step (`notIn` with the keys you name is accepted) |
| `$set` beside `$update`, `$upsert`, `$delete` or `$disconnect`, or `$set` not written first | `$set` first or alone, the rest as another step |
| A to-one relation with two directives (`$delete` before `$create` is accepted where the related record holds the reference) | one directive each step |
| An update that also changes its own row through a relation that leads back to it | two steps |
| With an engine that lists the related Resource's update in `afterChecks`: a nested `$update` of rows that refer to a key the same request changes, through another relation than the one that changes it (a folder's `code` changed in one entry, a desk's documents that refer to it by `code` updated in another), or beside a key changed to a value the request does not state (`id: { $increment: 1 }`) | change the key in one request, then send the nested `$update` in a second one |
| `update.many` or `update.count` with a nested write (the Prisma 7 adapter offers none there: `422` `A2004` / `V1006`, with or without a policy; an adapter that offers one gets `403` `A4002`) | `update.unique` for each record |

Send the steps in one transaction, so all of them are saved or none. Two posts that share a new category:

```ts
const category = avClient.tx.Category.create.one({ data: { name: "Quests" } });
const posts = avClient.tx.User.update.unique({
  where: { id: 1 },
  data: {
    posts: {
      $create: [
        { title: "One", category: { $connect: { name: "Quests" } } },
        { title: "Two", category: { $connect: { name: "Quests" } } },
      ],
    },
  },
});
await avClient.transaction([category, posts]);
```

A nested `$update` or `$delete` filter acts on the records that were there before the write. Without a policy Prisma runs a relation's directives in the order you write them, so `{ $create: [...], $delete: { where: … } }` deletes the new records too; with a policy it keeps them. Write `$delete` first if you mean the same thing in both.

### Create and link

```ts
// a Post linked to existing records
await avClient.Post.create.one({
  data: { title: "Connected", author: { $connect: { id: 1 } }, category: { $connect: { id: 2 } } },
  select: ["id", "title", "authorId", "categoryId"],
});
// { id: 7, title: 'Connected', authorId: 1, categoryId: 2 }

// a User and their Posts in one call
await avClient.User.create.one({
  data: { email: "linus@example.com", name: "Linus", posts: { $create: [{ title: "Kernel" }, { title: "Git" }] } },
  select: ["id", "email", { posts: { select: ["id", "title"], orderBy: { id: "asc" } } }],
});
// { id: 4, email: 'linus@example.com', posts: [ { id: 8, title: 'Kernel' }, { id: 9, title: 'Git' } ] }

// link a category, creating it when it does not exist yet
await avClient.Post.create.one({
  data: {
    title: "CoC",
    author: { $connect: { email: "ada@example.com" } },
    category: { $connectOrCreate: { where: { name: "Opinion" }, create: { name: "Opinion" } } },
  },
  select: ["id", "categoryId"],
});
// { id: 10, categoryId: 3 }
```

`$connect` takes an identifier: the primary key or any unique column (`{ email: "..." }`).

On a one-to-one relation, a link from the side that holds the reference (`badge: { holder: { $connect: { id: 1 } } }`, where `holderId` is unique) does not take the target from the row that holds it now. It answers `409` `A2008` and writes nothing, as writing `holderId` itself does. Under a policy, it answers `A4002` when the caller may not read the row that holds the target, or `A2008` there too when the reference is required. Unlink the other row first. Linking a row to the target it already holds is fine when the write names that row by its identifier: `update.unique`, an upsert's update branch, a nested `$upsert`, or a to-one `$update` reached from such a row. An upsert is checked for the branch that runs only. When a [policy](/docs/policies) is configured, or the record links another relation too, this is checked just before the write, so a concurrent write can still take the target in between.

The records of one nested `$create` list may write their references in either form: some through the relation (`category: { $connect: { id } }`), others through the reference field (`categoryId`). Prisma takes one list in one form only, so when one record links a relation, Aventara writes the other records' references as links too. A list holding a reference that cannot be written as a link (the cases [above](#writing-relations), such as `categoryId: null`) beside a record that links one is refused with `A2004` / `V1012` at the first record that breaks the form the list's first record set; use one form throughout that list. `$connectOrCreate`, `$update` and `$upsert` lists take either form record by record. Under a policy, a list in which one record links a one-to-one as a relation and another writes a one-to-one's reference field answers `A2004`: write the reference the same way in every record.

### Update, unlink, replace

```ts
// add a related record while updating the parent
await avClient.User.update.unique({
  where: { id: 1 },
  data: { posts: { $create: { title: "Nested" } } },
  select: ["id", { posts: { select: ["title"], orderBy: { id: "desc" }, limit: 1 } }],
});
// { id: 1, posts: [ { title: 'Nested' } ] }

// change related records matching a where
await avClient.User.update.unique({
  where: { id: 1 },
  data: { posts: { $update: { where: { title: "Nested" }, data: { views: { $increment: 5 } } } } },
  select: ["id", { posts: { select: ["title", "views"], where: { title: "Nested" } } }],
});
// { id: 1, posts: [ { title: 'Nested', views: 5 } ] }

// the same on a to-one: `$update` always takes `data`; `where` is optional
await avClient.Post.update.unique({ where: { id: 1 }, data: { category: { $update: { data: { name: "Renamed" } } } } });
// a bare `{ $update: { name: "Renamed" } }` is refused: 422 V1012, "$update requires a data object."

// a to-one `$upsert` takes `create` and `update`; a to-one `$delete` takes `true` or `{ where }`
await avClient.Post.update.unique({ where: { id: 1 }, data: { category: { $upsert: { create: { name: "New" }, update: { name: "New" } } } } });
await avClient.Post.update.unique({ where: { id: 1 }, data: { category: { $delete: true } } });

// unlink an optional to-one
await avClient.Post.update.unique({ where: { id: 1 }, data: { category: { $disconnect: true } }, select: ["id", "categoryId"] });
// { id: 1, categoryId: null }

// replace a to-many with exactly this set; $disconnect unlinks given members only
await avClient.Category.update.unique({ where: { id: 1 }, data: { posts: { $set: [{ id: 1 }, { id: 3 }] } }, select: ["id", { posts: { select: ["id"], orderBy: { id: "asc" } } }] });
// { id: 1, posts: [ { id: 1 }, { id: 3 } ] }
await avClient.Category.update.unique({ where: { id: 1 }, data: { posts: { $disconnect: [{ id: 3 }] } }, select: ["id", { posts: { select: ["id"] } }] });
// { id: 1, posts: [ { id: 1 } ] }

// delete related records matching a where
await avClient.User.update.unique({ where: { id: 1 }, data: { posts: { $delete: { where: { title: "Nested" } } } }, select: ["id"] });
```

A to-many `$update` or `$delete` without a `where` is refused: `V1012` ("To-many $update requires where.").

### Upsert

`upsert.unique` creates the record when the identifier does not match, and updates it when it does:

```ts
await avClient.User.upsert.unique({
  where: { email: "new@example.com" },
  create: { email: "new@example.com", name: "New" },
  update: { name: "Renamed" },
  select: ["id", "name"],
});
// first call:  { id: 4, name: 'New' }          (HTTP 200, A1008)
// second call: { id: 4, name: 'Renamed' }
```

Under a policy, when another request creates or deletes the row at the same moment, the call answers `A2008`, `A2003` or `A4002` and writes nothing. Send it again.

### What fails, and how

| Mistake | Result |
|---|---|
| `$connect` to a record that does not exist | `AvNotFoundError`, `404` `A2003` ("The operation's arguments referenced a record that does not exist."), in a transaction step too. With a policy that hides some records of that Resource, `A4002`, the same as a record the caller may not see. On the side of a one-to-one that holds the reference, a `$connect` by the target's id may answer `A2008` instead, as the field does |
| A nested write the target Resource's own guard refuses (a client `$create` of a `Category` when `Category`'s create guard says no) | `AvAuthError`, `A4001` (or the code the guard threw) |
| A foreign key that does not exist (`authorId: 999`) | `AvConflictError`, `A2008` |
| `$update` / `$delete` on a to-many without `where` | `AvValidationError`, `A2004` / `V1012` |
| A reference field and its own relation in one record (`authorId` with `author: { $connect: … }`) | `AvValidationError`, `A2004` / `V1012`: `Set "authorId" or "author", not both.` |
| A one-to-one link, from the side that holds the reference, to a target another row holds | `AvConflictError`, `409` `A2008`; nothing is written. Under a policy, `A4002` when the caller may not read the row that holds it, or `A2008` there too when the reference is required |
| With a policy, two nested entries that may change the same record | `AvValidationError`, `A2004` / `V1012` at the second entry ([above](#with-a-policy-one-request-one-place-per-record)) |
| One relation written directly beside another's reference field that cannot be written as a link, on Prisma (`author: { $connect: … }` with `categoryId: null` at create) | `AvValidationError`, `A2004` / `V1012`: `Use relation fields only, or reference fields only, in one record: …` |
| One nested `$create` list whose records write references two ways, where one of them cannot be written as a link, on Prisma (`posts: { $create: [{ category: { $connect: … } }, { categoryId: null }] }`) | `AvValidationError`, `A2004` / `V1012` at the record that breaks the list's form (`["arguments","data","posts","$create",1,"categoryId"]`): `The data source refused this nested list: …` |
| A directive the contract does not offer on that relation | `AvValidationError`, `A2004` / `V1006` |
| A relation write in the `data` of a to-many `$update` | `AvValidationError`, `A2004` / `V1006` (the data is a bulk write) |
| A relation filter in the `where` of a to-many nested `$update` or `$delete` (at any depth, under `AND`, `OR` or `NOT` too) | `AvValidationError`, `A2004` / `V1006` (below) |

On a required relation, a directive that would leave a child with no parent (for example `$set` that drops a `Post` from its `User`) is refused by the database and answers `AvConflictError`, `409` `A2008` ("The operation conflicts with the current state of the resource."). Nothing is written. This applies to `User.update.unique` with `posts: { $disconnect: [{ id: 1 }] }` or `posts: { $set: [] }` where `Post.authorId` is required.

### Nested writes run the target's guards

A nested write is checked by the Resource it reaches, before the single database call. `Post.create.one({ data: { category: { $create: { name: "x" } } } })` runs `Category`'s own Resource and `create` guards, and its field pipes, validators, write guards and compute, on the nested data. A `$update` or `$upsert` runs the target's `update` guards, a `$delete` its `delete` guards, and a `$connect`, `$disconnect` or `$set` the target's `update` guards when the target's row is what changes. A guard there sees `ctx.$operation.nested === true`. The whole table is in [Pipelines](/docs/pipelines#nested-writes-run-the-targets-stages).

### The `where` of a nested `$update` or `$delete`

Through a to-many relation, a nested `$update` or `$delete` filters plain fields only on Prisma 7. A relation filter in its `where` is refused before the database is asked, with `A2004` and `V1006`, and it is a type error in the typed calls:

```ts
await avClient.User.update.unique({
  where: { id: 1 },
  data: { posts: { $update: { where: { category: { name: "News" } }, data: { views: 1 } } } },
});
// AvValidationError A2004 (422): { path: ["arguments","data","posts","$update","where","category"], code: "V1006",
//   message: 'Relation filter "category" is not available here: a nested $update or $delete filter on this relation takes scalar fields only.' }
```

The refusal covers any depth and the `AND`, `OR` and `NOT` wrappers: `{ AND: [{ NOT: { comments: { some: { text: "x" } } } }] }` is refused at `["arguments","data","posts","$update","where","AND",0,"NOT","comments"]`. When the directive holds an array, the path names the entry: the same filter in the second `$update` entry is refused at `["arguments","data","posts","$update",1,"where","category"]`. Every to-many directive's array (`$create`, `$connect`, `$connectOrCreate`, `$update`, `$delete`, `$upsert`, `$set`, `$disconnect`) is addressed this way. Filter the nested rows by their own fields (`{ title: "Nested" }`, `{ id: 3 }`), or find the ids first and name them. A to-one relation's nested `$update` keeps relation filters. The limit belongs to the adapter and is stated in the contract, so a client generated before it was declared must be regenerated.

### Known Prisma 7.10.1 issues

Prisma 7.10.1 itself gets these nested writes wrong, on SQLite and PostgreSQL, with or without Aventara. A later Aventara release will work around them; until then, use the way around given for each.

- **`upsert.unique` loses a new row's link on a to-many relation, and reports success.** It happens when the `create` branch has a `$connectOrCreate` on the relation whose record links something itself (`$connect`), and the `update` branch has `$set` with `$create` on the same relation whose record also links something. If the update branch runs, the new row is stored without its link to the upserted row. Way around: read first, then send `update.unique` or `create.one`.
- **`upsert.unique` on the back end of a one-to-one (`author.badge`) fails or loses the link.** It happens when the `create` branch uses `$connectOrCreate` and the `update` branch `$create` on that relation, and both records link something themselves. With a record already linked it answers `409` `A2008` although nothing conflicts, and writes nothing. With none linked yet it reports success and stores the new record with an empty reference. Way around: read first, then send `update.unique` or `create.one`.
- **`$delete` and `$create` together on a to-one relation whose reference the updated record holds (`doc.folder`) delete the new record, and report success.** The new folder is created and linked first, then the linked row is deleted, which is the new one; the old folder stays and the doc ends without a link, in either key order. Way around: two steps of one transaction, first `doc.update` with `folder: { $create }`, then `folder.delete.unique` of the old one. On the other end (`user.profile`, where the profile holds the reference), `$delete` written before `$create` works. Under a policy the two together are refused there (`A2004`), so nothing is lost.
- **`$connectOrCreate` on the back end of a one-to-one (`user.badge`), in an update, answers `409` `A2008` whenever it has to create while another row is linked.** Nothing is written. Way around: `$upsert`, which updates the linked row; `$create`, which unlinks it; or delete the linked row in an earlier step.

Under a policy Aventara sends only one branch of an upsert, as `update.unique` or `create.one`, so the first two need an application without a policy. A `$create` on the back end of a one-to-one whose record holds its own `$connectOrCreate` is handled by Aventara from 1.0.0-rc.24; rows Prisma stored before without their link stay unlinked, so look for rows whose reference is empty and should not be.

## Scalar directives

On a number field, an object with one `$`-key acts on the current value instead of assigning:

```ts
await avClient.Post.update.unique({ where: { id: 1 }, data: { views: { $increment: 5 } }, select: ["id", "views"] });
// { id: 1, views: 15 }
await avClient.Post.update.many({ where: { views: { gt: 50 } }, data: { views: { $multiply: 2 } }, select: ["id", "views"] });
// [ { id: 6, views: 200 } ]
```

`$increment`, `$decrement`, `$multiply` and `$divide` apply to numeric fields (`Int`, `BigInt`, `Float`, `Decimal`). A required to-one relation such as `Post.author` has no `$disconnect` or `$delete`.

One object holds one directive: `{ $increment: 1, $decrement: 2 }` is a type error and is refused with `422` `A2004` / `V1001` at the field.

A `$divide` by zero is the database's to answer. PostgreSQL refuses the division, and SQLite computes `NULL`, which a required column refuses. Either way the call answers `422` `A2004` / `V1004` at `["arguments"]` and nothing is written. On SQLite a nullable column stores the `NULL`.

## See also

- [Counting](/docs/counting)
- [Filtering, sorting and paging](/docs/filtering-sorting-paging)
- [Transactions with $ref](/docs/transactions-with-ref): when a later step needs an id from an earlier one.
- [Querying](/docs/querying)
