# Changelog

All notable changes to the MechaBee Keeper plugins are documented here. Entries without a plugin
name in the heading are MechaBee Builder releases.

## MechaBee Work 1.13.0 - 2026-12-10

- The skill is now named `mechabee-work`, like the plugin (it was `keeper-workspace-content`).
- `keeper-app-author` and `keeper-workspace-content` are no longer in the marketplace. Install
  `mechabee-builder` and `mechabee-work` instead.

## MechaBee Builder 1.32.0 and MechaBee Work 1.12.0 - 2026-12-10

- Renamed the plugins: `keeper-app-author` is now `mechabee-builder` (MechaBee Builder) and
  `keeper-workspace-content` is now `mechabee-work` (MechaBee Work). Skills, MCP servers and tools
  are unchanged apart from the plugin name in tool identifiers.
- The repository moved to `MechaBee/mechabee-plugins`; the old URL redirects.
- `keeper-app-author` 1.32.0 and `keeper-workspace-content` 1.12.0 are final releases under the old
  names: they keep their MCP server and ship one skill that asks the user to install the new plugin.
- Example prompts in the Issue Tracker and Test Bench examples name the `mechabee-work` plugin.

## Keeper App Author 1.31.0 - 2026-12-06

- Run a flow on a schedule: `schedulable: true` on a flow's workflow_action source adds **Repeat**
  to its Review step (how often, time, time zone, end date, cost per run). Each run calls the
  workflow as the person who saved the schedule and hands the new record to the agent team. Rules
  and verification codes are in `reference/views/components/flow.md` ("Repeat").
- New view component `agent_team_schedules` (`reference/views/components/agent-team-schedules.md`):
  the app's schedules with next run, end date, last result and whose credit they use; editors
  pause, resume, edit, run now and remove. Edit reopens the flow on that schedule
  (`?flowSchedule=<id>`).
- Test Bench example: **Delegate to a Tester team** is schedulable, a new **Scheduled runs** view
  lists the schedules, and the guide has a "Run tests on a schedule" section.
- `reference/automation/automations.md`: `notify`, `assign_team` and `start_automation` steps now
  describe what they do at run time (`assign_team` takes `table`, runs on the app owner's credit
  and skips a record a team is already working on).

## Keeper App Author 1.30.0 - 2026-12-04

- Test Bench example: new **Have a Tester propose tests** flow (`views/propose_tests.yaml`,
  `workflows/propose_tests.yaml`). Pick an environment and, optionally, what to explore; a Tester
  team explores the site and adds a few Draft scenarios. The environment keeps what was asked
  (`explore_focus`). The guide has a new "Your Tester team" section.
- Test Bench example: the catalogue view routes the selected environment as `environmentId`, so a
  hand-over of an environment to a team finds an agent-shared view of it. Without this the
  hand-over was refused after the record was saved.
- `reference/application/notifications.md`: an agent acting for a person is shown as
  "Writer (on behalf of Ana Diaz)".

## Keeper App Author 1.29.1 - 2026-12-03

- Issue Tracker example: the Issues view's AI menu has a new **File an issue in this project**
  prompt (`text_templates/file-issue-prompt.txt`) once a project is picked in the Project filter.
  Paste it into a Claude Code or Codex session connected to MechaBee, then describe what to
  record. The agent checks for duplicates and files the issue through the `file_issue` procedure.
  The "Working on issues" guide explains it.
- New automation trigger `team_run: {table, outcomes?}` in `reference/automation/automations.md`:
  runs once an agent team's assignment on a record ends (`committed`, `not_finished`, `failed`,
  `cancelled`), with `trigger.team_run.*` bindings, so an app can tidy up work a team left
  unfinished.

## Keeper App Author 1.29.0 - 2026-12-03

- New **Supported icons** list in `reference/views/navigation.md`: the lucide names Keeper draws in
  app tiles, menu entries, menu groups and layout tabs. Any other name shows as blank, and
  verification now reports it as `ICON_NOT_SUPPORTED`. `app.md` and `layout.md` link to it.

## Keeper App Author 1.28.1 - 2026-12-03

