---
name: reasonr-feature
description: Add or fix a ReasonR language or framework feature across its repositories — the RFC and a plan, the compiler (parser, sema, checks, lowering, VM), diagnostics with explanations, the engine (kernel, stores, conformance suites), the web runtime and catalog, the LSP, the examples, the cheat sheet — and a regression a model found. Use when a model needs what the language does not have, when the compiler panics or a check lets a fault through, or when the engine behaves differently on another store.
---

# A feature or a fix of the framework

The framework is several repositories released in order: the compiler (`reasonr-compiler`: the language, the VM, the UI catalog), the engine (`reasonr-engine`: the kernel, the adapters' contract, the HTTP API), the stores and kinds (`reasonr-postgres`, `reasonr-stateless`, …), the web runtime (`reasonr-web`), the distribution (`reasonr-dist`: `reasonrd`, the end-to-end tests). A change lands in each repository it touches, on a branch, with its tests, and the release goes compiler → engine → web (and npm) → dist → the platforms.

## A feature

1. **The case** from a model: what it needs and why the language cannot say it now (`features.md` of the pilot names each with its stage).
2. **The RFC** section (`06-specification/rfc/NN-section.md` of `reasonr-docs`, with its Russian translation in `reasonr-docs-ru`; a model block there is a file of the compiler's `examples/`, changed in the compiler first) and a **plan** (`docs/plans/00NN-name.md` of the compiler) with stages and a progress table; the cheat sheet (`docs/cheatsheet.md` of the compiler) gets the short form.
3. **The compiler**: parser → sema (types, names) → checks (`internal/check`: diagnostics with codes) → module lowering (generated members start with `_`) → lowering to IR → bytecode and its verifier → the VM. Each diagnostic code has an explanation (`internal/diag/explain/<code>.md`) and a `# want "E0501"` test in `testdata`.
4. **The engine**: the kernel and the ports; a store behavior goes into the conformance suites (`internal/conformance`) that every store adapter runs — memory in the engine, PostgreSQL and MongoDB in the distribution's integration tests.
5. **The UI**: a primitive's declaration in `internal/std/ui.rr` (the uigen goldens change: `go test ./internal/uigen/ -update`), its implementation in `reasonr-web`, the runtime's handling (a `size` parameter pages any primitive).
6. **The examples** (the taxi) and the pilot use it; the LSP knows the new names.
7. **The documentation**: the feature's page in part 2 of `reasonr-docs`, its lesson in the guide for product engineers (`08-guide`, with its exercise's answer), a recipe and a rule in the compiler's `internal/agentdocs` if agents need them (`reasonr docs` prints them, and the compiler's tests build every recipe); the Russian pages follow in `reasonr-docs-ru`.

## A regression a model found

1. **Reproduce it small**: a model of a few lines in the package's `testdata` (`internal/module/testdata/fanoutparts`, `internal/runtime/vm/testdata/noneid`, a case in the conformance model), or a project layout when it takes two contexts and an ACL.
2. **See it fail without the fix** (`git stash` the fix, or check out the parent): a test that passes either way tests nothing. File order, the store, the caller's kind are often what triggers it — a fan-out over a type in parts failed only when the query was not in the first part's file.
3. Fix it where the fault is, not where it shows: a panic of the lowering was a check that let a non-field condition through (now E0501); a corrupt record on PostgreSQL was an identifier encoded optional and decoded required.
4. Run the package's tests and every test that names generated or shared things: adding a type to a shared test model shifts type numbers and topic lists in other tests — compute them by name.
5. One commit per fault, its message the fault and the fix; rebuild the local tools and rerun the model.

## The work loop

```sh
cd reasonr-compiler && go test ./... && gofmt -l internal cmd
GOWORK=<a go.work of the local checkouts> go build -o bin/reasonrd ./cmd/reasonrd   # in reasonr-dist
reasonrd test --driver memory,api,web src      # the model on the local tools
GOWORK=… REASONR_TEST_POSTGRES=postgres://… go test ./integration/postgres/   # the stores
```

## Rules that bite

- `reasonr check` green does not mean it runs: run the tests on every driver and store before a release.
- A check that silently drops a construct (returns nil without a diagnostic) becomes a panic later: report a code.
- The memory store skips encodings the others do (identifiers through the codec): conformance tests are the place for store behavior.
- Releases are tags and npm versions: each needs the owner's go-ahead.
