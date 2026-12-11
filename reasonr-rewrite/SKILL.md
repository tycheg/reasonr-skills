---
name: reasonr-rewrite
description: Port a legacy system (an event-sourced or CRUD backend in C#, Java, Go…) to a ReasonR model: inventory its commands, events, queries and entities, draw the bounded contexts, decide where each entity goes, and resolve what ReasonR does not allow (reads of other entities in commands, worker I/O, interceptors, hand-written state machines). Use when a task is to rewrite, migrate or re-model an existing system in ReasonR, or to plan such a rewrite.
---

# Porting a legacy system to ReasonR

A rewrite keeps the behavior, not the structure. The legacy code is read as the requirement: what each command checks, what it changes, who is told. The ReasonR model is then written in its own shape: bounded contexts by business capability, small aggregates, events that only assign, ACLs between contexts. Write the model with the `reasonr-model` skill; this one is how to get from the old system to the plan and through the stages.

## 1. Inventory

List every entity with its commands, events, queries and errors, by folder or namespace: counts first, then the cases. For each entity decide one of:

| Decision | Meaning |
|---|---|
| **port** | An aggregate or an actor of a context |
| **merge** | A field, an inner entity or a value of another aggregate |
| **counter** | An aggregate keyed by its dimensions (day × city × class), incremented in the unit of work |
| **external** | An external system (a fake in tests, an integration in production) |
| **drop** | Infrastructure, dead code, old API versions, what the engine does (storage, gateway, code generation, identity) |

Keep it as a table with the target name and the stage ([references/inventory.md](references/inventory.md)); the stages mark rows done, so the share of ported logic is measured.

## 2. Bounded contexts

Group by business capability, not by the legacy folders. Signs of a context: its own language (a "base" is not a "branch"), its own lifecycle, its own team or app. Link contexts only by ACLs: reactions to events in the same unit of work, actors, ACL queries. Draw the map before writing code (`reasonr graph --contexts` checks it later).

Split a god aggregate: one command that changes five entities becomes a command of one aggregate whose event the others react to in their ACLs.

## 3. What does not port as is

| Legacy | ReasonR |
|---|---|
| A command reads another entity's fields | An argument the caller reads first; `prepare` (queries of its context, ACL queries of others); a local copy kept from the owner's events; or the check moves to the owner |
| A command raises an event on another entity | A command of the owner (private), called by the first |
| A command returns a value | A create command returns the id; other results are notifications |
| Worker commands doing I/O, replies as commands | `external` with requests; the answer is a public command of the system's role; a timeout is a timer |
| Interceptors in the gateway | `prepare` |
| One timer rescheduled to the nearest of several deadlines | Per-state timeouts of a machine |
| A transition table, or status checks in every command | `machine(field, …)`, `@when`, `on enter` |
| Counters and totals updated in commands | Counter aggregates by key, incremented by ACL reactions in the same unit of work |
| Get-or-add by a composed id | A command on `T.Id(key)` creates it |
| Claims and runtime permissions | Roles from identity; configurable roles for staff (`@configurable`, `std.Role`); scopes for data |
| Users, passwords, tokens, sessions, SMS codes | The identity provider (`Auth` module); the model keeps actors |
| Create / Modify / Delete / Repair + Details / ListItem | `@create Add`, `Change`, `Archive` / `Restore`, `Details`, a list query, `Find` for pickers: one trait per context |
| Views with dynamic filters and joins | Queries over declared indexes, optional conditions (`field == value?`), `@text` word search; a projection when a search spans aggregates |

See [references/foreign-reads.md](references/foreign-reads.md) for choosing among the four ways a foreign read goes.

## 4. Stages

Each stage is a vertical slice: the model, its tests on `memory`, `api` and `web`, the screens, the integrations, the framework features it needs (released first) and the skills' lessons. Start with the reference data and the organization (no external systems), then the core flow by hand, then automation.

When the framework lacks something, do not work around it in the model: write down the gap (what, the case, the fix), fix it in the framework with a test, and use it. A workaround in the model becomes the next team's legacy.

## 5. What to keep from the legacy code

- The rules, as tests: every check a command makes becomes an error with a test that raises it.
- The scenarios nobody wrote down: read the commands in the order users call them.
- Not the names: rename to the domain's language of the new market (a branch the drivers work from is a "base").
- Not the country: values, formats, currencies and texts of the target market (dollars and cents, miles, phone numbers in E.164, EINs).

## Before you finish a stage

- The inventory rows of the stage are marked with their target names.
- Every public command and query of the stage has tests on `memory`, `api` and `web`; `--coverage model,transitions,ui` lists nothing.
- The deviations from the plan and the framework gaps are written down with what was done about them.