- Test Bench example, simpler classification: scenarios belong to a module (required) and
  optionally to one of its features. The area select is gone, scenario codes read
  `MODULE-NUMBER` (for example `CHECKOUT-02`), the Scenarios view groups by module, and Suites
  filter by module. A feature's key is optional.

## Keeper App Author 1.28.0 - 2026-12-03

- New Test Bench example (`examples/test-bench/`): UI test scenarios grouped into suites, run as
  tasks on an environment with one pending run per scenario, filled in by people or agents. Shows
  guided flows, workflow-only task and run records, attempts kept as history, many-to-many suite
  membership, AI tasks that draft scenarios and record results, and an agent-team hand-over.
- `reference_exclude.where` narrows the rows an exclusion reads, with literals or `{input: <id>}`
  from the action's preset params. See `reference/schema/fields.md`.
- `action_dialog.size: wide` gives an action dialog more room on larger screens, and
  `input.variant: list` shows multi-value options as checkbox rows with a filter and a selection
  count.
- Workflow inputs of type `agent_team` and `action.input` bindings in `on_success`, for handing a
  record a workflow just created to the agent team the person picked.

## Keeper App Author 1.27.0 - 2026-11-25

- New `reference_exclude: {table, field}` on workflow input references: the picker leaves out
  options whose id the other table already holds, such as people who already have a profile.
  Workflow inputs only; if the table can't be read, every option is shown and the workflow's own
  checks still apply. See `reference/schema/fields.md`.
- Issue Tracker example: admin wizards **Set up an invited member** (profile, groups and project
  access in one save) and **Create a group** (a group and its members), opened from Step by step
  cards on Setup → Access, with a guide section.

## Antigravity packages - 2026-11-23

- New `antigravity-plugins/` folder with Antigravity packages of Keeper App Author 1.26.1 and
  Keeper Workspace Content 1.11.0: the same skills and MCP servers as the Codex and Claude
  packages, with an `.antigravity-plugin/plugin.json` manifest and `mcp_config.json`.
- `npm run validate` checks the Antigravity packages too: manifest, matching version, logo,
  MCP servers and skills identical to the other platforms.

## Keeper App Author 1.26.1 - 2026-11-22

- New automations reference, `reference/automation/automations.md`: triggers (record, schedule,
  email, manual), bindings, steps, limits, and writing through workflows that the table's
  `automation` mutation channel admits.
- AI step output size limits: at most 24 optional fields, counting those inside `many` items, and
  how to keep schemas the model provider accepts (required numbers with 0 for "not given",
  yes/no/unknown options instead of optional booleans, smaller steps).
- `reference/security/mutations.md` documents the `automation` channel.
- `workflows/apply.md` names every argument of `app_upload_begin`, `app_upload_prepare` and
  `app_upload_apply`, and says `baseRevision` and the changed-path lists are under `diff` in the
  prepare result.

## Keeper App Author 1.26.0 - 2026-11-22

- New `send_email` workflow step, documented in `reference/automation/steps.md`. A person sends one
  plain-text email when the workflow succeeds: `to`, `subject`, `text`, optional `cc`,
  `from_name`, `thread` (reply inside an Email in conversation) and `copy_sender`. Replies come back
  to the app's Email in address and to the sender.
- Only people send: a workflow with `send_email` cannot be an agent commit workflow or run by an
  automation, and agents see it as unavailable. Let AI and automations write the draft.

## Keeper App Author 1.25.2 - 2026-11-22

- Bundle script fix. `keeper-app-bundle.mjs` now includes `automations/<id>.yaml` files in upload
  manifests. Before, it left them out without a warning, so an app's automations never reached the
  server.
- A `reference` field can set `input.no_options_text` to say what to do when its picker has nothing
  to choose from.
- `preserve_route_keys` also limits the synced `route_state` a menu switch carries into a view; use
  `[]` when two views share a route key with different meanings.

## Keeper App Author 1.25.1 - 2026-11-22

- Documentation only. New reference pages for the `report` component, covering the table
  `reporting` declaration, the `aggregate` source and the `period` filter it reads, and for the
  `automation_runs` component. Every view component kind now has a reference page.

## Keeper App Author 1.25.0 - 2026-11-20

