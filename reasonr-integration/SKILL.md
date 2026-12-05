---
name: reasonr-integration
description: Connect a ReasonR model to a real external system — the integration service by the engine's contract (reasonrd openapi --integrations), external requests answered with model commands, external queries answered at once, JWT and test auth, idempotency keys, webhooks (Stripe), timeouts in the model, fakes that behave like the real system, and tests against stubs, mocks (stripe-mock) and a test account. Use when writing or changing an integration service, adding a system with requests or queries, or when a request is never answered or answered twice.
---

# Integrations

An external system is declared in the model (`external(role) System`, RFC §18) and implemented twice: a **fake** in `*.fake.rr` for tests and demos, and an **integration service** that talks to the real system. The service is ordinary code (Go in the pilot) that the engine calls over HTTP.

## The contract

```sh
reasonrd openapi --integrations src   # the paths, the request bodies, the answers' commands
```

| Path | What | The service |
|---|---|---|
| `POST /queries/{System}/{query}` | an external query: synchronous, from model queries and `prepare`; 2 s deadline | answers at once in JSON of the result type |
| `POST /requests/{System}/{request}` | a request the engine sends after the unit of work commits | answers 202 at once, runs it in the background, then calls a model command of the system's role |

- The engine signs every call with its JWT (`/.well-known/jwks.json`): check it, and that its `tenant` and `jti` match `X-Reasonr-Tenant` and `Idempotency-Key`.
- The answer is a public command of the system's role on the model API, `POST /api/{Context.Type}/{id}/{Command}` with the system's token (HS256 with the engine's shared secret) and `X-Reasonr-Tenant`; in dev mode `Authorization: Test role=<role>, tenant=<tenant>`.
- Decimals go as strings (`"25.39"`), ids as their canonical strings.
- `reasonrd dev --integrations System=http://…` sends a system's queries and requests to the service instead of the fake.

## Requests and answers

```rr
external(stripe) Stripe
  request authorize(paymentId Payment.Id, customer string, paymentMethod string, cents int, timeout Timer.Id)

aggregate Payment
  command authorize(…)
    let t = schedule(at: now + 2m, run: noAnswer())
    authorizing(…)
    Stripe.authorize(paymentId: id, …, timeout: t)

  @title("Stripe holds the fare: {paymentIntent}")
  command(stripe) Authorized(paymentIntent string)
```

- **Every request has an answer command** for each outcome (`Authorized`, `Declined`) and a **model timer** for no answer: the service may crash, the system may be down.
- **The request key is idempotent**: the engine repeats a request with the same `Idempotency-Key`. Pass it to the real system (Stripe's `Idempotency-Key`), suffixed per call when one request makes several (`key + ":customer"`), and drop a repeat you already run.
- **Map the system's errors**: an error the user should see (a card declined, an invalid request) is a decline command with the system's message; a fault (5xx, network) is no answer — log it and let the model's timer decide. Never answer a fault as a decline: a retry would have succeeded.
- **An answer the model refuses** (4xx: the ride was cancelled meanwhile) is final: do not retry. Retry only the engine's faults.
- **Late answers**: the model handles an answer in a state that no longer expects it (a hold authorized after the ride was cancelled → cancel the hold), rather than refusing it and leaving money held.
- Carry what the service needs back in the system: Stripe's `metadata[payment]` and `metadata[tenant]` let a webhook find the payment.

## A system that reports its own events

A PBX reports what happens on its channels — a call parked, answered, a key pressed, a hang-up — not only answers to requests.

- **Key the records by the system's id**: `aggregate Channel` with `id string`, the PBX's uuid; the service calls `POST /api/Telephony.Channel/{uuid}/Parked` as the system's role, and the first event creates the record.
- **The owner first**: for a channel the service opens on the model's request (dial a party, ring the agent's softphone), it tells the model whose it is (`Channel.Originated(callId)`) before the PBX dials, so the channel's later events find their call. A dial the PBX cannot make is the owner's failure command (`Call.DialFailed(cause)`).
- **Report only what the model knows**: the service keeps the channels it reported or opened and drops the others' events; a new call is only a call to a line (the dialplan's context), not every channel the PBX makes.
- **In order**: one goroutine reads the event stream and sends the commands one after another; commands to the PBX wait for their replies on their own.
- **`prepare` sees the parameters and `me`, not the target**: what a command needs to look up (who calls) comes as a parameter from the system (`Dtmf(digit, from)` — the caller's number is on every PBX event).
- **A fake cannot call a command with `prepare`** (E1231: it runs inside a unit of work): let the fake send the events that need none, and decide in a command the model calls (a call from the app decides its menu when answered, from what its request's `prepare` found).

## A system that reads the model

A system that decides for the model — the dispatch robot — reads it through queries of its own role (`query(matching) Candidates(around, rings, inClass)`, `Job.Waiting`), not through the request's arguments: `GET /api/{Context.Type}/{Query}?…` as the role, the same auth its answers use. Its answer may be another type's command (a unit's `findJob` is answered with that job's `DriverFound`). When several answers may race (offers to units that are also asked by other jobs), the model refuses the stale ones (`busyWithOffer`, `wrongState`), and the system goes on to its next choice. A command the model refused answers `{"status":"rejected"}` with HTTP 422, an accepted one `{"status":"accepted"}`: read the status, not only the HTTP code.

OSRM's lists (`sources=0;1;2`) use `;`, which Go's `url.ParseQuery` drops: a stub reads `RawQuery` itself.

## Webhooks

The system's own events (a hold Stripe releases after seven days) come to the service, not the engine: `POST /stripe/webhook`.

- Check the signature before parsing (Stripe: `Stripe-Signature: t=…,v1=…`, HMAC-SHA256 of `t.body` with the endpoint's secret, within five minutes).
- Answer 200 fast; turn the event into the same answer command a request would give, sent in the background.
- Acknowledge events you do not use: the system retries the ones you refuse.

## Fakes

The fake is the system's behavior in tests, as close to the real one as tests need:

- the real system's test inputs: Stripe's `pm_card_visa` is saved and pays, `pm_card_chargeDeclined` is declined when saved, `pm_card_visa_chargeDeclined` when charged;
- state set by setup commands (`Stripe.Setup(failCapture: [...])`), read by its requests and queries;
- until a test calls a setup command, the fake does not exist and requests are only recorded: test the timeouts that way, and answer by hand (`[card].CardAttached(…).as(stripe)`).

A demo tenant cannot set fakes up: the demo answers as the system (`.as(stripe)`), with amounts it can compute.

## Tests of the service

1. Each request against a stub of the real API (an `httptest.Server` that answers like the system's test mode): the path and arguments of the answer command.
2. A fault is no answer; a webhook without a valid signature is refused.
3. The model on `reasonrd dev --integrations` with the service: a user's path through the app API (`/app/{App}/{Context.Screen}/{Type.Command}` with `Test actor=Auth.User:<id>`), polling the screen until the answer lands.
4. The same path against the system's mock (stripe-mock checks requests against Stripe's specification but answers fixed objects: run the service in a mode that takes a 200 as the outcome asked for) and, with a key, the system's test account.
5. A system that decides (the robot): its choices on stubs of the engine's queries and of the backend, and the model's demo (`reasonrd demo load "<scenario>" --tenant default --url <dev>`) driven by the test as its users until the outcome (every ride of the day completed).
