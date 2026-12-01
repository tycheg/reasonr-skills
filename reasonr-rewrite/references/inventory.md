# The inventory table

One table per legacy domain. The counts are the files (or classes) of commands, queries and events of the entity, so the share ported can be measured.

```markdown
## Organization

| Legacy | C | Q | E | What | Target | Stage |
|---|---|---|---|---|---|---|
| Organization/Bases | 4 | 5 | 4 | port, CRUD | `Organization.Base`: the branch drivers work with | T0 |
| Organization/Brands | 4 | 3 | 4 | drop | Removed to simplify the model | — |
| Common/Globals | 0 | 1 | 1 | merge | `Company` | T0 |
| Organization/BaseTotals | 0 | 0 | 8 | counter | Rides by day × base (Reporting) | T3 |
```

- **What**: `port`, `merge`, `counter`, `external`, `drop`; add `CRUD` for the reference data idiom.
- **Target**: the full name in the new model and one line of what it is there.
- **Stage**: the stage that ports it; `—` for a drop.

At the end of each stage, the progress file lists the rows done with their final names, and any row whose decision changed, with why.

Count before you plan: entities, commands, events, queries and errors per domain, and lines of logic. A total like "≈400 commands, ≈210 queries, ≈72,000 lines" sizes the stages and shows how much the reference data idiom saves.
