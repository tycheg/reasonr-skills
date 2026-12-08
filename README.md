# ReasonR skills

Agent skills for writing a model in ReasonR and for porting a legacy system to it. Each skill is a directory with `SKILL.md` and its references; an agent loads the skill whose description fits the task. They are written while the pilot (a taxi dispatch service) is built, and refined after each of its stages.

| Skill | What it teaches | Version |
|---|---|---|
| [reasonr-model](reasonr-model/SKILL.md) | Writing a model: bounded contexts, aggregates, commands, events, errors, queries; what a command may not do; idioms; the work loop with `reasonr check` and `fmt` | v0 |
| [reasonr-rewrite](reasonr-rewrite/SKILL.md) | Porting a legacy system: the inventory, the context map, foreign reads, worker I/O, interceptors, transition tables, what to drop | v0 |
| [reasonr-access](reasonr-access/SKILL.md) | Roles, actors, configurable roles and permission groups, scopes (granted, default, by base), their tests and UI | v0 |
| [reasonr-acl](reasonr-acl/SKILL.md) | Linking bounded contexts: ACL actors, queries and reactions, local copies of another context's records, identifiers, extracting a context | v0 |
| [reasonr-state-machine](reasonr-state-machine/SKILL.md) | Life cycles as state machines: transitions, guards, timeouts, groups, reactions, field access, tests of every transition and timer, reading the diagrams | v0 |
| [reasonr-native](reasonr-native/SKILL.md) | Native modules: Go functions and opaque types declared in ReasonR, purity and limits, linking into reasonrd, search by `in`, tests | v0 |
| [reasonr-syntax](reasonr-syntax/SKILL.md) | The style of the code: declarations, names, reserved words, calls and chains, formatting | v0 |
| [reasonr-tests](reasonr-tests/SKILL.md) | Acceptance, demo and load tests: given/when/then, errors and access, fakes and the clock, the drivers memory, api and web, coverage, transitions, extensions | v0 |
| [reasonr-ui](reasonr-ui/SKILL.md) | Apps and screens from primitives: cards and their actions, forms and pickers, maps, places for the web driver, texts and translations | v0 |
| [reasonr-primitive](reasonr-primitive/SKILL.md) | Ordering a primitive in the model and implementing it in TypeScript and React: props from the model, test attributes, tests, configuration | v0 |
| [reasonr-feature](reasonr-feature/SKILL.md) | A language or framework feature or fix across the repositories: RFC and plan, compiler, diagnostics, engine and conformance suites, UI catalog, regressions a model found | v0 |
| [reasonr-signin](reasonr-signin/SKILL.md) | People's sign-in and accounts with the authentication module and Keycloak: the module and ACL lines, oidc and the engine's session, the realm from the model, phone sign-in on the app's screens, invitations, the sign-in portal, Keycloak locally and in Kubernetes | v0 |
| [reasonr-integration](reasonr-integration/SKILL.md) | Integration services: the engine's contract, requests answered with commands, idempotency, errors against faults, webhooks (Stripe), fakes like the real system, tests on stubs, mocks and test accounts | v0 |

A skill is checked the way its user would use it: a fresh agent session with the skill alone builds a small model (a pizza delivery, a clinic queue) and passes `reasonr check` and its tests.

The skills follow the framework's version: v0 is written for the compiler and the engine after v0.3.
