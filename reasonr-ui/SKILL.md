---
name: reasonr-ui
description: Build the apps of a ReasonR model from primitives: apps and menus, screens, cards with actions, tables and lists, forms and pickers, maps, live screens, the places the web test driver goes through, labels, texts and translations (texts en, texts de). Use when a task adds or changes *.app.rr, office.rr or screen declarations, a menu, a label or a translation, or when the web driver says an action is not available in the UI.
---

# Apps and screens in ReasonR

A ReasonR app is a menu of screens; a screen is a tree of primitives bound to queries and commands. There are no styles or layouts: what a primitive does not do is a new primitive (the `reasonr-primitive` skill). The catalog of the standard primitives is in the compiler's `internal/std/ui.rr`; the syntax is RFC §22 and the cheat sheet.

## An app

```rr
@title("Fareline Driver") @language(en) @platforms(web)
app(Auth.User, Drivers.Driver) Driver
  default(Messaging.Topic.Id, EntityPicker(search: Messaging.Topic.Find(text: text), label: name))
  Menu
    Duty
    Messages
    DriverHelp
```

- `app(Who…)` says who signs in; the actor type sets `me` in its screens. Each context maps it in its ACL (`actor Account = Drivers.Driver`).
- An id typed in a form or a filter needs a picker: `default(Type.Id, EntityPicker(search: …))` in the app (`default(set<X.Id>, …)` for a set). Two contexts may have types of the same name: write `Corporate.BusinessAccount.Find` in full.
- A screen belongs to every app that reaches it (a menu, a `Link`, an `onOpen`); W1302 names one no app reaches.

## Screens

```rr
@title("Driver chat")
screen DriverChat(driverId Driver.Id)
  Card(Driver.ChatDetails, live: true)
    driverName
    sos
    Actions
      Edit(Driver.Reply, label: "Answer")
      Confirm(Driver.Resolve, label: "Resolve the SOS", visible: sos)
  Table(ChatMessage.Messages, live: true)
    Columns
      at
      author
      text
```

- The command of an action on a card or a row acts on that row: the row value needs the id field of the command's type by its name (`driverId`, `accountId`). A self command (`command(self) Write`) goes in a `Card(X.MyChatState)` whose row carries `me` as `driverId`.
- `Edit(X)` without children shows every input; with children it shows those only, and an input not listed and not passed is an error (E0708).
- `Table(…, onOpen: Card)` opens a card screen with the row's id; `Toolbar` holds the actions that create (`Edit(X.Add)` of a `@create` command).
- `live: true` rereads the screen when the records it reads change.
- `Map` has no `Filters`; a page query on a map pages by `size` (up to 100: the framework's page) with a "more" button.
- A list query is at most `.limit(100)`: for more rows, a page query.

## Places and the web driver

Every node bound to a command or a query is a place (`Office.DriverChat:Driver.Reply`). `reasonrd test --driver web` puts each `when` through a place of the caller's app, and reads `then` through places too: a query no screen of the app shows cannot be checked on `web`. Give the query a place (a list on the actor's screen), or check another query.

## Texts

- Layout strings (`@title("…")`, `label: "…"`) are in the app's base language; `texts en` in a context's `texts.en.rr` labels model names (`AgentRow.desk "Desk"`, `DeskStatus.away "Away"`, errors' texts). Without a text a name reads in words (`placedAt` → "Placed at").
- A translation is `texts de` in `texts.de.rr` of each context and app (`src/apps/Office/texts.de.rr` for the app's keys and a module's: `Office:MenuGroup#2`, `Auth.MyAccount`). `reasonr check` warns (W1303) of every base-language text the translation misses: it is the checklist.
- The warning covers explicit texts only. A full translation also gives the fields and columns (`AccountDetails.balance`), the forms' inputs (`Account.Credit.amount`), the enumerations, the errors' and events' titles and the commands: list them from `reasonr build --dump-ui` (`texts`, `titles`, the screens' field nodes) and `--dump-schema` (methods and parameters).
- Placeholders (`{amount}`) are allowed in texts of errors, notifications and events only (E0714): a command whose `@title` has them gets a plain name in the translation ("Gutschreiben").
- Quotes inside a text are escaped (`\"`); a key given twice in one language is E0713.

## Polish

- Name screens and actions as the user does ("Take cash from a driver", not "Deposit").
- A label for each field whose name reads badly in words (`funded(label: "May work")`).
- `visible:` hides actions that do not apply (a command's `@when` state, a flag of the row).
- Look at the demo data in the apps: a list cut at 100 rows, a map of a few units, an empty board show what the screens hide.
