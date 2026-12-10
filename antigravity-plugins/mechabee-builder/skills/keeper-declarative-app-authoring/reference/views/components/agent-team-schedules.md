# `agent_team_schedules` Component

Lists the app's agent team schedules: what runs, the team, how often and in which time zone, until
when, the next run, the last result and whose AI credit it runs on. Editors and admins pause,
resume, edit, run now and remove schedules here. Place it next to the flow people schedule from,
such as a "Scheduled runs" page after "Delegate to a Tester team".

```yaml
# views/scheduled_runs.yaml
view:
  id: scheduled_runs
  title: Scheduled runs
components:
  schedules:
    kind: agent_team_schedules
    title: Scheduled runs
    team_kinds: [tester]                    # optional; default every team
    workflows: [start_task]                 # optional; default every schedule
    open_record: {view: task, param: taskId} # optional; where the last task opens
    empty_message: Nothing is scheduled. Use Delegate to a Tester team and pick Repeat.
layout:
  component: schedules
```

Everything is optional: `title` (default "Scheduled runs"), `description`, `team_kinds` (agent
team kinds such as `tester`; every team of those kinds), `workflows` (workflow ids; only schedules
made from a [schedulable flow](flow.md#repeat-running-a-flow-on-a-schedule) of these, so record
schedules drop out), `open_record` and `empty_message` (default "Nothing is scheduled.").

- **Who sees what.** Editors and admins see the actions; developers see the list read-only; anyone
  else, share-link viewers included, sees nothing, so the component needs no `access` of its own.
  It shows nothing on servers where agent team schedules are off.
- **Edit** of a schedule made from a flow opens that flow filled in with what was saved, on
  Review with Repeat picked; saving changes the schedule. A schedule of one record opens the
  schedule dialog. Whoever saves becomes the schedule's owner: its runs use their AI credit.
- **Run now** starts a run at once, as a scheduled run would; the schedule keeps its times.
- **`open_record`** names a view and the route param that takes a record id (`route_state`
  `{route: taskId}` on that view). The last result then links to the task the last run made.
  An unknown view or a param the view doesn't route is an error.
- Manage → Agent teams shows the same list for every team, without filters.

Agents do not see this component; they hand work over with `app_agent_team_handover`.
