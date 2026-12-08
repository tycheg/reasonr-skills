---
name: reasonr-native
description: Write or use a ReasonR native module — pure Go functions and opaque value types declared with `native Name` (H3 cells, geometry), registered from a Go package, linked into reasonrd, searched by `in` over an index. Use when a model needs a computation the language lacks (spatial grids, distances, hashing), when adding a function or a type to a native module, when reasonrd refuses to start because a native is not linked, or on E1260.
---

# Native modules

A native module is a ReasonR module whose functions have Go bodies. The model declares them, the compiler type-checks calls, and the engine calls the Go code registered under the same name. They are for pure computations the language does not have — a hexagonal grid, great-circle distances — not for I/O: an outside system is an `external` (§18).

## Using one

```yaml
# reasonr.yaml
requires:
  github.com/tycheg/pilot-geo: v0.7.3     # the pilot's Earth and H3
```

```rr
aggregate Unit
  id Driver.Id
  cell H3.Cell?

  index byStateCell(state, cell)

  command(self) Locate(atLat float, atLon float)
    located(lat: atLat, lon: atLon, at: H3.cell(lat: atLat, lon: atLon, res: 9))

  query(Staff, admin) Near(near H3.Cell) list<UnitRow>
    return [Unit]
      .where(state == available)
      .where(cell in H3.ring(origin: near, k: 3))
      .limit(100)
      .select(UnitRow(id: id, steps: H3.distance(from: near, to: cell ?? near)))
```

- Call by named arguments: `H3.cell(lat: …, lon: …, res: 9)`.
- **Compute in the command, pass the result in the event**: a native call in an event body is E1260, because replaying events must not depend on the Go code's version.
- A native type (`H3.Cell`) is opaque: it compares, indexes and goes in sets and maps, but does not mix with `string`. The API takes and gives its canonical string and refuses an invalid one.
- Search by a native type is an ordinary `in`: an index on the field and `.where(cell in H3.ring(…))`, or `.filter(cell: H3.ring(…))` beside other equalities. A row can carry `H3.distance` for the UI to order by; a search cannot sort by it, so keep the ring small (k of 3 to 5 at resolution 9 is a few kilometers).
- Literal numbers in a list are decimals: convert with `float(…)` where a function takes `float`.

## Writing one

```
reasonr-geo/
  reasonr.yaml              module: github.com/you/reasonr-geo, src: src
  src/contexts/Geo/geo.rr   native Geo … declarations with ## comments
  native/geo.go             package native: registers the bodies in init
  native/geo_test.go        reference values
  testdata/demo/            a project that requires the module (replace: ../..) and tests it on reasonrd
```

```rr
native Geo
  ## A point's geohash at a precision, 1 to 12
  type Hash
  hash(lat float, lon float, precision int) Hash
  ## The great-circle distance in meters
  distance(lat1 float, lon1 float, lat2 float, lon2 float) float
```

```go
package native

import reasonr "github.com/tycheg/reasonr-compiler"

func init() {
	reasonr.RegisterNativeType("Geo.Hash", valid) // the canonical string check
	reasonr.RegisterNative("Geo.distance", func(a *reasonr.Arena, x []reasonr.Value) (reasonr.Value, error) {
		return reasonr.Float(haversine(x[0].Float(), x[1].Float(), x[2].Float(), x[3].Float())), nil
	})
}
```

- Arguments come in declaration order: `x[i].Float()`, `.Int()`, `a.Text(v)` for a string or a native type, `a.Elems(v)` for a list or set. Results: `reasonr.Float`, `reasonr.Int`, `a.String(s)`, and a set built with `m := a.Mark(); a.Push(…); a.End(reasonr.KindSet, 0, m)`.
- **Pure and deterministic**: the same arguments give the same result on every engine, at every replay. No clock, randomness, network, files or global state.
- **Bounded**: cap what one call returns (H3: `k` ≤ 50, ≤ 10 000 cells) and return an error past it. An error is a runtime failure of the command, so validate input in the model first (`badPosition` before `H3.cell`).
- A native type's value is its canonical string; the check passed to `RegisterNativeType` must accept only that form (one string per value), or equal values would not compare equal.

## Linking

The package registers itself in `init`, so a binary links it by importing it. The standard `reasonrd` links no native module:

- a distribution lists it among the manifest's `plugins` (`github.com/you/reasonr-geo/native v0.1.0`) and regenerates `main.go`;
- the project's platform image lists it in its manifest (the pilot's `fareline-engine` links `github.com/tycheg/pilot-geo/native`), and the project builds a `reasonrd` with it for its checks (`reasonr-build -f reasonrd.yaml`);
- or `reasonr-build -f plugin.yaml --host reasonrd -o x.so` builds it as a binary plugin that `reasonrd --plugin x.so` loads.

`reasonrd` refuses to start a model whose declared natives are not linked; `reasonr check` needs only the declarations. A package over cgo (h3-go) needs cgo and a C compiler wherever the engine is built.

## Tests

- Go tests check reference values through the registry: `reasonr.CallNative("Geo.distance", a, args)`, after checking the name is in `reasonr.LinkedNatives()`.
- The test project in `testdata/` runs on `reasonrd test` with the package linked: a command storing a native value, a search by `in`, an invalid value refused by the API.
- In a model, test the search the users rely on: units at known points, the job's pickup, the expected order and the ones out of range left out.

## Rules that bite

- E1260 — a native call in an event body.
- Natives are pure functions: no access lists, no effects, no reading records. A computation over records stays a query.
- Events keep a native call's result, so a new version of a function changes only new commands and searches, not history: version the module and say what changed.
