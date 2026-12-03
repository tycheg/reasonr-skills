---
name: reasonr-access
description: Decide who may call what and see which records in a ReasonR model — roles, actors, configurable roles with permissions and permission groups, scopes (granted and default), scopes by base or region, and their tests and UI. Use when a task restricts or grants access, adds a role, makes staff see only some records, or when a test fails with forbidden or an empty list.
---

# Access in a ReasonR model

Access has three layers, and each answers its own question:

| Layer | Question | Where |
|---|---|---|
| Access in parentheses | Who may call this method at all | `command(Staff, admin)`, `query(Driver)`, `command(self)` |
| Permissions (configurable roles) | Which methods this staff member may call | `@configurable` actor, `grants` query, `std.Role` |
| Scopes | Which records this caller sees and changes | `scope Name(me Actor) Type` |

A call passes when all three pass. An administrator of the identity provider (`role admin`) is not an actor of a context: permissions and scopes do not limit it.

## Roles and actors

- `role admin` comes from the identity provider's token. Roles are unique in the project: declare each once (Organization) and use it everywhere.
- An actor is an aggregate whose id is the user's: `actor Driver`, mapped from the identity module by `acl Auth` / `actor Driver = Auth.User`. Every signed-in user acts as every such actor, so an actor type alone grants nothing: the record (`[me]`) and its state do.
- `command(self)` is the actor acting on its own record (`[me]`).
- The same person in several contexts is one id in several actor types: `Unit.Id(driverId)` in an ACL.

## Configurable roles

The staff's permissions are data. The pattern and the staff actor of each context are in [references/roles.md](references/roles.md). The essentials:

- `@configurable actor Employee` with a private `grants(actorId)` query returning `RoleGrants(permissions, scopes)`; nothing once the employee is dismissed.
- `aggregate Role(std.Role<admin>)` gives `Define`, `Grant`, `Revoke`, `GrantScope`, `RevokeScope`. A role's own fields (the bases it reaches) are added beside the trait.
- A permission is a method's path (`Drivers.Driver.Suspend`) or a group: `permissions(DriverStanding, [Driver.Suspend, Driver.Reinstate])` in the context. Groups keep roles readable and are what the role editor (PermissionTree) shows as one box.
- The UI hides a screen part, an action or a menu entry the caller has no permission for; the API answers `forbidden`.

## Scopes

A scope limits which records of one type an actor sees and changes:

```rr
## Drivers of every base
scope AllDrivers(me Staff) Driver
  return true

## Drivers of the bases the staff member's roles see
scope BaseDrivers(me Staff) Driver
  let s = staffBases(staff: me)
  return base in s.bases
```

- The body reads by id only (its own context's private queries, ACL queries) and returns `true`, `false` or a filter: conditions joined by `&&`, each a field of the type against a constant (`==`, `!=`, `<`, `in`, a bool field). No `||` inside one scope.
- **Granted scopes** (the default) are given by a role (`roleScopes: [Drivers.BaseDrivers]`); several granted scopes join with `||`.
- **`@default` scopes** apply to every caller of the actor type and join with `&&` (a member sees only their account).
- **Once a type has granted scopes for an actor type, a caller with none of them sees nothing.** Every role that should see drivers must grant `AllDrivers` or `BaseDrivers`; write the "all" scope from the start.
- A search gets the filter in its `where`; `[id]` outside the scope is `none` (a `Details` query answers `notFound`); a command on a record outside it is `forbidden` before the unit of work. A create command is not checked.
- Index the filtered field (`index byBase(base, …)`): the filter goes to the database.

The scope "by base" (or by region, by city) is in [references/scopes-by-base.md](references/scopes-by-base.md): the role keeps its bases, the employee's private query unites them, each context reads them through its ACL and keeps a local copy of the bases.

## Tests

Every permission and every scope gets a test, as the staff member, never only as `admin`:

```rr
test "A role by base sees the drivers of its bases"
  given
    …two drivers at two bases…
    [northDesk].Define(roleName: "North desk", rolePermissions: [Drivers.DriverDesk], roleScopes: [Drivers.BaseDrivers]).as(admin)
    [northDesk].Reach(roleBases: [b1]).as(admin)
    [e1].Enroll(employeeName: "Ava Brooks", withRoles: [northDesk]).as(admin)
  when
    Driver.Drivers().as(e1)
  then
    contains(driverId: maria)
    excludes(driverId: james)

test "A role that may not suspend does not"
  …
  when
    [maria].Suspend(reason: "A complaint").as(e1)
  then
    error(forbidden())
```

- One test that the scope shows its records and hides the others (`contains` and `excludes` on the list), one that a command outside it is `forbidden`, one that a role without the permission gets `forbidden`, one that the "all" scope sees everything.
- On `--driver web` a `when` that expects `forbidden` passes when the UI hides the action, and a list query goes through the table: the same test checks the UI.
- A list query in a `then` that names a screen's fixed filter (`showArchived: false`) lands on that screen's table; leave a fixed filter out and the driver may pick another screen.

## UI

- `set<Permission>` is edited by PermissionTree (the model's permissions and groups), `set<Scope>` by ScopeInput (the model's grantable scopes): pass them prefilled, `Edit(Role.Define(roleName: roleName, rolePermissions: rolePermissions, roleScopes: roleScopes))`.
- A role's own fields (bases) get their own command and action: `Edit(Role.Reach(roleBases: roleBases), label: "Bases")`.

## Pitfalls

- A test as `admin` proves nothing about access: admins are not scoped.
- Forgetting the "all" scope makes every existing role blind when the first scope of a type appears.
- A scope's filter on an optional field (`base Base.Id?`) hides the records without one from every scoped caller: decide whether "no base" is a base anyone sees.
- A scope body may not search (E1250): read the employee by id, then the roles by id.