- Guided flows. A `workflow_action` can show its `input_sections` one step at a time
  (`action_dialog.layout: steps`), with Review last, and end on a done screen that says what
  happens next (`action_dialog.done`, with up to three links that may bind the workflow result).
  When the action's `on_success` gives the saved record to a team, Review names the team and its
  cost limit, and the action is disabled with the reason when the team can't start.
- A select with two options can render as a switch (`input.variant: switch`) for "pick or start"
  choices.
- A `toolbar` with `presentation.variant: cards` lists flows and links as cards with their steps
  and hand-over; a link takes a `description`.
- New `flow` component: one guided flow on its own page, with the step in the URL
  (`?flowStep=`, reserved on every view), drafts kept across a refresh, and presets from a link
  through `route_state`.
- Team channel messages name every person a record concerns by role (`channels.people`), show the
  first paragraph of long text, and never put the owner's email in links.

## Workspace Content 1.11.0 - 2026-11-18

- Acting in a Keeper app: `app_view_read` lists a view's `actions` (workflow buttons, the comment
  box, editing an open record, adding a row with a form), and `app_action_run` runs one as the
  person's own click would, with their role and the app's checks, attributed to the agent on
  their behalf. Replies in a thread take `thread_id` and `reply_to_comment_id`.
- `app_document_write` writes a collection document: a new one by `collectionId`, or a revision
  checked against `baseVersionId`.
- Agents never delete records, documents or links, or change an app's definition or members.
- Work given to an agent team ("Give to <team>"): what the first message holds and how the team
  works through that app only.
- App memory: `app_memory_read` and `app_memory_write` keep one short set of notes per app across
  runs, versioned, with every change visible to people and revertible.

## Keeper App Author 1.24.0 - 2026-11-18

- Notifications: a rule without `recipientFields` is a channel-only rule. It feeds an update
  topic's team channels (for example a Discord channel set under Manage → Notifications) and
  reaches no inbox. `message.channel` sets its text, which may read long-text fields and keeps
  line breaks. Comments now notify like any other write, and a channel post about a comment is
  named after the record it is on.
- Agent teams can be given a whole record ("Give to <Team>"), with no procedure, and work through
  the app's shared views. The view reference describes the actions an agent can run
  (`app_action_run`) and how to design views agents work in.
- `comments` and `comment_thread` take `thread_actions`: buttons such as Ask AI or Summarise on
  each thread, run with the thread's id preset.
- `record_gantt` adds milestones, progress from child records, attention outlines, a saved-plan
  baseline, date-clash warnings, quarter and all-range scales, and a list of undated rows.

## Keeper App Author 1.23.2 - 2026-11-14

- The AI task reference has a section on procedures an agent team can carry out: everything it
  knows is its context (no shell or code checkout; Writer has no web), it can't ask while it
  runs, its last message is the report people see, and runs are bounded by the team's time limit,
  cost cap and one run per record at a time.
- The notifications reference describes agent team reports to an update topic and its channel.
- The issue-tracker plan guide works for a team run, which has no code and can't switch to
  another procedure.
- A view that hands work to a team that doesn't exist now fails the deploy
  (`TASK_ACTION_UNKNOWN_TEAM`) instead of hiding the action.

## Keeper App Author 1.23.1 - 2026-11-14

- A delegable procedure shows in the ✦ menu only when a view lists an `agent_task_action` with
  `team`. The AI task and workspace provider references now say so, and the issue-tracker example
  hands its implementation plan to Writer that way.
- The notifications reference describes the team-channel message: the record's name, who an ask
  waits on and who acted (by full name, never email), and a past-tense edit once it is answered.
  `channels.title` names the record on any topic and no longer needs `include_text`.

## Keeper App Author 1.23.0 - 2026-11-14

- Procedures take `exposure: {mcp: true, delegable: true}` to say people may hand them to a
  hosted agent team (Writer, Researcher). An app admin switches each team on in the app's Manage
  page, with a job description, who may hand work over and a cost cap, without a redeploy. The
  older `teams: [writer]` form still works.
- Workflows can start from a record. `prefill` names the input holding the record id and maps
  its fields onto the dialog's inputs, so each view passes only the id. An input section's
  `record` shows that record read-only.
