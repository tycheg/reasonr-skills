# Idioms

## Reference data: archive, never delete

Old records keep pointing at a catalog item, so it is archived instead of deleted. The project declares the idiom once as a trait in `src/traits/archivable.rr`; every bounded context includes it, and its names (`admin`, `notFound`) resolve in the including context (a module shares traits across projects):

```rr
## Reference data archived instead of deleted
trait Archivable<Who>
  archived bool

  command(Who, admin) Archive()
    if ![id]
      notFound()
      return
    if archived
      alreadyArchived()
      return
    archivedSet(flag: true)

  command(Who, admin) Restore()
    if ![id]
      notFound()
      return
    if !archived
      notArchived()
      return
    archivedSet(flag: false)

  event archivedSet(flag bool)
    archived = flag

  error notFound
  error alreadyArchived
  error notArchived
```

An item is `aggregate VehicleMake(Archivable<Staff>)` with `id uuid`, a `@create command Add(…)`, a `Rename`/`Change`, and the queries `Makes(search?, showArchived?, pageReq) page<MakeRow>`, `Details(makeId) MakeDetails`, `Find(text?) list<MakeRow>` (the picker: only items in use), and a private `stateOf(makeId) MakeState` for other types' `prepare`. A command on an id that does not exist would create the record: check `if ![id]` first.

## A record that refers to an item in use

```rr
@create
command(Staff, admin) Add(ofMake VehicleMake.Id, modelName string)
  prepare
    let m MakeState = VehicleMake.stateOf(makeId: ofMake)
  if !m.exists
    unknownMake()
  else if m.archived
    makeArchived()
  if modelName.trim() == ""
    nameRequired()
  if hasErrors
    return
  added(ofMake: ofMake, modelName: modelName.trim())
```

On a change, an archived item the record already has is allowed: `else if m.archived && ofMake != make`.

## Another context's record

A context never keeps another context's id. Keep a stable code (`city string`, `austin`), and read the owner through an ACL query in `prepare` and in queries:

```rr
# contexts/Organization/geo.acl.rr
acl Geo
  query cityOf(code string) CityRef
    let c = Geo.City.byCodeOf(cityCode: code)
    return CityRef(known: c.known, name: c.name, archived: c.archived)
```

An ACL file declares only the `acl`; its values live in the context's `types.rr`.

## A list that shows a referenced record

A table shows a row's fields as they are: an id column is a uuid, a code is a code. Put the name in the row, read when the page is read, so it never goes stale: a private `nameOf(id T.Id?) Label` of the referenced type (or the ACL query, for another context's code) called in `.select`:

```rr
.select(ClassRow(classId: id, name: name, group: group, groupName: ClassGroup.nameOf(groupId: group).name, …))
.select(BaseRow(baseId: id, name: name, city: city, cityName: cityOf(code: city).name, …))
```

The table's column is `groupName`, with the text `ClassRow.groupName "Group"`; the row keeps the id for API clients.

