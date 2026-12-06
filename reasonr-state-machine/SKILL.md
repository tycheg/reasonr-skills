---
name: reasonr-state-machine
description: Model a life cycle in ReasonR with state machines — machine(field, transitions), several machines per aggregate, @when guards, timeouts (after, at, every; run or go), on enter and on leave, groups, match — and test every transition and timer. Use when an aggregate has statuses with rules about what follows what, deadlines, reminders or retries, or on E1270–E1273, wrongState or wrongTransition.
---

# State machines

A machine is an enumeration field whose changes the model checks: the states are its values, and the map says which state may follow which. Timers, guards and reactions hang off the states, so a deadline is a line, not a timer id kept by hand. Read the compiler's cheat sheet first; this skill is how to model with it.

## Shape

```rr
enum JobStatus
  scheduled
  searching
  offered
  assigned
  confirmed
  completed
  cancelled

aggregate Job
  id uuid
  status JobStatus
  pickupAt timestamp
  remindAt timestamp
  confirmBy timestamp
  offeredTo Unit.Id?

  machine(status, [
    scheduled: [searching, assigned, cancelled],
    searching: [offered, assigned, cancelled],
    offered: [searching, confirmed, assigned, cancelled],
    assigned: [searching, confirmed, cancelled],
    confirmed: [completed, cancelled],
  ])
  group(waiting, [scheduled, searching, offered, assigned])
  timeout(scheduled, at: pickupAt - 20m, go: searching)
  timeout(searching, every: 1m, run: match())
  timeout(offered, after: 31s, run: offerExpired())
  timeout(assigned, at: remindAt, run: remind())
  timeout(assigned, at: confirmBy, run: unconfirmed())
  timeout(waiting, at: pickupAt - 15m, run: late())

  on enter(searching)
    match()

  @when(assigned)
  command(unit) Confirm()
    confirmed()
```

- A state that is not a key is final (`completed`, `cancelled`). An unreachable state is W1270.
- **Start states**: a record created in more than one state names them, `machine(payment, [authorizing: [authorized, declined]], start: [cash, account, authorizing])`. A cash ride is created `cash` and stays there; a card ride `authorizing`. Creation in another state is `wrongTransition(from: "")`, and W1270 counts from the start states.
- An event sets the field (`status = searching`); the machine checks the change at the end of the command: a move the map forbids is `wrongTransition` and the unit of work is undone.
- The end that counts is the command called from outside the type: an API call, a test step, a timer, a reaction, another record. A private command only the type's own commands call (`checkTrip()` inside `Book`) does not check: the intermediate states inside one command are not transitions. A private command a timer or another context calls (`assign()` from Dispatch's ACL) does.
- `@when(…)` refuses the command in other states with `wrongState(machine, current)` before its body, and hides the command's button in the UI where the row is in another state. Guard every public command that only makes sense in some states.
- Several machines on one aggregate (a ride's status and its payment) are independent; `@when(status: confirmed, payment: authorized)` guards on both. One command may move both: a declined card cancels the ride (`payment: declined`, `status: cancelled`).
- A field may share a state's name (a payment's `captured` amount and the state `captured`): write the state as `PaymentStatus.captured` in your code; the generated code does.

## Timers

| Need | Line |
|---|---|
| Leave a state after a while | `timeout(offered, after: 31s, run: offerExpired())` or `go: searching` |
| Act at a moment the record knows | `timeout(assigned, at: remindAt, run: remind())` |
| Retry while in a state | `timeout(searching, every: 1m, run: match())` |
| One deadline over several states | `group(waiting, […])` and `timeout(waiting, at: …)` |

- Entering the state sets the timer, leaving it cancels it. Several timeouts on one state are fine.
- An `at:` reads fields: set them **in the event that enters the state** (`assigned(remind: …, deadline: …)` sets `remindAt`, `confirmBy` and `status`), not in a later one.
- `go:` raises the built-in event `<field>TimedOut(from, next)`; its history row is `statusTimedOut`. Prefer `run:` when the move needs its own event, effects or a check.
- A timer due "now" fires on the next clock tick, not inside the command that set it. When something must happen at once (ask the driver now), do it in the command and let the timer cover the later case.
- The record's creation enters its first state: `on enter` runs and the state's timers are set, but it is not a transition (`--coverage transitions` does not list it).
- A timer's command still runs against the current record: make it a no-op when it no longer applies (`if offeredTo == none` → `return`; `late()` only if not already overdue).

## Reactions and side effects

- `on enter(state)` / `on leave(state)` run after the command that moved, in the same unit of work: start the search on entering `searching`, release a unit on leaving `confirmed`.
- Cleanup that depends on where the record was goes in one private command with `if`/`match`: `close()` releases a confirmed unit, unreserves an assigned one and withdraws an offer.
- `match status` with arms of states and `else`; without `else` every value is covered (E1272), so a new state breaks the build where it must be handled.

