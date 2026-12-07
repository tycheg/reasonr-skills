---
name: reasonr-tests
description: Write and run acceptance, demo and load tests of a ReasonR model (*.test.rr, *.demo.rr, *.perf.rr): given/when/then, errors, access and scopes, fakes, the clock, notifications and requests, the test drivers memory, api and web, UI coverage and untested transitions, extension tests. Use when a task adds behavior to a model, when `reasonrd test` fails, or when a model needs demo data or a load test.
---

# Testing a ReasonR model

In ReasonR the tests are the specification: every public command gets a success test, every public query a test that calls it, every declared error a test that raises it, every event a test whose unit raises it, every state machine transition and timer a test; `--coverage model,transitions` lists what is missing. Access lists get no tests (below). The same tests run in memory, through the API and through the apps' screens. This skill is how to write them so they hold on all three.

## A test

```rr
test "A cash ride takes the class's commission off the balance"
  given
    [blTerms].SetCommission(classCode: "economy", percent: 20.00, minFare: 10.00).as(admin)
    [blRide].Book(riderName: "Emma Wilson", riderPhone: "+15125550123", pickupAddress: "Capitol", dropoffAddress: "Airport", vehicleClass: "economy").as(admin)
  when
    [blJob].Complete().as(blMaria)
  then
    Account.Mine().as(blMaria).matches(balance: -5.59, rides: 1)
    Entry.MyLedger().as(blMaria).contains(kind: ride, amount: -5.59, commission: 5.59)
```