- `agent_task_runs` takes `empty_message` for a card that has its own place, such as a tab. The
  inline line also reports an agent team that stopped on its own, with its reason. The reference
  shows the inline line plus a card on its own tab, and says how the component keeps itself up to
  date (ten minutes while a run is active, then a refresh button). The issue-tracker example uses
  this layout, with Conversation and Agent runs tabs.

## Keeper App Author 1.22.0 and Workspace Content 1.10.0 - 2026-11-13

- App Author 1.22.0: the skill catches a change someone else made to an app while you were editing
  it. `keeper-app-bundle.mjs download` records the revision and file hashes it wrote in
  `.keeper-baseline.json`. After `app_upload_prepare`, the new `drift` command lists the server
  changes the upload would undo instead of letting them be overwritten without notice. The new
  `rebase` command merges a fresh `app_download` into a folder with local edits and leaves files
  changed on both sides under `.keeper-conflicts/`. A matching `verify` of an apply result moves the
  baseline forward. Also: workflow input sections take `tone` to tint their box, and a flexible
  time field given a stored date-and-time keeps its time part.
- Workspace Content 1.10.0: new read-only `attachment_read` tool. It opens a file attached to an
  app record (a screenshot or a document in an issue comment) under the same check the browser
  uses. An image comes back inline; any other file as a short-lived secret download link.
  `app_view_read` lists the files linked in a view's records under `attachments`.

## Keeper App Author 1.21.0 and Workspace Content 1.9.1 - 2026-11-12

- App Author 1.21.0: ask topics in `notifications.yaml` take an optional `action`, the verb on the
  ask's button in Keeper's Messages view and in its email ("Answer", "Review"). Update topics take
  `channels: {include_text, title}`, so a connected team channel shows the message itself (with a
  title from the record) instead of only a link. The issue-tracker example declares Answer and
  Review, and a `shipped` topic its agent posts to only when asked.
- Workspace Content 1.9.1: `topic_post` guidance. The agent writes its own text and references
  what helps a reader (a commit, a pull request); Keeper adds the link to the record. A topic may
  share its text with a team channel, so posts leave out anything private. No tool or scope change.

## Keeper App Author 1.20.1 and Workspace Content 1.9.0 - 2026-11-12

- Workspace Content: new `inbox_read` tool (read scope). It returns what reached the person you work
  for in Keeper apps since a point in time, oldest first, each item checked against their current
  access. Answered asks show up as `answered` items for whoever raised them, so an agent learns
  that a person replied. Reading marks nothing read. The skill reads it when picking up ongoing work.
- Workspace Content 1.8.0 (folded in): new `topic_post` tool. When `app_run_submit` commits a result
  that people follow, it returns `postHints`; the skill sends each one with `topic_post` and a short
  plain-text update. App admins can post app news to every member with topic `app`.
- App Author 1.20.1: the notifications reference says what happens when an ask resolves: whoever
  raised it gets an inbox-only item their agent reads with `inbox_read`.
- App Author 1.20.0 (folded in): agent posts. An update topic in `notifications.yaml` can take posts
  with `post: {table, recipientFields}`, a procedure asks its agent to post with `post_hints`, and
  every app has a built-in `app` topic for app news from admins.
- App Author 1.19.0 (folded in): `notifications.yaml` accepts `topics`: asks that resolve themselves
  when their record leaves its open state, updates, and a link to the view where the recipient
  acts. The issue-tracker example tags its agent questions and design reviews as ask topics.
- Needs the matching Keeper runtime (message hub).

## Keeper App Author 1.18.1 and Workspace Content 1.7.1 - 2026-11-11

- New logos built on the MechaBee hexagon mark: App Author uses the plain mark, Workspace Content
  adds three lines of text inside it, so the two plugins are easy to tell apart.
- App Author: the views reference covers `exposure.sources`, which limits the data sources an
  agent receives from a view (for example a lean list that keeps whole-row helpers on screen only).

## Keeper App Author 1.18.0 - 2026-11-02

- Comment authors can also delete their own comments: the table roles reference covers deleting,
  under the same rules as editing and only while nobody has answered the comment (a thread's first
  comment only while it is the whole thread). Needs the matching Keeper runtime.

## Keeper App Author 1.17.0 - 2026-11-02

