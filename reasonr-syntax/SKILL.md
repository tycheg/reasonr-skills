---
name: reasonr-syntax
description: The style of ReasonR code — declarations, annotations, calls, chains, names, documentation comments and formatting — and the names the language reserves. Use when writing or reviewing any *.rr file, before the first `reasonr check` of a new file, or when E0103, E0104 or a reserved name stops the compiler.
---

# ReasonR style

ReasonR reads as prose about the business: declarations say what things are, commands what may happen, events what happened. The cheat sheet (`docs/cheatsheet.md` of the compiler) is the syntax; this is how it is written.

## Declarations

- One aggregate or actor per file, named after it (`ticket.rr`); a type may be declared in several files (`actor Driver` in `people.rr` and `chat.rr`) when a part belongs with another subject.
- Order inside a type: fields, machine and timeouts, indexes, public commands, private commands, events, notifications, errors, queries.
- `##` above a declaration is its documentation (the LSP and `explain` show it): one or two sentences in the domain's words. `#` is a comment for readers of the file: a file starts with `# contexts/Context/file.rr`.
- Values (`value TallyKey`) for rows and keys, enums for states; an enum value reads as a word (`onHold`, `noPass`).

## Names

- Public commands are what the user does, in PascalCase imperative (`TakePass`, `Withdraw`); private commands camelCase (`settleRide`); events past tense (`passTaken`, `withdrawnSet`); errors what is wrong (`notEnoughBalance`); queries what they give (`Tickets`, `MyChat`, `detailsOf`).
- Parameters, fields and variables of a method must all differ (E0103, E0104): a parameter takes another word (`heading` for a `title` field, `subjectLine`, `onlyPush`, `sum`), or a prefix that says where it goes (`atDesk`, `forBases`, `inClass`, `withState`).
- Reserved: `none`, `after`, `rule`, `caller`, `app`, `me`, `id`, `now`, `today` — not field, parameter or enum names.
- The `@title` of a command, event or error is the sentence a report and the UI show: `@title("Take {amount} from a driver")`, placeholders by parameter.

## Calls and chains

- Arguments are named, one per line when they do not fit 100 columns, with a trailing comma.
- A search is a chain, one step per line: `[Ticket]` / `.where(status == withStatus?)` / `.sort(desc(updatedAt))` / `.page(pageReq)` / `.select(Row(…))`.
- `[x]?.cmd()` calls when the record exists; a call that creates the record is `[x].cmd()`.
- Branches stay shallow: `if` then `return`, errors collected and `if hasErrors` / `return`.

## Formatting

`reasonr fmt -w src` before each commit; `reasonr check` with no warnings: W1001 (unused), W1240 (no index covers a search), W1302 (a screen no app reaches), W1303 (a missing translation) are each fixed, not ignored.
