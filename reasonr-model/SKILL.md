---
name: reasonr-model
description: Write or change a ReasonR model (*.rr files): bounded contexts, aggregates and actors, commands, events, errors, queries, ACLs, roles, reference data, tests. Use when a task adds or changes business logic in a ReasonR project (reasonr.yaml, src/contexts/…), or when `reasonr check` or `reasonr test` fails.
---

# Writing a ReasonR model

A ReasonR model is the business logic only: the engine stores, scales, serves the API and the UI. You write aggregates that change by events, commands that check rules and raise events, queries that read, and ACLs that link bounded contexts. Read the language in brief first, from the installed compiler, so it matches its version: `reasonr docs rules` (the rules with their reasons), `reasonr docs recipes` (the usual tasks with a model that builds), `reasonr docs process` (where to stop for people and what to order from them) and `reasonr docs cheatsheet` (the syntax, the catalog and what the language does not have, about 7k tokens); `reasonr docs --all` is all of it. The RFC (`06-specification/rfc/` of `reasonr-docs`, a file per § section, about 80k tokens in all) is for details, by its § numbers; the rules that agents break most are in the compiler's `AGENTS.md`. This skill is how to work, and what to watch for.

## The work loop

1. Edit `*.rr` files.
2. `reasonr fmt -w src`.
3. `reasonr check --format json`. Apply `fixes` with `edits` as they are; otherwise `reasonr diag explain <code>`. Repeat until exit code 0 **and no warnings**: a warning (W1240 no index, W1302 unreachable screen, W1001 unused field) almost always means a mistake.
4. `reasonr test` (or `reasonrd test src`), then `--driver memory,api,web --coverage model,transitions,ui` before you finish. A stage is done when every test passes on `memory`, `api` and `web` and the coverage lists no place.

Check the whole project, never one context: an ACL needs both sides (E1414 otherwise).

## Shape of a bounded context

```
src/contexts/Fleet/
  context.rr                    what the context is, its common types
  model/make.rr                 one aggregate per file, with its row and details values
  model/staff.rr                the context's actor for the staff, its permission groups
  acl/auth.acl.rr               acl Auth: actor Staff = Auth.User
  acl/organization.acl.rr       acl Organization: actor, ACL queries
  screens/office.rr             screens of the app(s); screens/driver.app.rr an app's layout
  primitives/vehicle.rr         the context's own primitives (binds its types by short names)
  i18n/texts.de.rr              translations
  tests/fleet.test.rr           acceptance tests
  tests/office.test.rr          tests that go through every screen place
  demo/, perf/                  demo scenarios (demo "Name"), load tests
```

The folders only group: the compiler reads the context with every folder, and a file's kind is its suffix (`*.acl.rr`, `*.test.rr`, `*.fake.rr` …). A small context may keep its files at the top.

A context owns its names: another context's type, id or command is visible only in an ACL of the receiving context (E1407); the reasonr-acl skill is how contexts link. A context with no model yet is a directory with a `context.rr` of comments.

Idioms every context includes (`Archivable<Who>`) are traits in the project's `src/traits/`, written once; a context's own trait is for that context only.

## What a command may not do

- Read fields of another aggregate (E0217). It may check existence (`if ![x]`), call commands (`[x].cmd(…)`), and read what it needs **before** the unit of work in `prepare` (queries of its context, ACL queries of others). Prepared data is a snapshot: invariants stay with the owner.
- Return a value. A create command (`@create`) gets its id from the engine; results go back as notifications.
- Call a query in its body (E0303), wait for an external system, change fields outside an event.
- Stop on an error: errors collect; write `if hasErrors` / `return` after the checks. Collecting several errors at once is a feature: test it.

## Names

- Fields, parameters and variables never share a name (E0103): `name` field, `makeName` parameter, `newEmail` for the `email` field.
- The fields of a details value are named like the parameters of the command that edits them (`MakeDetails.makeName` ↔ `Rename(makeName)`), so the UI fills the edit form.
- A search parameter is never named like the field it filters: `.where(archived == showArchived?)`.
- `check`, `rule`, `role`, `test`… are keywords: a private command is `validate`, not `check`.
- `{` in a string is interpolation: a regex quantifier is `[0-9]{{2}}`.
- Every name of a test file is global to the project: `let` at the top of a test file is shared by all tests. Keep shared fixtures in one file (`fixtures.test.rr`).

