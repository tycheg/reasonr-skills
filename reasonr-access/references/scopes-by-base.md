# Scopes by base

The office's staff work at bases. A role sees the drivers (vehicles, rides) of some bases: the administrator picks them in the role. Four pieces make it.

## 1. The role reaches bases (Organization)

```rr
value RoleReach
  bases set<Base.Id>

aggregate Role(std.Role<admin>)
  id uuid
  bases set<Base.Id>

  ## Choose the bases the role's scopes by base see
  command(admin) Reach(roleBases set<Base.Id>)
    if ![id]
      notFound()
      return
    reached(roleBases: roleBases)

  event reached(roleBases set<Base.Id>)
    bases = roleBases

  query reach(roleId Role.Id) RoleReach
    return RoleReach(bases: [roleId]?.bases ?? [])
```

## 2. The employee unites the roles' bases (Organization)

```rr
  ## The bases the scopes by base of the employee's roles see: none once dismissed
  query reach(employeeId Employee.Id) RoleReach
    let e = [employeeId]
    let bases set<Base.Id> = []
    if e == none || e.status != active
      return RoleReach(bases: bases)
    for r in e.roles
      for b in Role.reach(roleId: r).bases
        bases = bases.with(b)
    return RoleReach(bases: bases)
```

Reads by id only: the scope's body may call it.

## 3. Each context reads them through its ACL and knows the bases

```rr
# contexts/Drivers/organization.acl.rr
acl Organization
  actor Staff = Organization.Employee

  query staffBases(staff Staff.Id) StaffBases
    let bases set<Base.Id> = []
    for b in Organization.Employee.reach(employeeId: Organization.Employee.Id(staff)).bases
      bases = bases.with(Base.Id(b))
    return StaffBases(bases: bases)

  on Organization.Base.opened
    [Base.Id(id)].record(baseName: baseName)
  on Organization.Base.changed
    [Base.Id(id)].record(baseName: baseName)
  on Organization.Base.archivedSet
    [Base.Id(id)].archive(flag: flag)
```

`Base` here is Drivers' own aggregate, a copy of the company's bases (see the reasonr-acl skill): the driver's `base` field, the base picker and the scope's constants are of its type, and `Base.Id(b)` translates the id — allowed only in an ACL and in tests.

## 4. The scopes

```rr
scope AllDrivers(me Staff) Driver
  return true

scope BaseDrivers(me Staff) Driver
  let s = staffBases(staff: me)
  return base in s.bases
```

With an index on `base`. A role grants one of them (`roleScopes: [Drivers.BaseDrivers]`) and reaches its bases (`Reach(roleBases: [north])`).

## Tests

Approve two drivers at two bases, give `e1` a role by base reaching one, and check `Drivers().as(e1)` contains the one and excludes the other; check a command on the other is `forbidden`.

A top-level `let` of a test file sees only the names of the files loaded before it, and contexts load in alphabetical order. `let lamar = Drivers.Base.Id(b1)` fails in `Drivers/fixtures.test.rr` (E0201: `b1` is Organization's, loaded later) and works right after `b1` in `Organization/fixtures.test.rr`. Inside a test's body every fixture is visible.