- `given` steps go through the test API; `when` is **one** action (E0802) — the step the web driver puts through the UI; `then` checks queries (`matches`, `contains`, `excludes`), `error(name(args))`, `notification(name(args), to: actor)`, `request(System.req(args))` (named arguments are matched, the others ignored).
- The caller is `.as(x)`: a role (`admin`, a system's role: `pbx`, `stripe`, `matching`), or an actor's id. Tests act as the **app's** actor type (an `Organization.Employee` in the office, `Drivers.Driver` in the driver app); the context's ACL maps it (`actor Staff = Organization.Employee`).
- Time moves with `clock(+31s)`: timers, timeouts and fan-outs run when the clock moves (`when clock(+1s)` after a `Publish` runs its fan-out).
- `me` of a caller who passes by a role (`command(Staff, admin)` called by `admin`) is none: a query of its name returns nothing. Test what a staff member writes as an employee (`.as(e1)` after `Enroll`), not as `admin`.

## Fixtures

- Names several tests share are `let`s in `fixtures.test.rr` of a context. A fixture file sees the fixtures of contexts sorted before it only: name another context's fixture inside the test (`CashDesk.Id(b1)`), not in your fixture file.
- Names are global across the project: prefix a context's fixtures (`blMaria`, `msNews`) so they do not clash with the others.
- Long `given` blocks repeat: generate the test file from a script with blocks (a driver approved, a ride booked) rather than copying by hand; keep the script out of the repository.

## Errors, access, scopes

- `error(notFound())` names an error without its type; when two types share a name with other parameters the test is ambiguous (E0804): rename one.
- Do not write `forbidden` tests for access lists: access is declared (`command(Staff, admin)`, a role's permissions), and a test calling as someone outside the list only repeats the list — it checks nothing and breaks whenever the list changes. A scope is a filter the model writes: test what it shows and hides (`contains` and `excludes` on a list as the staff member). Configurable roles: `[role].Define(roleName:, rolePermissions: [Context.Group], roleScopes: [])`, then `Enroll(…, withRoles: [role])`.
- An error raised in a command another command calls cancels the whole unit: test it from the outer command.

## Money and numbers

The model rounds at each step: a 20% commission of $27.96 is `round(27.96 * 20 / 100, 2)` = 5.59, a card fee is rounded on its own before the sum. Compute the expected values the same way, or run once with `-v` and read them.

## The drivers

```sh
reasonrd test src                                  # memory: the base model and every extension
reasonrd test --driver memory,api,web src          # the same through the API and the apps' screens
reasonrd test --coverage model,transitions src     # public commands and queries no test calls, events no test raises, errors no test expects; machine transitions no test reached (memory is the reference)
reasonrd test --driver web --coverage ui src       # app places no `when` went through
reasonrd test --driver api --config engine.pg.yaml src   # on the platform's store (PostgreSQL)
```

- On `web`, `when` goes through the screen place of the action; `given` and `then` read the API through places too. A query a test reads in `then` needs a place in the caller's app (a list, a card, a picker in a form or a filter). A picker's search (`X.Find`) goes through a form or a filter with the picker; one no place of the caller reaches (a picker on a record's card the step does not name) runs through the API on `web`, as does a query no app shows to anyone.
- `--coverage ui` counts the places a `when` went through, not a `given`: an action like Archive needs a test whose `when` it is.
- `--coverage model` counts a command called in any step or by a fake (a declined card), a query called in any step, an error a `then` expects; a trait's member once for all its types. A query reached only through another query (a picker's `Find`, a card's `Details`) needs a test that calls it.
- A required text left empty is not sent by a form: test `nameRequired` with `" "`.
- An action on a card acts on the card's row: the row needs its type's id field (`accountId`, `driverId`); a self command goes in a `Card(X.MyY)` whose row carries `me`.
- A web step that times out once (10 s) under a full parallel run is flaky; rerun it alone before you change the model.
- Run the suite on the platform's store before a release: PostgreSQL found an encoding fault of composite identifiers that memory never showed.

## Races

A command that checks in its `prepare` and acts in its unit of work has a second check there for what may change in between (a promo code's last use, points another booking spent, a member removed). `meanwhile` right after the `when` command makes the race deterministic: the command runs its `prepare`, the steps of `meanwhile` run as given steps, then its unit of work runs on what `prepare` read, and `then` checks the guard it hits:

```rr
when
  [r2].Request(promoCode: "ONCE").as(r2)
  meanwhile
    [r1].Request(promoCode: "ONCE").as(r1)
then
  error(usedUp())
```

The command needs a `prepare` (E0806). An error no sequence of steps reaches at all guards an invariant: mark it `@invariant`, with a `##` comment naming the invariant, and `--coverage model` asks no test for it (it lists one a test does get: the mark is wrong).

## Demo data

A demo scenario is `demo "Name"` in a `*.demo.rr` file (by convention in the context's `demo/` folder), its body the steps a test's `given` would hold: `reasonrd demo load "Name" --tenant demo --url <server>` loads it; `reasonrd test` runs it like a test. Loops and `faker` make volume (`for k in range(194)`), the answers of external systems are steps of their roles. Count what it made with `reasonrd test -v -run "Name"` and grep the step titles.

## Load tests

`*.perf.rr`: `given` fills the system once (its `let`s are visible in `when`), `when` is one user's path of several steps, `then` checks `stats` (`p95`, `errors`, `of(Type.method).p99`).

```sh
reasonrd perf load --rate 200/s --duration 30s --ramp 5s -run "positions" src
reasonrd perf capacity --rate 40/s --duration 15s --config engine.pg.yaml src
```

- `faker.pick(list)` picks a record made in `given`; `faker.phone()` is not a US number — write phones yourself (`"+1512" + string(6000000 + k)`).
- Run on memory, on the platform's store and on the in-memory kind; the first run on an empty PostgreSQL may fall behind until its statistics catch up: run twice.
- Live screens' subscribers are not a `*.perf.rr` path: load them with a Go test of the platform (SSE subscribers of a live query and a stream of commands).

## Extensions

Base tests run for every extension (`ok src [lonestar] tests: 776`); an extension adds its own under `extensions/<name>/`. A test an extension breaks on purpose is excluded with a reason in the extension.