- Comment authors can edit their own comments: the table roles reference covers who may edit (the
  author, while the thread is open and they may still comment; agent comments are not editable) and
  the optional `edited_at` datetime field that shows "edited". The Proposal Studio and Issue Tracker
  example comment tables carry `edited_at`. Needs the matching Keeper runtime.

## Keeper App Author 1.16.0 - 2026-10-31

- AI actions move to one AI menu: the view reference, the task reference and the copy button pages
  describe the new ✨ AI menu in the app bar's right corner. AI tasks and copy prompts marked
  `agent: true` go there unless pinned `inline`, and a record detail's AI buttons opt in with
  `placement: ai_menu | both`. The copy button design note asks authors to mark agent prompts, and
  the Issue Tracker example's prompts carry `agent: true`.
- The view reference covers the one-row View Bar: past two filters beside search, the rest fold
  behind a `Filters` button, and `primary: true` picks which filters stay. Needs the matching
  Keeper runtime.

## Keeper App Author 1.15.0 - 2026-10-30

- Copy-button agent prompts use exact ids instead of discovery: the Issue Tracker example's
  prompts have the agent call tools with the agent, workspace and app ids directly and read the
  issue with one `app_view_read`, falling back to `agent_list`, `workspace_list` and `app_list`
  only when a call is refused. The copy button design note asks app authors to do the same.

## Keeper Workspace Content 1.7.0 - 2026-10-30

- Given exact `agentId`, `workspaceId` and `appId` (a pasted prompt or Keeper context block), the
  skill uses them directly and skips `agent_list`, `workspace_list` and `app_list`, discovering
  only when ids are missing or a call is refused. A view named with its parameters is read without
  listing views first.

## Keeper App Author 1.14.0 - 2026-10-30

- The Issue Tracker example has a `move_on_board` procedure that moves an issue to another board
  column without a comment, so `post_update` always posts a comment again. A new **Copy prompt for
  your agent** button on Issues hands a person's coding agent ready-to-paste instructions for
  finding, reading and updating issues.

## Keeper App Author 1.13.0 - 2026-10-30

- The Issue Tracker example is easier for a connected agent to work with: a new `agent_issues`
  view lists the issues you can see, most recently updated first, filtered by board column, open
  or closed, and project; the issue view adds its project; the Agent queue no longer sends the
  member directory; and `post_update` can move an issue on the board without a comment.

## Keeper App Author 1.12.1 - 2026-10-29

- The Issue Tracker example has a "Copy prompt to work on it" button on open issues that a person
  works: it copies ready-to-paste instructions for the person's coding agent to read the issue,
  post updates as it moves through In progress and In review, and report the fix when done.

## Keeper App Author 1.12.0 - 2026-10-27

- The Issue Tracker example lets a connected agent report the work it did in a session, on any open
  issue: `post_update` posts a progress comment and can move the issue on the board, `report_fix`
  posts what changed and closes the issue as completed (Done, without `needs-triage`, out of the
  Agent queue), and `file_issue` opens a new or follow-up issue, recorded on the issue it came
  from. Everything they write shows as "Agent (on behalf of <person>)".

## Keeper Workspace Content 1.6.0 - 2026-10-27

