---
title: Rules
description: "definePolicies: roles, grants, denies, governed fields and the principal type, plus the four questions the engine answers."
order: 5
section: guides
---

# Rules

`definePolicies` takes your schema and returns a builder for the rules. In an Aventara app the schema is the discovery
artifact's `model`, which `aventara:prepare` writes. Every name in a rule is checked against it: a Resource, field,
relation or enum value that does not exist is a type error at the key that names it.

## A first set of rules

The rules below use `Campaign`, `Member` and `Note`, which the scaffold does not have. Add them to
`prisma/schema.prisma` first, with the two relation lines in the scaffold's `User`, then run `npm run aventara:prepare`
so the model has them. Better Auth's `generate` adds its own fields to this `User` later and keeps these.

```prisma
// prisma/schema.prisma: the scaffold's User, with `members` and `notes` added
model User {
  id      String   @id @default(cuid())
  email   String   @unique
  name    String?
  members Member[]
  notes   Note[]
}

enum CampaignRole {
  DM
  PLAYER
}

enum Visibility {
  PARTY
  PRIVATE
  DM_ONLY
}

model Campaign {
  id      String   @id @default(cuid())
  name    String
  members Member[]
  notes   Note[]
}

model Member {
  id         String       @id @default(cuid())
  campaignId String
  userId     String
  role       CampaignRole
  campaign   Campaign     @relation(fields: [campaignId], references: [id])
  user       User         @relation(fields: [userId], references: [id])

  @@unique([campaignId, userId])
}

model Note {
  id         String     @id @default(cuid())
  campaignId String
  authorId   String
  body       String
  visibility Visibility
  campaign   Campaign   @relation(fields: [campaignId], references: [id])
  author     User       @relation(fields: [authorId], references: [id])
}
```

```ts
// src/access.policies.ts
import { definePolicies } from "@aventara/access";
import { model } from "./generated/aventara/discovery.artifact.js";

/** What your app derives for a request: the signed-in user, or null. */
export type Principal = {
	id: string;
	claims: { role?: "admin"; banned?: boolean };
};

export const policies = definePolicies(model)
	.principal<Principal>()

	.roles(({ me }) => ({
		// A global role, read from the principal's claims.
		admin: { global: { claims: { role: "admin" } } },
		// Roles held on a row: a member of a campaign, as DM or player.
		dm: {
			on: "Campaign",
			where: { members: { some: { userId: me.id, role: "DM" } } },
		},
		player: {
			on: "Campaign",
			where: { members: { some: { userId: me.id, role: "PLAYER" } } },
		},
	}))

	// Governed fields: out of every default projection, and written by no grant that
	// does not name one; a grant that names one opens it.
	.govern("User", ["email"])

	.grants(({ grant, me }) => [
		grant("signedIn", "read", "User"),
		grant("signedIn", "read", "User", {
			where: { id: me.id },
			fields: ["User.email"],
		}),
		grant("admin", "read", "*", { fields: ["User.email"] }),
		grant("signedIn", "create", "Campaign"),
		grant(["dm", "player"], "read", "Campaign"),
		grant("player", "read", "Note", {
			in: "campaign",
			where: { visibility: "PARTY" },
		}),
		grant("dm", ["read", "create", "update", "delete"], "Note", {
			in: "campaign",
		}),
	])

	.denies(({ deny }) => [
		deny("*", "*", { if: { claims: { banned: true } } }),
		deny("delete", "*", { if: { origin: "agent" } }),
	]);
```

In a Next.js app, `aventara:prepare` writes the artifact to `src/aventara/generated/discovery.artifact.ts`. Import the
model from `@/aventara/generated/discovery.artifact` there.

## The building blocks

| Call | What it does |
|---|---|
| `.principal<P>()` | Types `me` in every callback |
| `.roles(({ me }) => ({ … }))` | Names roles: `global` (from claims) or held `on` a Resource's row (`where`) |
| `.govern(resource, fields)` | Governs fields: a list for reads and writes, or `{ field: "write" \| "read" \| "both" }` |
| `.grants(({ grant, me }) => [ … ])` | `grant(subjects, actions, resources, options?)` |
| `.denies(({ deny }) => [ … ])` | `deny(actions, resources, options?)` |
| `.contract()` | Compiles the rules to a policies file |
| `.engine(options?)` | Builds the engine from the rules |

The built-in subjects are `signedIn` (any non-null principal) and `anyone` (the anonymous caller, `null`, too).
A device with no user (a kitchen screen beside the kiosk plugin) is no subject: Access grants go to people only. Decide what such a device may do in your server code, keyed on the device's id (`kioskOf(auth).deviceOf({ headers })`), never through an `anyone` grant, which opens the rows to every anonymous caller too. A
grant's options are `name`, `where`, `in`, `fields`, `after` and `write: { except }`. A deny's options are `name`,
`where` and `if: { claims, origin }`.

## How the rules combine

