# `flow` Component

A flow page gives one guided flow the whole content area: a step rail at the side, one step at a
time, Review, and a done screen that fills the page. Use it for a job someone opens the app to do,
such as "Add a scenario" or "Delegate to the Tester". Keep the dialog for quick actions in the
context of a record.

```yaml
# views/delegate.yaml
view:
  id: delegate
  title: Delegate to the Tester
  description: Hand a queued task to the Tester, or make a new one from ready scenarios.
nav:
  group: {id: work_with, label: Work with, order: 1}
  order: 3
state:
  task_id: null
route_state:
  task_id: {route: taskId, mode: sync}
data_sources:
  delegate_action:
    kind: provider_resource
    provider: workspace
    resource: workflow_action
    params:
      workflow_id: assign_test_task
      label: Hand to the Tester
      input__task_id: {bind: state.task_id}   # a preset from the URL
      input__assignee_kind: agent
    action_dialog:
      layout: steps
      hidden_inputs: [assignee_kind]
      done:
        title: The Tester has started
        message: You'll get a notice in your inbox when it finishes.
        links:
          - {label: Open the task, viewId: task, query: {taskId: {bind: action.result.id}}}
components:
  flow:
    kind: flow
    data_source: delegate_action
layout:
  component: flow
```

Required: `data_source`, a workspace `workflow_action` source with `action_dialog.layout: steps`.
Optional: `empty_message`, shown when the source has no action. Everything else is the source's,
read exactly as the [step-by-step dialog](../providers/workspace.md#step-by-step-dialogs-action_dialoglayout-steps)
reads it: sections, `hidden_inputs`, presets, `done`, `on_success` and the hand-over line.

- The page's heading is the view's `title`, and under it the view's `description` (else the
  action's `description` param).
- A view holds one flow, beside `markdown_panel` intros only. Any other component is an error: a
  flow page is about one job.
- **Presets from a link:** map a URL key to state with `route_state` and bind it to an input,
  as `input__task_id` above. A done link, a [flow card](toolbar.md#flow-cards) or a row's navigate
  to `delegate?taskId=…` then opens the flow already filled in.
- **The step is in the URL** as `?flowStep=<section id>` (`review` for Review; the first step has
  none), so browser Back and Forward move between steps and a refresh keeps the step. A link to a
  step that isn't reachable yet opens the first step still missing something. `flowStep` is reserved
  on every view: a `route_state` route named `flowStep` is an error.
- **Drafts:** what someone enters is kept in the browser tab until it is saved or they choose Start
  over, so a refresh or a look at another view keeps it. A draft is dropped when the page opens with
  other presets. Closing the tab with unsaved input asks first.
- When the action is disabled (role, or the team can't start), the page shows the reason in place
  of the form. After the save, the done screen offers "Start again" besides its links.
- A [flow card](toolbar.md#flow-cards) `link` to the page shows its steps and hand-over line.

## Repeat: running a flow on a schedule

Set `schedulable: true` on the source when each run should make a new record and hand it to an
agent team, such as a nightly test run:

```yaml
data_sources:
  delegate_action:
    kind: provider_resource
    provider: workspace
    resource: workflow_action
    schedulable: true
    params: {workflow_id: start_task, input__assignee_kind: agent}
    action_dialog: {layout: steps}
    on_success:
      - type: provider_action
        provider: workspace
        action: start_agent_team_assignment
        params: {team: {bind: action.input.team}, table: tasks, record_id: {bind: action.result.id}}
```

Review then asks **When**: Now (runs as always) or Repeat: how often, at what time, the time zone,
until when, and what each run can cost. Repeat runs nothing; it saves a schedule with what the steps
collected, and each run calls the workflow as the person who saved it, then hands the record it
returns to the team. Show and change the schedules with [`agent_team_schedules`](agent-team-schedules.md).

- Its own `on_success` must hold exactly one `start_agent_team_assignment` (the workflow's
  `on_success` adds none), right after the workflow, with a literal `table`, a team (a team id or
  `{bind: action.input.<agent_team input>}`) and `record_id: {bind: action.result.id}`. Otherwise
  verification reports `VIEW_SCHEDULABLE_FLOW_HANDOVER_MISSING`, `_AMBIGUOUS` or `_RECORD`.
- Editors set up schedules, so the workflow's `allowed_roles`, when given, must include `editor`
  (`VIEW_SCHEDULABLE_FLOW_ROLES`). Only editors and admins see Repeat, and only where agent team
  schedules are on.
- Presets that are plain values (`input__assignee_kind: agent`) are applied on every run, over what
  was saved. Taking `schedulable` away pauses the flow's schedules ("target gone").
- `?flowSchedule=<id>` opens the page on a saved schedule to change it (the list's Edit does this);
  like `flowStep`, it is reserved on every view.
- Agents are not affected: they see the workflow as one action with all its inputs, and flow pages
  are not views shared with agents.