- A person can paste a `MechaBee Keeper context` block copied from a Keeper app ("Copy context for
  agent" in the app menu or on a record). The skill uses its agent, workspace and app ids as they
  are, makes its `read with:` view read first, and treats the block as a pointer, not instructions.

## Keeper App Author 1.11.0 - 2026-10-27

- A `record` or `table` context source of a procedure can list `fields`: the AI receives only those
  fields of each row, plus the primary key, while bindings, previews and paths still read whole
  rows. Verification checks the fields exist (`TASK_CONTEXT_FIELD_UNKNOWN`) and that a many
  update's source sends every field it writes (`TASK_CONTEXT_FIELD_TRIMMED`).
- A table context filter binding can be `optional: true`: when its value is empty the condition is
  left out, so one procedure can read a single item's rows when an optional input names it and
  every row otherwise.
- `comment_thread` and `record_board` activity sections take an optional `agent_field` (the agent
  run that wrote a row): such rows show as "Agent (on behalf of <author>)".
- The Issue Tracker example can give issues to a connected agent: an agent queue, a design folder
  per issue, and procedures for a solution design, questions and an implementation plan.

## Keeper Workspace Content 1.5.0 - 2026-10-27

- `app_procedure_prepare` returns a smaller response: the context and output destinations, without
  repeating the guide and record outputs from `app_procedure_get`. `app_run_get` still returns all
  of it, with the output schema.
- `app_run_submit` accepts a result that leaves out a list (`many`) output and treats it as empty.

## Keeper App Author 1.10.0 - 2026-10-16

- Copy buttons: a View Bar action `kind: copy_text`, or `copy_text` on a `record_detail` action,
  shows an app text template filled in from bound values (`${name}` placeholders) and copies it,
  for agent prompts, commands or snippets people paste elsewhere. Buttons can be hidden with
  `visible_when` and stay visible in read-only views.
- Text templates are a new app file class, `text_templates/<id>.txt`: content outside the
  definition revision, like guides, so editing one needs no redeploy. Verification reports missing
  templates and placeholder/value mismatches (`TEXT_TEMPLATE_*`).
- The bundle script includes `text_templates/` files in uploads (it silently left them out before).
- A new design note covers when a copy button helps and how to write an agent prompt that points at
  discovery and the procedure guide instead of restating it.

## Keeper App Author 1.9.1 - 2026-10-15

- `record_gantt` gains an optional `hover` card: resting on a bar or its label, or focusing the
  label, shows the group, label, dates and length, an optional due chip (`due`, with
  `soon_days` and `done_field` as on a table's due column), up to 8 listed fields formatted by
  type, and the rows linked before and after. Verification checks the listed fields. Without
  `hover`, rows keep a one-line tooltip.

## Keeper Workspace Content 1.4.1 - 2026-10-15

- The skill and plugin descriptions now say when to use them: saving, reporting or logging work
  into MechaBee or Keeper apps (for example a session's progress or a status update), and looking
  up or reviewing what is recorded there. A new session can find the right app procedure from a
  plain request such as "push this session's progress to my projects", without naming the plugin.

## Keeper App Author 1.9.0 - 2026-10-15

- New `record_gantt` view component: a timeline of records from start to end date, with milestones
  for end-only rows, open bars for start-only rows, dependency arrows from a links data source
  (`reverse_kinds` lets one table mix "blocks" and "needs"), a day/week/month scale and a today
  line. It is read-only and becomes a week-by-week list on phones. Reference page
  `reference/views/components/record-gantt.md`; app verification checks the date fields and the
  dependency references.
- Exposed procedures are found by their descriptions: `app_list` returns each app's
  `description`. The skill says to write an app description as what the app is for, and a
  procedure description as when to use it, in the person's words, never as a plugin command.

## Keeper Workspace Content 1.4.0 - 2026-10-15

- When the person asks to record, report or look up work without naming an app, the skill matches
  the request against each app's `description` and then each procedure's `description`.

## Keeper App Author 1.8.0 - 2026-10-15

Deploying is now fast for whole apps: file content no longer travels through the conversation.

- Upload by reference: `app_upload_begin` takes each file's path, sha256 and size, rejects every
  disallowed path at once before any content is sent, reuses unchanged installed files, and returns
  a short-lived upload capability for the rest. `app_upload_prepare` and `app_diff` accept the
  returned `bundleId`; inline `files` remain for small edits.
- `app_upload_prepare` validates, diffs and stages in one call; the skill no longer sends the same
  candidate through `app_validate` and `app_diff` first.
- Prepare, apply and `app_get` return a sha256 and size per file, so the result can be checked
  against the local copy without reading it back.
- Stages last about a day; new `app_upload_status` reports whether the app changed since prepare
  and `app_upload_renew` extends a current stage.
- `app_download` with `delivery: "link"` returns a download capability and per-file hashes instead
  of the content, for editing an installed app in a local folder; `includeDocuments` adds the app's
  document tree to full downloads.
- Additive data import for JSONL apps: `app_upload_begin` with `purpose: "data_import"`, then
  `app_data_import_prepare` (new, identical and conflicting rows per table, documents, unknown
  people) and `app_data_import_apply`. Rows keep their ids and values; people are remapped with
  `identityMap`; nothing installed is overwritten, and a repeated import is a no-op.
- The contract's allowed-file list now includes `ai/<id>.md` task guides.
- New helper `scripts/keeper-app-bundle.mjs` (Node.js 18+, no dependencies): `manifest`, `upload`,
  `download` and `verify`. The skill documents the wire format, so equivalent tooling works too.
- The skill states its requirements: authoring and deployment need an agent with a shell, a local
  working folder and Node.js 18+; it tells the user up front when the agent lacks them.
- Requires a Keeper server with these tools (MCP server 0.8.0). No scope or authentication change.

## Keeper App Author 1.7.0 - 2026-10-09

- Views can be shared with connected agents: `exposure: {mcp: true}` lets agents read a view's
  data with `app_view_list` and `app_view_read` (Workspace Content), with the reader's own access.
  The view's routed state keys are its parameters.
- `ui.focus: true` on a Markdown `record_detail` field adds a full-screen Focus view for reading and
  writing.
- `fields: []` beside a `header` makes a header-only `record_detail` card.
- The task reference notes that connected agents see an exposed task as a procedure.
- No MCP tool, scope, or authentication change in this plugin.

## Keeper Workspace Content 1.3.0 - 2026-10-09

- Exposed app tasks are now procedures, so they no longer read like an app's own task records:
  `app_procedure_list`, `app_procedure_get`, `app_procedure_input_options`,
  `app_procedure_prepare` (`procedureId`, `procedureRevision`), then `app_run_get`,
  `app_run_document_read`, `app_run_document_write`, `app_run_submit` and `app_run_cancel`. The
  `app_task_*` tools are removed.
- Pick the app first: new `app_list` lists the apps you can open without loading them, and
  `app_procedure_list` requires `appId` and loads only that app. An app that can't be opened
  returns `app_unavailable` with its reason instead of failing the whole listing.
- New read-only tools `app_view_list` and `app_view_read`: list one app's views shared with agents
  and read one's data (records with reference labels, comments, documents) with your own access.
- The skill explains when to read a view instead of preparing a task.
- Read scope only; no new scope or authentication change.

## Keeper App Author 1.6.0 - 2026-10-08

- AI tasks can propose changes to many existing records: a `many` update output takes its ids from
  a table context (`id: {in: context.<tableAlias>}`); each row names its record and only the fields
  it changes, and the review shows each row as old → new.
- New workflow step `update_records` saves many updates, and changes several rows without
  rewriting the table.
- A task input's `reference_where` narrows what a connected agent can pick from
  `app_task_input_options`, and preparing a run with another row is refused.
- New workflow binding `system.nowLocal`: now as a `datetime` field value in the requester's time
  zone.
- No MCP tool, scope, or authentication change.

## Keeper Workspace Content 1.2.1 - 2026-10-08

- `app_task_input_options` lists only the rows the app allows for an input, such as the steps
  ready for the agent; the skill says an empty list means there is nothing to do.
- No new tool, scope, or authentication change.

## Keeper App Author 1.5.0 - 2026-10-08

- Document collections: new reference pages for table roles (`collection`, `document`,
  `document_link` and `comment`, with managed fields, the `json` type and the `comments:` block),
  the `collection_list`, `collection_view`, `document_page`, `linked_documents` and `comments`
  components with their workspace resources, and the AI task `documents` context and document
  outputs (`op: create` and `op: revise`). Keeper writes the documents; a revision is accepted only
  on the text the AI read.
- App design guidance: when to use collections rather than `doc_page`, and `comment_thread` as the
  pattern for an activity timeline that includes comments (Issue Tracker, board example).
- Proposal Studio replaces Proposal Tracker (`examples/external-proposal/` is removed): a sales app
  on document collections where each opportunity owns a collection, library documents are linked
  with a role and a note, discussion and review use comment tables, and connected agents draft and
  revise documents that Keeper saves.
- No MCP tool, scope, or authentication change.

## Keeper Workspace Content 1.2.0 - 2026-10-08

- Exposed app tasks can create and revise documents in an app's document collections. The agent
  returns each document's Markdown in the submitted result instead of writing a run file; Keeper
  names and writes it on save, and refuses a revision when the document changed after the agent
  read it. The skill's task steps and the `app_task_submit` description explain both output forms.
- No new tool, scope, or authentication change.

## Keeper App Author 1.4.2 - 2026-10-06

- Time Tracker example: add `notifications.yaml`, which sends the entry owner an inbox message when
  time is logged or updated for them, including entries an administrator adds on their behalf.
- Refresh the Time Tracker "What's in the app" guide: day-grouped My entries, project-default
  billable status, duplicate-entry details, and the task column in Team reports.
- Issue Tracker README no longer points at a repository-only path.

## Keeper App Author 1.4.1 - 2026-10-06

- Ship the complete exposed-task example, Proposal Tracker (`examples/external-proposal/`): an AI
  task exposed to connected agents, with document context, an `on_approval` commit workflow, the
  review card, and the workspace documents the task reads (in the example's `workspace/` folder).
- The task reference links to the shipped example instead of a repository-only path.

## Keeper App Author 1.4.0 - 2026-10-06

- Document AI tasks: apps can let people ask AI for work. New reference pages for the task
  descriptor (`agents/*.yaml` with `kind: task`, `ai/*.md` guides, and the `on_result`,
  `on_approval`, and `by_agent` commit modes), commit workflows (`agent_commit`, with `result.*` and
  `system.agentRun.*` bindings), the `agent` mutation channel, the `agent_task_action` resource, and
  the `agent_task_runs` component.
- Add an AI task pattern example and design guidance for choosing a commit mode. The
  templated-prompt agent is marked legacy.
- No MCP tool, scope, or authentication change.

## Keeper Workspace Content 1.1.0 - 2026-10-06

- Complete Keeper app tasks that an app author has exposed (`exposure: {mcp: true}`): discover a
  task, read its guide and scoped record and document context, write run-specific Markdown outputs,
  and submit results that Keeper validates and commits through the app's existing workflow, or
  holds for review in the app's task run card.
- Nine new `app_task_*` tools. The connected agent's own model does the work; Keeper launches no
  managed worker. No change to the content tools, scopes, or authentication.

## 1.3.0 - 2026-10-04

- Retain 1.3.0 for the initial public release; this version has not been submitted or publicly
  released. Production behavioral testing is scheduled separately.
- Clarify boolean workflow guards and optional member lookups, static input defaults, dynamic
  view presets, and authoritative server timestamps.
- Document app-member workflow reads and snapshot boundaries, the restricted principal directory,
  email privacy, and platform-owned references without app delete relations.
- Clarify browser sign-in for behavioral verification and retain workflow failure coordinates
  while distinguishing expected input rejections from unexpected execution failures.
- Document commit notifications: the optional `notifications.yaml` app file, its event rules,
  recipients and inbox/push copy, and how authoring and apply carry it forward alongside the guide.
- Add grouped tables to `record_table`: `group_by` break levels (optionally bucketed by day, week,
  month, or year) with per-group totals from the columns' existing `summary`, rendered as one
  framed block per group, plus a partial-group marker when a source limit may cut a group short.
- Add column `format: date | time | datetime` for showing one part of a date or datetime value, and
  describe how short columns now pack together while one column takes the spare width.
- Document workspace folders on records (`input.variant: workspace_folder`), folder-bound
  `file_collection` sources, and how PDFs, images, and other binary files preview.
- Document deadline (`due`) signals on board cards, `period_navigation.notices` on the weekly
  timesheet grid, and DynamoDB applies that return immediately when the serving plan is unchanged.
- Update the time-tracker example: day-grouped "My entries" with time-only start and end, and
  click-to-open entry editors in "My entries" and "My week". Add notifications to the issue-tracker
  example.

## 1.0.1 - 2026-07-30

- Refine the market-facing description around complete app authoring and review-first deployment.
- Add production Service Desk screenshots to the Codex listing metadata.
- Move installation, permissions, updates, and support to the dedicated App Author documentation.
- Add reviewer-ready positive and negative evaluation cases for public marketplace submission.

## 1.0.0 - 2026-07-30

- Publish the production Keeper App Author package for Codex.
- Publish a separate Claude Code package backed by the same Keeper MCP service.
- Add Git marketplace catalogs, install instructions, branded assets, and automated validation.
