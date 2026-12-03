# Schema Field Reference

Every field requires `id`, `type`, and `label`. Supported types are:

`text`, `textarea`, `color`, `number`, `date`, `time`, `datetime`, `select`, `multi_select`,
`boolean`, and `reference`. Workflow inputs may also use `agent_team` (below); table schemas and AI
task inputs may not.

Common optional keys are `required`, `readonly`, `default`, `helpText`, `contentFormat`, and
`visible_when`. Numeric fields also accept `min`, `max`, `step`, `unit`, and `currency`.
`contentFormat` is only `plain_text` or `markdown`.

A field marked `workflowOnly: true` is written only by workflow steps: it is excluded from direct
create/update forms and provider defaults and is rejected on direct writes, so workflow logic owns
its value. It cannot be combined with `readonly` or `computed`. Use it for references a workflow
stamps — for example a parent `timesheet_id` or accounting `period_id`.

`input` optionally controls form presentation. Its `placeholder` is a non-empty string. A semantic
`time` field may set `input.variant: flexible_text` to render a text box instead of the time picker. A flexible
time field given a stored date-and-time (`2026-10-13T09:00`, e.g. an action input prefilled from a record's `datetime`
field) keeps its time part (`09:00`).
The runtime accepts an hour (`9`, `09`), compact time (`930`, `0930`), or colon time (`9:30`,
`09:30`), normalizes it to `HH:MM`, and validates it again on the server.

A `select` or `reference` field may set `input.variant: search` to render a filterable picker —
a search box over the option labels — instead of the plain dropdown. Leave the variant unset and
the field decides for itself: it renders the plain dropdown while it is short and promotes itself
to the searchable picker once it exceeds 15 options, so growing reference tables stay usable
without an edit. Set `search` to get the picker below that threshold, or `default` to keep the
plain dropdown above it. Under this variant `input.placeholder` is the search box's placeholder.
Options are matched by label, not by stored id.

A `select` with exactly two options may set `input.variant: switch` to render a two-way segmented
switch instead of a dropdown. Use it for a choice between two modes that changes what comes next,
such as "Add to a queued task" or "Start a new task", with `visible_when` on the fields or input
sections of each mode. A third option is an error: a choice among three or more stays a dropdown.

A `multi_select` field or a `multiple: true` reference may set `input.variant: list` to render its
options as a scrolling list of rows with checkboxes instead of a grid of chips. A filter box appears
past 7 options, and the list shows how many are selected with a Clear link. Use it when labels are
long (`TB-012 · Checkout with a saved card`) or there are many options to pick several from; pair it
with a wide dialog (`action_dialog.size: wide`).

A `reference` field may set `input.no_options_text` (a non-empty string) to say what to do when its
picker has nothing to choose from, typically because `reference_where` leaves no rows. Forms show it
under the empty picker in place of `helpText`. Point to the other way forward, for example the
other side of a switch: `No queued tasks. Choose Make a new task instead.`

A `text` field may set `input.variant: workspace_folder` to link a record to a workspace folder —
the place a customer's or project's documents live. Forms show a folder picker instead of a text
box, and the field stores the folder's workspace path while every surface (tables, cards, detail)
shows only the folder's name. `input.root` (a folder path, no globs or `..`) is where the picker
opens; people can open subfolders but never browse above it. Pair the field with a
`file_collection` source whose `folder` param binds to it:

```yaml
- id: folder_path
  type: text
  label: Documents folder
  input: {variant: workspace_folder, root: Proposals}
```

The picker lists folders as the viewer, so it shows nothing they could not already list, and hides
hidden and underscore-prefixed system folders. Share-link viewers get a plain text box.

Select options are non-empty strings or exact `{value, label}` objects:

```yaml
options:
  - value: in_progress
    label: In progress
  - value: done
    label: Done
```

Never substitute `id`, `name`, or `title` for `value`. Stored values must match option values.

Reference fields may set `multiple: true` to hold an array of referenced row ids. Use this for a
team-maintained vocabulary such as labels, tags, or skills. A multi-value reference cannot have a
default or participate in a query path, unique constraint, or row-policy scalar. When it has a
relation, that relation must use `onDelete: block`. Filter it with `includes` / `not_includes`. Every stored id
must resolve to a row the writer may read.

```yaml
- {id: labels, type: reference, label: Labels, referenceTable: labels, multiple: true}
```