## Who may move it

- Staff commands carry roles: `command(Staff, admin) Assign(unitId Unit.Id)`.
- A command for the record's party uses **field access**: `command(offeredTo) Accept()`, `command(unit) Confirm()` — the caller must be the actor in that field. `me` is not available there; use the field.
- The robot or an external system answers through a role: `command(matching) DriverFound(unitId Unit.Id)`.

## Tests

- **Every transition** gets a test: `reasonrd test --coverage transitions src` lists the moves no test went through; make the list empty.
- **Every guard**: a test calls the command in a wrong state and expects `error(wrongState(machine: "status", current: "offered"))`.
- **Every timer**: `given` sets the record up, `when` is `clock(+Nm)`, `then` checks the state, the history (`Job.History(…).contains(name: "offerTimedOut")`) and notifications. Land past the moment (`clock(+106m)` for a reminder at pickup − 15m of a pickup at now + 2h).
- **One scenario through all timers** of a life cycle, with `clock` steps in `given`, catches timers that cancel or shadow each other.
- A test's `now` and `today` follow its `clock` steps, so `pickupTime: now + 2h` and `day: today` mean the scenario's time.
- Run on `memory`, `api` and `web`: the web run checks the guarded buttons appear only in their states.

## Reading a machine

`reasonr states Job src` prints the machines as Mermaid diagrams: check each non-final state has a way out, each waiting state has a timeout or an actor who moves it, and `cancelled` is reachable from every state the business allows.

## Two machines that move each other

A call center is two machines and a matcher: a call (`incoming` → menus → `queued` → `offered` → `withAgent` …) and an agent's desk (`offline` → `starting` → `away` ⇄ `available` → `ringing` → `talking` …), paired by a singleton that keeps the waiting calls and the free agents (`CallCenter`).

- **Reentrancy is allowed** (A → B → A): `[call].enqueue` → `[center].match` → `[call].offerTo` runs in one unit of work, each nested call seeing the events so far. **Recursion of one command** (A → … → A) is a static error: split it into two commands.
- **The net move is checked** at the end of the command called from outside the type. An agent who becomes available while a call waits goes `away` → `available` → `ringing` in one command: the map must allow the moves nested calls make from the outer state (`away: [available, ringing, …]`, `talking: […, ringing]`).
- **Keep the other side's facts in arguments**: a command cannot read another record, so the desk passes its settings to `[center].free(…)`, and the call passes who calls and the line to `[center].enqueue(…)`; the matcher's rules read only its own copies.
- **One pair per change**: after one new call or one free agent at most one pair is possible, so `match()` pairs the first call with the agent free the longest and stops; a periodic step (the queue's reminder every 30 seconds) matches again for changes of the rules. A loop that calls commands over a list is W1004.
- **Name records a test can address**: a record the model creates with `new` has an id a test cannot know. Key it by something the test gives (`id string`: the PBX's channel uuid for a call, `<channel>@<extension>` for a recording, a counter of the parent for the next one) so the test reaches `Call.History(callId: Call.Id("in-1"))` and the web driver opens its card.
- An aggregate may be declared in several files (`call.rr`, `call.app.rr`); its machine in any part.

## A payment as a machine

A payment over an external system is a machine whose moves are the system's answers: `authorizing` (the request sent, a timer for no answer) → `authorized` / `declined`; `capturing` → `captured` / `failed`; `cancelled`. The answers are public commands of the system's role, guarded by `@when`; a late answer in a state that no longer wants it is handled, not refused (an authorization arriving for a cancelled payment releases the hold). When the next step is asked before the answer (a ride completed while the hold is pending), keep it in a field and do it when the answer comes; the map then allows the direct move (`authorizing: [..., capturing]`).

## Rules that bite

- E1270 — the machine's field is not an enumeration field of the type. E1271 — an unknown state in a machine, timeout, guard or match arm. E1273 — a timeout without exactly one of `after:`/`at:`/`every:` and one of `run:`/`go:`.
- A timer's `at:` that is already past when the state is entered fires on the next tick: guard by time in the command (`if ahead && pickupAt - 15m > now`).
- Don't keep `schedule` timer ids for what a `timeout` expresses; use `schedule` only for timers not tied to a state.
- The move a command makes is checked from where it started to where it ends: `release()` that frees a unit and, its balance gone below the limit meanwhile, sends it off duty is `onJob → offline` — the map must allow it (`onJob: [available, offline]`).
- A flag another context sets (`unfunded`) does not move the machine by itself: each command that would enter a state the flag forbids checks it (`GoAvailable` answers `lowBalance`, `release` goes off duty instead of free).