A card does the same: `ClassDetails` keeps `inGroup` (the form's initial value) and adds `groupName`, and the card shows `groupName`. A set of ids reads as a list of names through a private query returning a value (a query does not return `list<string>`):

```rr
query namesOf(roleIds set<Role.Id>) Labels
  let names list<string> = []
  for r in roleIds
    let x = [r]
    if x != none
      names = names.with(x.name)
  return Labels(names: names)
```

## The archive on a tab

A list of archivable items is two screens over one query, with the same `Tabs`:

```rr
@title("Bases")
screen Bases
  Tabs
    Bases(label: "Active")
    ArchivedBases(label: "Archived")
  Toolbar
    Edit(Base.Open, label: "Open a base")
  Table(Base.Bases(showArchived: false), onOpen: BaseCard)
    Columns
      name

@title("Archived bases")
screen ArchivedBases
  Tabs
    Bases(label: "Active")
    ArchivedBases(label: "Archived")
  Table(Base.Bases(showArchived: true), onOpen: BaseCard)
    Columns
      name
```

The menu names only the first. A test step `Base.Bases()` without `showArchived` fits both places: the web driver runs it once for each.

## A table sorted by its columns

A list query names its orders with `@sorts` and takes the order as a parameter; a `Table` sorts by a column whose name is an order, and `<name>Desc` is its reverse. The first order is the default:

```rr
@sorts(name: [name], nameDesc: [desc(name)], country: [country, name], countryDesc: [desc(country), desc(name)])
query(Staff, admin) Regions(showArchived bool?, order RegionRegionsSort?, pageReq PageRequest) page<RegionRow>
  return [Region]
    .where(archived == showArchived?)
    .sort(order)
    .page(pageReq)
    .select(RegionRow(regionId: id, name: name, country: country, timeZone: timeZone, archived: archived))
```

Each order needs an index under the filters, or the compiler warns (W1240): `index byArchivedCountryName(archived, country, name)`. A reverse order that reverses every key (`desc(country), desc(name)`) uses the same index. The order's input is the column headers, not a filter. A table goes by page number with the total; `Table(…, pages: false)` reads on with a More button.

## An input other than the type's default

A field of a form or a card names its primitive in parentheses; a form that names one lists all its inputs:

```rr
Edit(VehicleColor.Add, label: "Add a color")
  colorName
  colorHex(ColorInput)
Edit(City.Add, label: "Add a city")
  cityCode
  cityName
  inRegion
  cityCenter(PointInput)
```

`ColorInput` and `Color` (a swatch) take a hex code (`string`); `PointInput` takes a value with `lat` and `lon`.

## A singleton and a counter row

A type keyed by its caller is addressed by its key: `id string` and `[Company.Id("company")]`; `id CityDayKey` and `[CityDay.Id(CityDayKey(city: c, day: today))].count()`. A command on the singleton checks `if id != Company.Id("company")`. A counter's events only add (`rides = rides + n`): the compiler makes such a command a blind write the engine runs without a load.

## Validation

A private command collects the errors of a create and a change:

```rr
command validate(colorName string, colorHex string)
  if colorName.trim() == ""
    nameRequired()
  if !colorHex.matches("#[0-9A-Fa-f]{{6}}")
    badHex(hex: colorHex)
```

Uniqueness is an index, `@unique(nameTaken) index byName(name)`, checked after the unit of work; `none` does not take part (an optional tax id).

## Lifecycles

A lifecycle is an enum field with a machine; commands say the states they run in:

```rr
machine(status, [active: [dismissed], dismissed: [active]])

@when(active)
command(Employee, admin) Dismiss()
  dismissed(at: now)
```

A command in another state fails with `wrongState(machine: "status", current: "dismissed")`; the UI hides it.

## Data of other systems and contexts before a command

A command does not read what is not its own; it prepares it. `prepare` runs before the unit of work: external queries, its context's queries and, through the ACL, other contexts' queries. The results are the command's, journaled:

```rr
@create
command(Staff, admin) Book(riderName string, pickupAddress string, dropoffAddress string, vehicleClass string)
  prepare
    let from list<Place> = Geocoder.suggest(text: pickupAddress)
    let to list<Place> = Geocoder.suggest(text: dropoffAddress)
    let route Route = Routing.route(fromLat: from.first?.lat ?? 0.0, fromLon: from.first?.lon ?? 0.0, toLat: to.first?.lat ?? 0.0, toLon: to.first?.lon ?? 0.0)
    let quoted RideFare = fareOf(classCode: vehicleClass, meters: route.meters, seconds: route.seconds)
  if from.isEmpty
    unknownPickup()
```

The ACL query answers a value, not an error, when the other context has nothing: `RideFare(found: false, …)`, and the command decides. The same holds inside a context: a command reads another aggregate's existence (`[unitId]`), not its fields; `prepare` calls that aggregate's query for them (`Unit.labelOf(unitId: unitId)`).

## Steps of one flow in two contexts

The same uuid names the record in both: a ride of Booking is a job of Dispatch. Each context reacts to the other's events in its ACL and runs a private command of its own record:

```rr
acl Dispatch
  on Dispatch.Job.assigned
    [Ride.Id(id)].assign(driverName: unitName, driverCallSign: unitCallSign)
```

A step's command says the states it runs in, `@when(booked, assigned, arrived)` (alternatives of one machine), and the private command of a reaction has its own `@when`. An actor's command may be addressed to the actor a field holds: `command(unit) Arrive()` runs only for the unit the job is assigned to.

## An actor of a person in several contexts

A signed-in user is a `Driver` in Drivers and a `Unit` in Dispatch: `actor Unit = Auth.User` in the auth ACL and `actor Unit = Drivers.Driver` in the Drivers ACL make them one user with one uuid. A test calls a unit's commands as the driver (`[Unit.Id(maria)].GoAvailable().as(maria)`), as the app does.