- Nothing is allowed until a grant allows it.
- Any grant that matches allows. Any deny that matches wins over every grant. The order of rules never matters.
- `in: "campaign"` means the subject holds its role on the row's `campaign`.
- `if: { origin: "agent" }` matches an AI agent's request through the framework's MCP endpoint. The other origins are
  `client` (a user's request) and `application` (your server's own). The policy decides an `application` call only when it names a principal
  (`framework.application.*` with `{ as }`). A pipeline stage's own calls through `ctx` are never checked: no grant is
  needed for them, and no deny or field lock applies, so the stage keeps its own invariants. Denying `update` on a
  Resource `if: { origin: "client" }` and again `if: { origin: "agent" }` leaves its updates to your hooks (a count only
  a hook keeps, for example).
- The principal is an object, an instance of a class included. An array, a function or a primitive is anonymous. Its
  values are read from its own properties, never from its prototype.

## Writing a reference needs read on its target

A row that points at another row holds a reference: a `Member` holds its `profileId`, a `Note` its `authorId`. When a
create or an update sends a reference to a Resource your app serves, Aventara checks that the caller may read the row
it points at. When no read grant covers that row, the write is refused with `A4002`, whatever the write grant allows,
and the message names the Resource:

```text
The policy does not allow this write to link a row of Resource "Profile" outside what the caller may read.
```

So a role that writes a reference needs read on the Resource the reference points at. For Better Auth's `User` table, that read grant also needs `resources: { users: true }` in `createAccess`. The TTRPG example keeps its game
data on a `Profile`, apart from Better Auth's `User`. A DM seats a player by creating a `Member` with the player's
`profileId`, and a player writes notes and owns characters through `authorId` and `ownerId`. Each of those writes needs
read on `Profile`:

```text
grant("signedIn", "read", "User"),
grant("signedIn", "read", "Profile"),   // without it, no DM can seat a player
grant("dm", ["create", "delete"], "Member", { in: "campaign" }),
```

That grant is the simplest fix, and it is wide: every signed-in user can list every profile, a user directory. It can
be narrowed like any other read grant, with a `where` or with governed fields, and the caller can then link only the
rows it lets it read. To let a user read their own profile and those of the people they share a campaign with:

```text
grant("signedIn", "read", "Profile", {
  where: {
    OR: [
      { id: me.profileId },
      { members: { some: { campaign: { members: { some: { profileId: me.profileId } } } } } },
    ],
  },
}),
```

A DM can then seat only a player who already shares a campaign with them. Bring in a newcomer some other way (an
invitation the player accepts, which creates their own `Member`), or keep the wide grant.

When Aventara hosts the engine, it tells the engine which Resources it holds a written reference to: every Resource
its Core Contract shows, so none your root `exemptions` hide. The engine then warns about each role that may create or
update a reference to one of them that no read grant reaches for that role:

```text
(node:4242) [ACCESS_REFERENCE_UNREADABLE] AventaraAccessWarning: dm may write Member.profileId, Note.authorId and Character.ownerId, references to Resource "Profile", but no read grant on "Profile" reaches dm. …
```

The warning comes when the framework starts, not when the rules compile:
`.contract()`, `.engine()` and `avaccess push` print nothing, since only your app's configuration says which Resources
it serves. A reference to a Resource the app hides is not held, so it is not warned about. A service that does not run
on Aventara (a generated client, the standalone server) holds no reference and gets no warning.

It is a warning only: the engine decides exactly as before. A read grant reaches a role when it names that role,
`signedIn` or `anyone`. A grant that names the target Resource itself also reaches a `signedIn` writer, whatever role it
names, and reaches a role held on rows of one Resource when it names another role held on that same Resource, since one
caller can hold both. Under `createAccess` (or its plugin), when the target is a Better Auth table that stays closed
until a `resources` key opens it (`User`, until `resources: { users: true }`), the warning names that key too: no grant
on the table is taken before it is opened. A reference the write grant locks with `write: { except }` is not warned
about. A reference to a foreign Resource is not either: see below. Each warning is printed once per process and namespace. Node's
`--disable-warning=ACCESS_REFERENCE_UNREADABLE` silences it.

### A reference to a foreign Resource

