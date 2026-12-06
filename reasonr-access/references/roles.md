# Configurable roles: the staff across bounded contexts

## Employees are identity provider users

```rr
# contexts/Organization/auth.acl.rr
acl Auth
  actor Employee = Auth.User
  actor Newcomer = Auth.User
```

`Employee` is `@configurable`: its private `grants(actorId)` query returns `RoleGrants(permissions, scopes)` from its roles (`aggregate Role(std.Role<admin>)`), and nothing once dismissed. Every signed-in user acts as an employee, so one without roles may do nothing.

## The same staff in another context

Each context the staff works in declares its own configurable actor and takes the grants from Organization:

```rr
# contexts/Fleet/staff.rr
value RoleGrants
  permissions set<Permission>
  scopes set<Scope>

@configurable
actor Staff
  id uuid

  query grants(actorId Staff.Id) RoleGrants
    return staffGrants(staff: actorId)

# contexts/Fleet/organization.acl.rr
acl Organization
  actor Staff = Organization.Employee

  query staffGrants(staff Staff.Id) RoleGrants
    let g = Organization.Employee.grants(actorId: Organization.Employee.Id(staff))
    return RoleGrants(permissions: g.permissions, scopes: g.scopes)

# contexts/Fleet/auth.acl.rr
acl Auth
  actor Staff = Auth.User
```

Methods say `command(Staff, admin)`: a company administrator (role `admin`) or a staff member whose roles hold the permission `Fleet.VehicleMake.Add`.

## Joining the staff

A user is not on the staff until an invitation is accepted. The invitation is accepted by a newcomer, an actor that is not configurable, and the newcomer's id is the employee's (two actors that one source actor acts as are one user):

```rr
@when(open)
command(Newcomer) Accept()
  let employee = Employee.Id(me)
  [employee].join(employeeName: name, toBase: base, withRoles: roles)
  if hasErrors
    return
  accepted(by: employee)
```

An administrator who has the user's id may `Enroll` them directly (an identity integration, demo data).

## Tests

```rr
test "A staff member whose role allows it adds makes"
  given
    [clerk].Define(roleName: "Fleet clerk", rolePermissions: [VehicleMake.Add, VehicleMake.Details], roleScopes: []).as(admin)
    [e1].Enroll(employeeName: "Maria Lopez", withRoles: [clerk]).as(admin)
  when
    [toyota].Add(makeName: "Toyota").as(e1)
  then
    VehicleMake.Details(makeId: toyota).as(e1).matches(makeName: "Toyota")
```

The test acts as the staff member the role is for, not as `admin`. Do not write `forbidden` tests for access lists: access is declared (`command(Staff, admin)`, a role's permissions), and a test calling as someone outside the list only repeats the list — it checks nothing and breaks whenever the list changes.

The app admits both the user and the employee, `app(Auth.User, Organization.Employee, admin) Office`, so the UI tests can sign in as `e1`.