## Queries and indexes

- A search goes by declared indexes; W1240 gives the index to add. Add it.
- Optional filters: `.where(city == inCity? && archived == showArchived? && bookedAt >= since?)` — `?` drops the condition when the value is `none`, with any operator. A value that may be `none` without `?` is E0504: write `?` only for a filter the user may leave empty; when the value must be there (the asker's account), check it is not `none` before the search, or a missing one returns every record. `.filter(…)` is gone (E0513, its fix rewrites it).
- Word search: `@text index byWords(name)` and `.where(byWords.matches(search))`.
- A list query (`page<Row>`) feeds a table; a value query by id (`Details`) feeds a card and is what tests match.
- A private query (`stateOf`, `byCodeOf`) is how an aggregate answers another type or a scope without exposing fields.
- A query reads records of its own type only (E0510): `VehicleModel.partOf(modelId: m)`, not `[m].name`, in a query of `Vehicle`. A rule calls no queries.
- There is no `?:`: compute a value with `let` and `if`. Strings have `trim`, `lower`, `upper`, `startsWith`, `contains`, `matches` — no `replace`: validate the form you accept instead of rewriting it.
- An aggregate is never deleted: a removed record is a flag (`removed bool`) its queries leave out.

- An identifier converts only to the type of a projection based on it, or in an ACL: a driver's chat is the driver actor's part (`actor Driver` in `chat.rr` with the chat's fields and commands), not a `Chat` keyed by the driver's id.
- A condition takes stored fields: `.where(id in ids)` is E0501 — read the records of a set of ids in a loop (`[b]?.name`).
- An event body is assignments only: what depends on the state (the unread count, a flag that stays on) is computed in the command and passed in.

## Access

- Roles (`role admin`) come from the identity provider. An actor is an aggregate whose id is the user's.
- A user of the `Auth` module acts as an actor of a context through its ACL: `acl Auth` / `actor Staff = Auth.User`. Every signed-in user does, so an actor type alone is not a permission.
- **The apps' actors**: a test acts as the app's actor (`.as(e1)` for the Office's `Organization.Employee`, `.as(tEmma)` for the Rider app's `Riders.Rider`), and the web driver opens the apps whose actors include it. A context whose commands those people call declares the mapping in its ACL (`actor Agent = Organization.Employee`, `actor Rider = Riders.Rider`), besides `= Auth.User`; without it `command(self)` is `forbidden`.
- `prepare` may use `me` only in a command with actor access (`command(Agent)`), never `id`: a `command(self)` needs what it looks up as a parameter or kept in its fields.
- Configurable roles (`@configurable` actor with a `grants` query) make permissions data, and scopes limit the records a caller sees: the reasonr-access skill. See [references/access.md](references/access.md) for the staff pattern across contexts and the invitation flow.

- `me` of a caller who passes by a role (`command(Staff, admin)` called by `admin`) is none: what reads the staff member's name gets an empty one.
- **Agents call public methods as MCP tools.** `##` is the documentation for people; `@mcp("…")` above a public command or query is what an agent reads to decide when to call it: say when to use it, what to ask the user first, what happens. `@mcp("…")` in front of a parameter describes it; `@mcp(hidden)` keeps a method from agents (a bulk admin action). W1011 lists the methods without one.
- **Sensitive data** — personal data, payment tokens, API keys — is `@sensitive` on the field and on every parameter it travels through (`reasonr sensitive` maps it).

## Idioms

See [references/idioms.md](references/idioms.md):

- reference data with an `Archivable<Who>` trait (archive, never delete);
- a singleton (`id string`, `Company.Id("company")`) and a counter row (`id CityDayKey`, `CityDay.Id(CityDayKey(…))`);
- validation in a private `validate` command;
- a reference to another context's record by a stable code, checked in `prepare` through an ACL query;
- state machines for lifecycles (`machine`, `@when`), with `wrongState` in tests;
- records keyed by what people type (a promo code, a voucher's number: `id string`), created through a singleton that issues them (`[Promotions.Id("promotions")].CreateCode(code: …)` → `[PromoCode.Id(code)].create(…)`): a form cannot type a new record's key;
- a fan-out to many records (`fanout(over: Driver.audience(bases: b), run: announce(…))`): the query and the command are the run's type's, the caller's `fanoutProgress` counts the rows reached; an announcement withdrawn leaves the feeds by another fan-out over its feed items; a test moves the clock (`when clock(+1s)`) for it to run, and 130 drivers check the pages;
- a fake with state: setup commands set fields that its request and query bodies read (`Surge.Setup(surgeMultiplier: 1.5)`, then `query current(…)` returns it).

## Tests

- One test per public command's success and per public query, one per declared error (`--coverage model` lists what is missing). Do not write `forbidden` tests for access lists: access is declared (`command(Staff, admin)`, a role's permissions), and a test calling as someone outside the list only repeats the list — it checks nothing and breaks whenever the list changes.
- `matches` compares value objects only: check list queries through the UI (`when X.List().as(admin)` puts the step through the table's place) and the data through a `Details` query.
- A test names an error without its type (`error(notFound())`); types may share error names with the same parameters.
- `given` steps go through the test API; `when` goes through the UI on `--driver web`. A `when` that expects an error passes when the UI hides the action.
- An invalid value object cannot even be built in a test: a `check` is tested on the API, not in memory.
- A file in a test is `file(name: "license.jpg", media: "image/jpeg", size: 240000)`: no content, accepted on every driver.
- A query a form's picker searches with is reached on `web` through the form: the driver fills the form's inputs the search reads (`EntityPicker(search: Ride.ClassFares(pickupAddress: pickupAddress, text: text))`) and opens the picker. A picker outside a form (an app's `default(…, EntityPicker(search: X.Find))` used only in filters) has no such place: check through the list query of the same records.
- `--coverage ui` counts the places a `when` went through, not a `given`: an action like Archive needs a test whose `when` it is.
- A required text left empty is not sent by a form: a test of `reasonRequired` passes `" "`, not `""`, or the web step times out.
- A place's screen parameters come from the step's arguments of the same name: an action on a card screen (`AccountCard(accountId)`) whose command has no `accountId` cannot be reached by the web driver. Put such actions on a screen without parameters, with a filter.
- A row action that creates a record (a quote's row → Book) is not reachable by the web driver: book through a form, and let the form's picker show what the rows would (the fare of each class in the class picker).
- A row's actions act on the row's own record: a list of the parties of an agent's conversation puts Hold on `Channel` (`Button(Channel.Hold)`, `command(Agent) Hold()` checking the agent has the call), not on the agent with a `channelId` argument — rows keyed by one agent are ambiguous to the driver, and a row value is only a form's initial value.
- A `let` of a fixture file sees only the fixtures of contexts sorted before it (`Billing/fixtures.test.rr` cannot name Organization's `b1`): write `CashDesk.Id(b1)` in the test itself.
- A query an actor reads in `then` needs the actor to exist (`PassOffer.Find().as(maria)` after the driver applied); a query with no place for the actor in its app fails on `web` — give the actor a screen with it or read another query.
- Money in tests is what the model rounds at each step: a 20% commission of $27.96 is `round(27.96 * 20 / 100, 2)` = 5.59, and the card fee is rounded on its own before the sum.
- A form starts from data inside `With(X.Defaults)`: the form's fields take the query's same-named values (the rider's last class and payment), and the user changes them.

## Before you finish

- `reasonr fmt --check src`, `reasonr check` with no warnings (W1011 included: every public method an agent may call has `@mcp`).
- `reasonrd test --driver memory,api,web --coverage model,transitions,ui src`: all green, nothing uncovered.
- Texts for every error and enum value in `texts.en.rr`.