A foreign Resource ([Beacons and `foreign`](/docs/beacons-and-foreign)) is read in conditions and never granted on, so
no caller reads a row of it, and Aventara cannot hold a reference to it to the rows the caller may read. The engine
lists the rules' foreign Resources in `unheld`, and Aventara does not hold a
reference to them: the write grant alone decides which row may be linked. A chat `Room` that holds the `campaignId` of
a `Campaign` the campaign service owns is linked to whatever campaign the grant allows. So constrain the link through
the relation: a `where` on a create grant, an `after` on an update grant (an update grant's `where` is checked on the
row it leaves too, [Updates](/docs/updates#an-update-that-changes-a-reference)):

```text
grant("signedIn", "create", "Room", {
  where: { campaign: { members: { some: { userId: me.id } } } },
}),
grant("signedIn", "update", "Room", {
  where: { ownerId: me.id },
  after: { campaign: { members: { some: { userId: me.id } } } },
}),
```

Without such a condition, the caller can link any row of the foreign Resource by its identifier. When Aventara hosts
the engine, it warns about each role whose create or update grant may write a reference to a foreign Resource with no
condition through that relation:

```text
(node:4242) [ACCESS_FOREIGN_REFERENCE_UNCHECKED] AventaraAccessWarning: signedIn may write Room.campaignId, a reference to Resource "Campaign", which namespace "campaign" owns (foreign), and no condition of the write grant reads that relation, so any row of "Campaign" can be linked by its identifier. …
```

A condition counts when it filters through the relation (`campaign: { … }`), compares the reference field with
`equals` or `in` (`campaignId: me.campaignId`), or is the grant's `in: "campaign"`, and holds in every branch of an
`OR`. One under a `NOT`, or a `not` comparison, still lets every other row in. A reference the grant locks with
`write: { except }` is not warned about. Node's `--disable-warning=ACCESS_FOREIGN_REFERENCE_UNCHECKED` silences it.

Reads do not change: through Aventara a read of a foreign Resource, or an include of one, is still refused
(`A4002`). A row that is not there is refused by your database's foreign key, where it has one, rather than by the
policy, so a caller who may write the reference may tell a row that exists from one that does not by its identifier.

## Missing values fail closed

A rule can read a `me` value the principal lacks. An anonymous principal lacks them all. A missing or `null` property,
an empty string, or a number JSON cannot carry counts as missing.

- A grant that reads a missing value never matches.
- A deny that reads one in its `where` matches, whatever `not` or `NOT` surrounds it.
- A claim the principal lacks fails closed the same way. A global role that compares it is not held, and a deny's `if`
  that compares it holds, whatever value it compares with.

A token Access issues carries every declared boolean claim, `false` when the user's field is unset. So
`deny("*", "*", { if: { claims: { banned: true } } })` leaves alone a user whose ban is unset, and denies a token that
lacks `banned` (one from another issuer, or from before the claim was declared). The anonymous caller has no claims: a
comparison with `true` never holds for it, so a ban does not close an `anyone` grant.

## Typed comparisons

A rule compares a value by its field's type:

| Type | Compared by |
|---|---|
| `decimal` | Value: `1.5`, `"1.50"` and a decimal object are equal |
| `datetime` | Instant: a `Date`, or an ISO-8601 date or instant with its offset. The compiled file holds `toISOString()`'s form. |
| `bigint` | Exactly |

A row value of another type than its field's, or than the rule's `me` value, is unknown. No grant matches it, and a deny
that compares it matches.

Through Aventara, a rule that compares a `datetime`, `decimal` or `bigint` field in a scope or an `exists` question
cannot be used yet: the framework answers `A3000` and the request is refused. It fails closed. `can` on a row, and a
generated client, compare these fields as above.

Strings compare exactly in `can`, code unit by code unit. A column with a case- or accent-insensitive collation can find
rows `can` would not keep. Give the fields your rules compare a binary or deterministic collation.

## Governed fields

A governed field is opened only by a grant that names it (`fields: ["User.email"]`). Each governed field has a mode:

| Form | Reads | Writes |
|---|---|---|
| `.govern("User", ["email"])`, or `{ email: "both" }` | Out of every default projection; a read grant that names it opens it, when the request selects it | Only a create or update grant that names it sets it |
| `.govern("Member", { role: "write" })` | As any other field | Only a create or update grant that names it sets it |
| `.govern("Citizen", { nationalId: "read" })` | As `"both"` | As any other field |

Govern every field your roles, claims or principal read, usually as `"write"`. A role held on a `Member` row reads
`Member.role`; governed as `"write"`, an update grant on `Member` that does not name it cannot change it, and every
reader still sees it. `"read"` fits a field people write and almost nobody reads back, such as a government id.

Selecting a field governed for reading without a grant that opens it is refused with `403 A4002`, and so is setting a
field governed for writing without a grant that names it. A filter on a field a grant opens on some rows only reads
the field only where the caller may (framework 1.0.0-rc.25 and later): elsewhere the test is false, and its `NOT` true,
so the answer never depends on a value the caller may not read. Sorting or paging by it is refused. Each field governed for writing that an update changes must be
writable by a grant that covers the row both before and after the update: another update grant whose condition covers
the row does not lift the bound of the one that names the field. Each changed field is held on its own, so two fields
may be written by two grants, one naming each; the rows in between (as if one field had changed first) are not
checked. The field is never dropped quietly.

When a request would fail two ways, the answer follows `@aventara/core` 1.0.0-rc.19's order of questions. A refusal that depends on the row (no grant covers this row) answers not found for a row outside the caller's scope or one that does not exist. A refusal that does not depend on the row, such as writing a field no grant ever writes or an action no grant allows at all, answers `403 A4002` for any row, existing or not, so it reveals nothing about the row.

A framework after hook (a pipeline stage that returns `{ result }`) gives Access's per-row read checks nothing to
re-check: they ran before the hook, on the rows the operation read. A hook must return only values the caller may read. The answer is still projected to the caller's select and the layer's exposure, so a field the caller did not select never appears; only values in selected fields can be wrong.
Access does not look at what a hook adds, replaces or reads from elsewhere.

- A relation and its reference fields are governed together, with one mode. `.govern("Post", ["author"])` without
  `"authorId"`, or the reverse, is refused when the rules compile.
- A field governed twice with two modes is a type error, and refused when the rules compile.
- A field governed as `"read"` that is unique (one of its Resource's identifiers) still tells writers which values
  exist: a write that sends a value another row holds fails on the duplicate. Compiling the rules or building the
  engine warns `ACCESS_READ_GOVERNED_UNIQUE`. Govern it as `"both"`, or accept the leak.
- `fields` on a Resource with no governed field is a type error that says what to do.
- Access governs Better Auth's `User.role` and the organization `member` table's `role` as `"write"` itself
  ([Better Auth's tables](/docs/auth-tables)).

`write: { except: [...] }` keeps fields out of what a create or an update may set. A relation and its reference fields
are locked together.

## Answers that tell a hidden row exists

A read scope hides a row's content. Some answers still differ between a row the caller cannot read and no row at all,
which tells the caller that the row exists, and sometimes its id. Look for these wherever rows are private.

### A unique value the caller chooses

When a caller may create a row with a key they choose, or set one by an update, the key's uniqueness tells them
whether it is taken. It is the availability check a sign-up form makes ("that username is taken"), and no wording of
the refusal can hide it. On a Resource whose rows the caller cannot all read, it tells them that a hidden row holds
that value:

- **A create that sends the key.** `id` is writable on create unless something keeps it out. A database default
  (`@default(cuid())`) only fills it in when the caller sends none. With each user's notes private, `Note.create.one`
  with the id of another user's note fails on the duplicate (`409 A2008`), and with a free id it is created (`201`).
- **An update that sets it.** `Note.update.unique` on the caller's own note with `data: { id }` naming another user's
  note fails on the duplicate (`409 A2008`); with a free id the note is renamed (`200`).
- **An upsert, or a nested `$connectOrCreate`, by a key the caller sends.** An upsert whose `where` names a hidden note
  is refused (`403 A4002`); with a free id it creates the note (`200`). A `$connectOrCreate` of a hidden row is
  refused; with a free key it creates the row where the caller may create it. Framework 1.0.0-rc.26 words every
  such refusal one way ("The policy does not allow this request on that row."), so where the free key is refused
  too, the pair answers alike.

What it costs depends on the key. With random ids the server makes and no caller can guess (`@default(uuid())` or
`@default(cuid(2))`), a caller can only confirm an id they already hold: they learn nothing by trying ids. A server-made
id is not enough on its own: a sequential one (`@default(autoincrement())`) or a time-ordered one (`@default(cuid())`,
version 1, whose neighbours can be worked out) can be guessed, and an upsert or a `$connectOrCreate` by such ids counts
the hidden rows and tells which exist. Use random ids on a Resource whose rows callers cannot all read; Access reads
nothing of how an id is made and cannot warn about it. The other risk is a unique value someone can guess (a slug, an
email, a username) that callers may write on rows they cannot read. For such a field, either accept the availability
check, as any sign-up form does, or do not let callers write it.

An update writes only part of a composite unique key and keeps the rest from the row, which the caller knows: with
`@@unique([campaignId, slug])`, a player who may rename the slug of their own note tests the slugs of the campaign's
hidden notes. So an update grant that writes one part of such a key is the same check, and Access warns about it.

Make the ids the server's: keep `id` out of every create grant and every update grant on the Resource.

```text
.grants(({ grant, me }) => [
  grant("signedIn", ["read", "update", "delete"], "Note", { where: { authorId: me.id }, write: { except: ["id"] } }),
  grant("signedIn", "create", "Note", { where: { authorId: me.id }, write: { except: ["id"] } }),
])
```

A create or an update that sends an `id` is then refused `403 A4002`, whatever the id, once every grant for that action
on `Note` keeps it out. While one grant may let the caller set it on some rows (a row role, a `where`, an `in`), the
framework checks the field on the row the write leaves, after the database refused the duplicate: a taken id still
answers `409` and a free one `403`. That holds for a create too: one that links a row (`$connect`) is checked after the
insert. The framework holds a write to the union of the caller's grants for its action, so two grants that each lock
another part of a composite identifier still let the caller set the whole of it. `.govern("Note", { id: "write" })`
locks it for every grant at once: only a grant that names `Note.id` sets it. An upsert and a `$connectOrCreate` stay as
they are: by a random server-made id, they can confirm only an id the caller already holds.

A unique field a caller must set cannot be locked: the TTRPG DM seats a player by `campaignId` and `profileId`, a unique
pair. Nothing leaks there because whoever may read a campaign may read its members too: a DM or a player reads
`Campaign` through their role in it, and every `Member` of it through the same role (`in: "campaign"`). A seat that
names a campaign the DM cannot read is refused before the insert, alike for a taken and a free pair; one that names a
campaign they play in reaches the insert and may meet the duplicate, but only of a member they already read. Give
every signed-in user read on `Campaign` while members stay private, and a `$connect` of any campaign would reach the
insert, so the duplicate would tell who sits where.

The TTRPG example (`examples/ttrpg/src/access.rules.ts`) locks `id` in every create and update grant, and its proof
(`test/proof.existence.spec.ts`) checks over HTTP and MCP that a create or an update with an id answers alike, taken or
free, that an upsert and a `$connectOrCreate` still work on the caller's own rows, and pins the known behaviour of an
upsert or a `$connectOrCreate` by a hidden id.

Compiling the rules or building the engine warns `ACCESS_READ_GOVERNED_UNIQUE` once per Resource and action (create,
update) whose grants let callers who may not read every row choose a whole identifier (the primary key or a unique
field). Callers who may read every row learn nothing new, and no warning is printed for them; no other grant condition
quiets it. The grants of callers who never meet count together: two grants to roles no caller holds at once, each
locking another part of a composite identifier, still warn. Access sees its own rules only: an id the framework's
`exemptions` or a compute stage keep from the caller closes the create too, but Access still warns, so lock it in the
rules as well.

### A to-one relation to a row the caller cannot read

A wiki shows published pages to everyone and drafts to staff. A published `Race` links to a `LoreEntry` that is still
a draft (`Race.loreEntry`, an optional to-one relation held in `Race.loreEntryId`). For a signed-out caller:

- `Race.find.first` with `include: ["loreEntry"]` answers `403 A4002` for the whole request when the entry is a draft,
  and `loreEntry: null` when the race has none. The framework never answers `null` for a related row outside the
  scope.
- `Race.find.count({ where: { NOT: { loreEntry: null } } })` counts the race with the draft: a `null` test asks only
  whether a related row exists (a limit the framework documents).
- `select: ["id", "loreEntryId"]` returns the draft's id, since the reference field is an ordinary field.

Each tells which races have an unpublished story. A to-many relation does not: it leaves the rows the caller cannot read
out. So govern the relation and its reference field together, open them only to the roles that may read every target,
and read the link from the to-many side:

```text
.govern("Race", ["loreEntry", "loreEntryId"])
.grants(({ grant }) => [
  grant("anyone", "read", "Race", { where: { published: true } }),
  grant("anyone", "read", "LoreEntry", { where: { published: true } }),
  grant("staff", ["read", "create", "update"], "Race", { fields: ["Race.loreEntry", "Race.loreEntryId"] }),
  grant("staff", ["read", "create", "update"], "LoreEntry"),
])
```

Every signed-out select, include or filter of `loreEntry` or `loreEntryId` now answers `403 A4002`, on every race alike,
and a default read leaves both out. The page asks for the published story from the entry's side,
`LoreEntry.find.first({ where: { races: { some: { id: raceId } } } })`, or reads a published entry with
`include: ["races"]`: a draft is simply not there. Govern every to-one relation whose target can be hidden from someone
who reads the parent, not only those whose target is hidden today.

The other way is to rule the target so it is readable wherever the parent is: a race that may link only to a published
entry, and an entry that cannot be unpublished while a published race links to it, hide nothing behind the link. Take
it only when the write rules enforce both halves.

## A rule within the framework's limits

Aventara holds every condition the engine hands it to the root configuration's structural limits when a request uses
it: `limits.maxBooleanNodes` (default 50: one per key of the `where`, at every level), `limits.maxNestingDepth`
(default 12: the `where` is one level, and each `AND`, `OR`, `NOT`, relation and scalar `not` one more) and
`limits.maxJsonDepth` (each array or object in a compared Json value). A layer's own `limits` never apply to a rule's
condition. One over a limit answers the request that uses it `A3000`, and only the requests that use it.

From framework 1.0.0-rc.26 Aventara tells the engine those limits when it builds the Framework (`hosted({ held,
limits })`), and Access checks there, once, every condition the rules can hand it. Rules that could hand one over a
limit are refused with an `AccessError` (`ACCESS_POLICIES_INVALID`), and `createFramework` fails with it:

```text
Aventara Access: the read scope on Note, from the rules "Note/read/signedIn#1", "Note/read/signedIn#2", is 7 boolean nodes, over maxBooleanNodes (5): the framework would answer every request that uses it A3000. Split a rule, write it with fewer conditions, or raise the root configuration's limits
```

What the framework is handed, and what is measured, each in the form the engine writes it (null-safe, a role list's
`has` as its four patterns):

- **A scope** (`scopeOf`, for read, update and delete): the `OR` of the grants that hold for the caller, AND NOT the
  denies with a `where` that apply. A row role, `anyone` and `signedIn` hold for every signed-in caller, so their grants
  always join the `OR`; a global role is taken as held (a caller may hold all of them), except one whose grant there
  holds unconditionally, since that makes the scope `true`. A signed-out caller is measured too (the `anyone` grants).
- **A field grant** (`fieldsOf`'s `perRow`, for read, create and update): per field, the `OR` of the grants that open it
  (a governed field: those naming it; a field some grant locks: those not locking it). A create grant reaches the
  framework whole this way.
- **An `exists` question**, asked about a row: one grant's condition (with its `after` for an update), or one deny's,
  beside the row's identifier; or a to-one step's condition beside the references that name its target.

Each origin (client, agent, application) is measured on its own, since a role or a deny's `if` may compare it. A
claim an `if` compares is taken to hold, so two denies whose `if`s compare claims no caller holds together are counted
together, which can refuse rules that never reach a limit; it errs that way on purpose. Split a refused rule into two
grants, move part of it into a row role, or raise the root's limit. On an older framework, which names no limits,
nothing is checked. The check runs once, when the Framework is built (about 2 ms for the TTRPG example), and costs
nothing per request.

## A membership's role is a list

Better Auth's organization plugin keeps a member's roles in one column, joined by commas: `employee,owner` is an
employee and an owner. Under `createAccess` or [the plugin](/docs/better-auth-plugin), the rules read that column (the
organization plugin's `member.role`, whatever your schema calls its Resource) as a list, with the operators Prisma has
for a scalar list:

| Condition | The rows whose role list |
|---|---|
| `role: "owner"`, or `{ has: "owner" }` | holds `owner`: `owner`, `admin,owner`, `employee,owner`; never co-owner, owner2 or owners |
| `NOT: { role: "owner" }` | holds no `owner` |
| `{ hasSome: ["owner", "admin"] }` | holds at least one of them |
| `{ hasEvery: ["owner", "admin"] }` | holds both |
| `{ isEmpty: true }`, `{ isEmpty: false }` | holds no role, holds a role |
| `{ equals: ["owner", "admin"] }` | is exactly these roles, in any order: `admin,owner` and `owner,admin`, never `owner` or `admin,member,owner` |

```text
orgOwner: {
  on: "Organization",
  where: { memberships: { some: { userId: me.id, role: "owner" } } },
},
grant("orgAdmin", "update", "Membership", {
  where: { organizationId: me.org, NOT: { role: { hasSome: ["owner", "admin"] } } },
  fields: ["Membership.role"],
}),
grant("orgManager", "create", "Membership", {
  where: { organizationId: me.org, role: { equals: ["employee"] } },
  fields: ["Membership.role"],
}),
```

Access asks the database with exact matches on the stored list: the whole value is the role, or the role stands
between the start or a comma and a comma or the end (`equals "owner"`, `startsWith "owner,"`, `endsWith ",owner"`,
`contains ",owner,"`). The framework checks at startup that the role field can be filtered with these four operators.
`can` reads a row the same way. Prisma itself takes no bare value on a scalar-list field (only `has`, `hasSome`,
`hasEvery`, `isEmpty` and `equals`); Access reads a bare role name as `has`, so a rule written `role: "owner"` keeps
working and now also matches a member who holds owner beside another role.

`equals` with a list is Prisma's list equality, order aside: the list holds exactly these roles. Access asks it as
`in` with every order the stored list can take (`{ in: ["admin,owner", "owner,admin"] }`), so it names at most five
roles, each once, each a name with no whitespace or comma; an empty list is refused when the rules compile (write
`isEmpty: true`). A stored list that names a role twice (`owner,owner`, which Better Auth's own API can store) is not
exactly `["owner"]`. `equals` with a string (`{ equals: "owner" }`) is the bare value: `has`.

Refused when the engine is built, with `ACCESS_POLICIES_INVALID` and the rule's name:

- `{ not: "owner" }`, `in` and `notIn`. They compare the whole stored string, so `employee,owner` passes
  `{ not: "owner" }`. Write `NOT: { role: "owner" }`, `NOT: { role: { hasSome: [...] } }`, or `equals: [...]` for an
  exact set. A null test (`role: null`, `{ not: null }`) is kept, and so is an `in` that lists every order of one set
  of roles, which is what `equals: [...]` compiles to.
- A role name with whitespace, a comma, `%`, `_`, `\` or a capital ASCII letter. Prisma writes `startsWith` and
  `contains` as SQL LIKE and escapes neither `%` nor `_`, and SQLite's LIKE ignores the case of ASCII letters, so a
  role a rule compares holds none of them. `""` in `has`, `hasSome` or `hasEvery` is refused when the rules compile:
  a list without roles is `isEmpty: true`. A `me` value that is no such role name
  counts as missing ([Missing values fail closed](#missing-values-fail-closed)).
- In a create or update grant that names the role (`fields: ["Membership.role"]`), a condition that holds a role in
  the list the write sets: `where: { role: "employee" }` would let a manager write `employee,owner`, which holds
  employee. Say what the grant may hand out instead: `equals: ["employee"]` for exactly that set (the way to say
  "employees only"), `NOT: { role: { hasSome: [...] } }` for anything without the roles it may not give, or
  `isEmpty: true`. `{ equals: "owner" }` and `hasSome` are refused there like the bare value, and so is
  `NOT: { role: { equals: [...] } }`, which lets any other list through. The same goes for a row role held on the
  membership itself. A condition that reaches a
  membership through a relation (the caller's own, through `in: "organization"`) reads other rows than the one
  written, and is read as a list like any other. The check reads each comparison on its own: a grant that names the
  role and compares it nowhere, or an `OR` with a branch that does not compare it, may write any list, as any grant
  without a condition may write any value. Give every grant that names the role a bound in each branch.
- Each governed field an update changes must be writable by a grant that covers the row both before and after the
  update; each field on its own, so two changed fields may be written by two grants, and the rows in between are not
  checked. With
  `grant("staff", "update", "Membership", { in: "organization" })` beside the bounded grant that names the role, the
  staff grant covers an update of anything else, never one that changes the role: that one must meet the bounded
  grant. The same goes for every field governed for writing, and for a field a grant's `write.except` locks.

The text operators (`contains`, `startsWith`, `endsWith`, `lt`,
`gt`, `mode`) are no operators of a rule at all: the rules refuse them when they compile.

A write through Aventara stores the list's form. A create or an update that sets a membership's role to anything else
is refused with `A4002`: the role names, joined by single commas, none twice, with no whitespace and no capital ASCII
letter, or `""` for no role. The order is free. SQLite's LIKE ignores the case of ASCII letters, so on SQLite a
stored list OWNER,member would hold `owner` in a scope. Every update of a membership is checked on the row it leaves, so
on a database without interactive transactions an update of a membership is refused. Better Auth's own API stores
each role trimmed, so its lists read the same way; keep its role names lower case too, or SQLite's scopes find a role
that differs only in case.

A row stored some other way (by an older Better Auth, by hand, or with capitals through Better Auth's API) can read
differently from Better Auth's own reading, which trims each role and drops the empty ones. ` owner` and `owner ,x`
hold no `owner` here; `,owner` and `owner,,admin` hold it, but are not exactly `equals: ["owner"]` or
`equals: ["admin", "owner"]`, and neither is `owner,owner`; a list with a capital letter, such as OWNER,x, holds the
capitalised role, and on SQLite `owner` too in a scope. Rewrite such rows in the list's form before you rely on rules over them.

The reading is Better Auth's table's: an engine of your own (`createAccessEngine`) and a generated client compare the
column as one string, where `has` is `equals`. On any other string field, `has` is `equals` too. Better Auth's admin
plugin keeps `user.role` as a list as well; Access does not read that column as one yet: compare it with whole
values.

## The principal type

`.principal<…>()` types `me` in every callback. Without it, `me.sub` in a `where` and `claims` in a role are type
errors. There are two ways to use it:

- **Your own type**, as above. With `createAccess`, you then pass a `principal` function that maps the verified token to
  it.
- **The token's identity.** `AccessIdentity<typeof claims>` is `{ sub, claims }`, exactly what a verified token carries.
  Pass the same `claims` object to `createAccess` and leave `principal` out.

```ts
// src/identity.policies.ts
import { definePolicies } from "@aventara/access";
import type { AccessIdentity } from "@aventara/access/auth";
import { model } from "./generated/aventara/discovery.artifact.js";

/** The claims a token carries beside `sub`, by type. */
export const claims = { role: "string", banned: "boolean" } as const;

export const identityPolicies = definePolicies(model)
	.principal<AccessIdentity<typeof claims>>()
	.grants(({ grant, me }) => [
		grant("signedIn", "read", "User", { where: { id: me.sub } }),
		grant("signedIn", "create", "Note", { where: { authorId: me.sub } }),
	])
	.denies(({ deny }) => [deny("*", "*", { if: { claims: { banned: true } } })]);
```

## Asking the engine

The engine answers four questions. Each states `principal`, `origin` and `resource`:

```ts
// scripts/fields.read.ts
import { type Principal, policies } from "../src/access.policies.js";

const engine = policies.engine();
// Every boolean claim a deny compares, as a token Access issues carries it.
const pat: Principal = { id: "pat", claims: { banned: false } };

// The fields pat may read on User.
console.log(
	engine.fieldsOf({ principal: pat, origin: "client", resource: "User", access: "read" }),
);
// The fields pat may set when she updates a Note.
console.log(
	engine.fieldsOf({
		principal: pat,
		origin: "client",
		resource: "Note",
		access: "write",
		action: "update",
	}),
);
```

| Method | Answers |
|---|---|
| `can(question)` | Whether the principal may do `action` on `resource`; on `row` when one is given |
| `scopeOf(question)` | The rows the principal may read, update or delete: `true`, `false`, or an Aventara `where` |
| `fieldsOf(question)` | The fields usable on every reachable row (`always`), and those usable on some rows only (`perRow`) |
| `grantsOf(question)` | The update grants that cover a row before an update ([Updates](/docs/updates)) |
| `explain(question)` | In development, which rules took part in a `can` decision. It throws when `NODE_ENV` is `production`. |
| `checkBeacons(reader, pins, environment)` | The startup beacon check ([Beacons and `foreign`](/docs/beacons-and-foreign)) |
| `hosted({ held, limits })` | Called by Aventara when it hosts the engine: checks the rules against the Resources it holds a written reference to ([Writing a reference needs read on its target](#writing-a-reference-needs-read-on-its-target)), and every condition the rules can hand it against the framework's limits ([A rule within the framework's limits](#a-rule-within-the-frameworks-limits)) |

The engine also holds `governed` (the fields governed for reading, by Resource), `afterChecks` (the Resources whose updates are
checked after the write) and `paths` (the relation paths and operators each rule filters on) ([Reference](/docs/reference)).

`fieldsOf` takes `access: "read"`, or `access: "write"` with an optional `action` (`"create"` or `"update"`). Anything
else is refused with `ACCESS_QUESTION_INVALID`.

A rule reads a NULL as SQL does, with three values, and an unknown never admits (from Access 1.0.0-rc.12). A
comparison with a NULL field is unknown, `not` included; `NOT` of an unknown is unknown; `AND` and `OR` combine them as
SQL does. An empty list is a definite answer: `in: []` is false and `notIn: []` true, NULL included, at any depth. A
to-one relation with no row behind it (a NULL reference, a reference to a row that is not there, a back side with none)
is false, and its `NOT` true. So a NULL never moves a row into a grant or past a deny, at any depth:

- A grant admits a row only where its `where` is true, which is what Prisma's `findMany({ where })` returns for it. A
  NULL row matches a grant only through `{ field: null }`: to let NULL rows in, say so, `{ OR: [{ authorId: me.id },
  { authorId: null }] }`.
- A deny lets a row through only where its `where` is definitely false. Where the deny's `where` is unknown, because
  of a NULL its comparison reads on the row itself, through a to-one relation or under a `NOT`, the row stays
  refused: `deny("update", "Post", { where: { status: { not: "PUBLISHED" } } })` refuses a post whose `status` is
  NULL, and so does `{ NOT: { status: "DRAFT" } }`. Before 1.0.0-rc.12 such a deny let the NULL row through.
- To let NULL rows through a deny, write the NULL case into it so the deny is definitely false there: beside the
  comparison, `{ AND: [{ status: { not: "PUBLISHED" } }, { status: { not: null } }] }`; under a `NOT`, inside it,
  `{ NOT: { OR: [{ status: "DRAFT" }, { status: null }] } }`; through a to-one relation, on the related row,
  `{ campaign: { AND: [{ state: "ARCHIVED" }, { state: { not: null } }] } }`. A row with no related row behind the
  step passes that deny as it is (the step is false).
- `{ status: null }` is IS NULL and `{ status: { not: null } }` is IS NOT NULL: never unknown.
- `some` and `none` count the related rows the condition matches, and a related row whose compared field is NULL
  counts against the rule where unknown must not admit: a deny's `some`, a grant's `none` and a grant's `NOT … some`
  also cover a row with such a related row (on any framework release from Access 1.0.0-rc.12; framework 1.0.0-rc.25
  reads them so as well, [Upgrading](/docs/upgrading#framework-100-rc25)). To keep such rows, write the NULL case into the related condition:
  `{ visibility: { equals: "DM_ONLY", not: null } }`. In a grant, `every` holds only when the condition is definitely true on
  every related row: a related row whose compared field is NULL keeps the grant from matching, where Prisma's
  `every` lets that row pass; a relation with no related row still holds it. To let NULL related values pass in a
  grant, write the NULL case into the condition: `notes: { every: { OR: [{ visibility: "PUBLIC" }, { visibility:
  null }] } }`. In a deny, a related row whose compared field is NULL keeps the deny's `every` applying, so the row
  stays refused. Under a `NOT` the two swap.
- Prisma refuses a list that holds `null`, and so does Access: the rule is refused when it compiles. Compare with
  `null` on its own: `{ OR: [{ status: { in: ["DRAFT"] } }, { status: null }] }`, or `{ status: { not: null, notIn:
  ["DRAFT"] } }`.
- Framework 1.0.0-rc.25 reads every scope and per-row grant the same way, in every request: a row is inside it only
  when the whole condition is definitely true. Framework 1.0.0-rc.4 to 1.0.0-rc.24 could take a NULL row as inside
  a scope: upgrade the framework packages ([Upgrading](/docs/upgrading)).
- An empty condition below the root (`NOT: {}`, `{ campaign: {} }`, `{ OR: [{}] }`, an empty `AND: []` beside other
  members) is refused when the rule compiles: Prisma drops an empty filter there, so the rule would not mean what its
  `findMany` returns. A root `where: {}` is every row, as in Prisma. To ask that a related row is there, compare its
  reference: `{ campaignId: { not: null } }`.
- A grant's `in:` to a row role whose `where` is empty reads as "has a related row", as Prisma's
  `{ rel: { is: {} } }` does (not the unwrapped `{ rel: {} }`, which Prisma drops): it is never negated, so it never
  widens.

`can` and `scopeOf` keep the same rows. `scopeOf` writes each deny where it is definitely false: `NOT` pushed down to
the comparisons and each one inverted, so `deny … { status: { not: "PUBLISHED" } }` becomes `{ status: { equals:
"PUBLISHED" } }` and `{ topic: "x" }` becomes `{ topic: { not: "x" } }` (SQL's `topic <> 'x'`, never true on NULL, with
no IS NULL branch). A to-one step becomes "no related row, or one where the condition is definitely false". A
`where` that matches no row is written `{ OR: [] }`.

Next: [Updates](/docs/updates), or [createAccess](/docs/create-access) to put the rules behind Better Auth.