Reference fields require `referenceTable`. Optional `reference_filters[]` entries contain
`record_field`, `value_field`, and optional `when_empty: none|all`. Optional `reference_where` is a
static equality filter on the referenced table (for example `{archived: false}`) that narrows the
offered options; it is reference-only and combines with any `reference_filters`. Load the referenced
table in a view that must render labels or provide a dropdown.

A workflow input `reference` may set `reference_exclude: {table, field}` to leave out every option
whose id already appears in `field` of an app table, for example people who already have a profile:

```yaml
- id: user_id
  type: reference
  label: Invited person
  referenceTable: keeper_app_members
  reference_exclude: {table: members, field: user_id}
  input: {no_options_text: Everyone you invited is already set up.}
```

`field` is a `text` field or a reference to the same table as the input. The runtime reads that
table as the viewer when it opens the dialog, so it narrows the choice only: a table the viewer
cannot read leaves the picker unfiltered, and the workflow must still reject a duplicate itself.

Add `where` to count only some rows of that table: a literal, or `{input: <id>}` for the value of
another input of the same workflow. For example, leave out the scenarios already in the suite the
dialog adds to:

```yaml
- id: scenario_ids
  type: reference
  label: Scenarios
  referenceTable: scenarios
  multiple: true
  reference_exclude:
    table: suite_scenarios
    field: scenario_id
    where: {suite_id: {input: suite_id}}
```

An `{input: ...}` value is read from the action's preset parameter (`input__suite_id`) or the
workflow default when the dialog opens, so bind it from the view and hide it
(`action_dialog.hidden_inputs`); changing it inside the dialog does not re-filter. While the input
has no value the picker stays unfiltered. Every `where` field must exist on the table and every
bound input on the workflow.
It is not accepted on schema fields or AI task inputs, because an edit form would drop the record's
own current value. Use it on create-style workflows, not on ones that change an existing row.

## Choose an agent team: `agent_team` (workflow inputs only)

An `agent_team` input asks the person which of the app's agent teams gets the work. Keeper fills
its options when it opens the dialog, from the teams switched on in Manage → Agent teams, as this
person may use them: the same list as "Give to <Team>". The app never lists teams itself.

```yaml
- {id: team, type: agent_team, label: Who runs it, required: true}
- {id: tester, type: agent_team, label: Tester, only: [tester]}   # every Tester the app has added
```

- Each option shows the team's name and line from its job description and the most one run can
  charge this person. A team the person can't hand work to is shown disabled with the reason; a
  team that is switched off is left out.
- With exactly one usable team, it is chosen for the person.
- `only: [kind, ...]` narrows the options to team kinds (`writer`, `researcher`, `analyst`,
  `tester`); every instance of a kind is offered. Unknown kinds fail validation.
- No `options`, `default`, `computed` or `multiple`. The value is the chosen team's id, a string.
- Saving checks the chosen team again before anything is written. Give the saved record to it with
  a follow-up bound to the input: see
  [handing the saved record to a team](../views/providers/workspace.md#handing-the-saved-record-to-a-team).
- To keep the choice on the record, write `{bind: input.team}` into a `text` field.

`referenceTable: keeper_principals` is a runtime-owned principal reference, not an application
schema or JSONL file. For an app-admin form, Keeper supplies a bounded directory typeahead and
returns the selected opaque ID. Ordinary editors receive only contextual options already allowed by
their row policy. Never ask a user to type, derive, or seed a principal ID manually.

Use `referenceTable: keeper_app_members` when the value must be an active member of the current
app, such as an assignee, project grant, or group member. It is a runtime-owned app-scoped table and
needs no schema or JSONL file. Historical references remain valid after membership is removed.

`computed.kind` supports only `now`. Computed fields support timestamps only:

```yaml
computed:
  kind: now
  on: create
  format: datetime
```

`on` is `create`, `update`, or `always`; `format` is `iso`, `date`, `time`, or `datetime`.
Computed is always an object; `computed: true` or `computed: false` are invalid. It cannot contain
scripts or derive one field from another. When a date or time is system-owned, model it as a
readonly schema `computed` value and omit it from writable forms and provider defaults.

Coercion highlights: number accepts numeric strings; boolean accepts common true/false strings;
empty select/reference becomes null; `multi_select` and multi-value reference become a trimmed,
deduplicated string array;
time is `HH:MM`; datetime is `YYYY-MM-DDTHH:MM`; color defaults must be hex such as `#10b981`.
