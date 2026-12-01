# Foreign reads: four ways

A legacy command that reads another entity's fields (`context.Get(other).Field`) does one of four things in ReasonR. Ask in order:

1. **Does the caller already know it?** The UI or the client read it on the screen: pass it as an argument. The command still checks what it must (existence, its own state). Good for display names and choices the user made.

2. **Is it needed only to decide or to enrich, and may it be a moment old?** Read it in `prepare`: queries of the same context, ACL queries for another. The value is journaled with the command, so a replay is the same. Good for prices, routes, a referenced item's state (exists, archived), geocoding.

3. **Is it needed every time, and does the owner publish its changes?** Keep a local copy from the owner's events in the receiving context, through the ACL's reactions. Good for a driver's vehicle class in Dispatch, a rate card's version in Booking.

4. **Is it an invariant across both?** Move the check to the owner: the first aggregate calls a command of the owner, which checks its own fields and raises the error. Good for limits and balances (a business account's spending limit is checked by the account).

What never works: reading the other aggregate's fields inside the unit of work. The compiler forbids it (E0217), and it would make the command wait.

## Examples

| Legacy read | Way |
|---|---|
| A ride's command reads the driver's name to notify the rider | 1 or 3: the name is in the driver's event the ride already reacted to |
| A booking reads the route length from a routing service | 2: `prepare` with an external query |
| A new vehicle model checks that its make is not archived | 2: `prepare` with the make's `stateOf` |
| A base checks that its city exists | 2: an ACL query of Geo by the city's code |
| A ride checks the business account's limit | 4: the account's command checks and raises `limitExceeded` |
| Every command reads the tenant's settings | 3 or 2: a copy, or `prepare` with the settings query |
