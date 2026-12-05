---
name: reasonr-acl
description: Link bounded contexts of a ReasonR model through ACLs — actors of another context, ACL queries for prepare and scopes, reactions to another context's events in the same unit of work, local copies of another context's records, translating identifiers, and extracting a context. Use when a context needs another context's data or must react to its events, or on E1407, E1414, E0510 or E0217.
---

# Linking bounded contexts

A bounded context owns its names. Another context's types, ids, commands and queries are visible only in an ACL of the receiving context (`<other>.acl.rr`, `acl Other`), and the ACL translates them into the receiving context's own names (E1407 otherwise). The whole project is checked at once: an ACL needs both sides (E1414).

## What an ACL holds

```rr
# contexts/Drivers/organization.acl.rr
acl Organization
  ## An employee acts as staff here
  actor Staff = Organization.Employee

  ## A query the receiving context calls in prepare and in scopes
  query staffBases(staff Staff.Id) StaffBases
    …Organization.Employee.reach(employeeId: Organization.Employee.Id(staff))…

  ## A reaction: runs in the unit of work of the event
  on Organization.Base.opened
    [Base.Id(id)].record(baseName: baseName)
```

- **Actors**: `actor Staff = Organization.Employee` — the same person, the receiving context's type. Two actors one source actor acts as are one user. A context whose actor is the user of another context declares it too (`acl Riders` / `actor Rider = Riders.Rider` in Booking and Payments): a test that acts as `Riders.Rider.Id` then calls Booking's rider commands, and `me` in their `prepare` is Booking's rider.
- **ACL queries**: they call the other context's *private* queries (lowercase, no access list) and translate the result into the receiving context's values. The other context exposes a private query for exactly what is needed (`reach`, `stateOf`, `partOf`), not its fields.
- **Reactions**: `on Other.Type.event` runs in the same unit of work as the event, so both changes commit together. `id` is the source record's id; the event's parameters are in scope. A reaction calls the receiving context's private commands.

## Reading another context's data

| Need | How |
|---|---|
| A command checks something before it runs | `prepare` calls an ACL query; the answer is a snapshot journaled with the command |
| A scope needs the caller's bases or account | the scope's body calls an ACL query (reads by id only) |
| Lists, pickers, filters and cards show the other context's record | keep a **local copy** fed by reactions |

### A local copy

When a context shows, filters by or picks another context's records, it keeps its own aggregate of them, fed by the other's events:

```rr
# contexts/Drivers/mirrors.rr
## A base of the company, which drivers work with
aggregate Base
  id uuid
  name string
  archived bool

  @text
  index byWords(name)

  command record(baseName string)
    recorded(baseName: baseName)

  command archive(flag bool)
    archivedSet(flag: flag)
  …
  query(Staff, admin) Find(text string?) list<BaseOption>   # the picker
  query nameOf(baseId Base.Id?) Label                       # a list's column
  query stateOf(baseId Base.Id) BaseState                   # prepare
```

- The source's events carry what the copy needs. If a receiver needs a derived value (a vehicle's "Toyota Camry, white", its class's code), the source computes it in `prepare` and passes it in the event: the receiver never reads the source's other records.
- Ids translate one to one: `Base.Id(id)` in the ACL and in tests only.
- The copy is a private part of the context: its commands are lowercase, its queries are pickers and private helpers.

## Rules that bite

- A command reads only the existence of another aggregate (`![x]`), never its fields (E0217): read them in `prepare` through a private query.
- A query reads records of its own type only (E0510): call the other type's private query (`VehicleModel.partOf(modelId: m)`).
- A rule calls no queries (E0303).
- Two contexts may have types of the same name (`Organization.Base`, `Drivers.Base`). In an app, a short name must be unique in the project: write `Organization.Base.Find(text: text)` and `Drivers.Base.Id` in the app's `default`s.
- An ACL query may only call private queries of the other context; a public one is for clients.
- An ACL reacts to an event once (E0101): every reaction to it goes into one `on`, with `if` and `match` inside (`match entryKind` for a ledger line of several kinds).
- A counter that shows a name another context owns gets it through the local copy: the fact goes to the copy (`[Base.Id(b)].tally(day, t)`), which passes its own name on (`BaseDay.count(named: name, …)`) — a command cannot read the copy's fields, and an event of the source rarely carries the name.

## Extracting a context

1. Write the new context's aggregates and move the commands.
2. For each read the old code made across the line, choose: an ACL query (in `prepare`), a local copy (lists, pickers, filters), or an event parameter (derived values).
3. Move the reactions: the source raises the event, the receiver's ACL reacts.
4. Keep the tests: a cross-context scenario runs the source's commands in `given` and checks the receiver's queries in `then`.

## Invariants across contexts

A reaction's error cancels the source command: the owner of an invariant enforces it in the reaction, and the source shows a friendly error first from `prepare`. A rider's booking with points: Booking checks the balance it read in `prepare` (`notEnoughPoints`), Riders' `spend` refuses an overdraft in the unit of work (two bookings at once); a member's ride over the monthly limit is refused by Corporate's reaction (`overLimit`), so the ride is not booked. A reaction needs the ids it acts on in the event: a promo code is keyed by its code (`PromoCode.Id(code)`), so the booking's event carries the code, not another context's id.

## Tests

A reaction is tested through both sides: the source's command in `given` or `when`, the receiver's query in `then` (`Driver.Details(...).matches(baseName: "North Lamar")` after `[b1].Open(...)` in Organization). A copy's archived flag is tested by archiving the source.
