# Test Bench

UI test scenarios for a product and the record of every time they are run, by people or by agents.
Scenarios and suites say what to test; running a suite, one scenario or a selection opens a **task**
on an environment with one pending **run** per scenario, which people or agents fill in with
results. Each scenario keeps its latest result, where it ran and who ran it.

## What it shows

- **Guided flows** (`start`, `add_scenario`, `run_tests`, `delegate`, `propose_tests`): step dialogs with a done
  screen, started from a card toolbar. Nothing is saved until the last step.
- **Workflow-only state**: tasks, runs and every count on them are written only by workflows
  (`start_task`, `record_result`, `retry_run`, `set_task_status`, `delete_run`,
  `delete_scenario`), so a task's counts always follow the latest attempt of each scenario.
- **Attempts as history**: running a scenario again adds a new pending run; earlier attempts stay.
- **Many-to-many membership** through `suite_scenarios`, with a multi-pick workflow
  (`add_scenarios_to_suite`) that leaves out scenarios already in the suite.
- **Agent work**: two AI tasks exposed over MCP: `draft_scenarios` (drafts from a ticket, committed
  by `commit_drafted_scenarios`) and `record_results` (fills a task's pending runs, committed by
  `commit_results`), plus copy-prompt buttons for a coding agent and an agent-team hand-over
  (`start_agent_team_assignment`) from the Delegate flow and the suite page.
- **Scheduled flow runs**: the Delegate source is `schedulable: true`, so editors can pick Repeat
  and have a Tester team run the same tests on a schedule; `scheduled_runs` lists them with an
  `agent_team_schedules` component that links each run's task.
- **Setup in tabs**: `catalogue` keeps modules, features, environments and trackers as split
  record tables; `team` gives members the alias shown on runs.
- **Comments** on scenarios (`scenario_comments`, role `comment`) that agents read.

## Data model

| Table | Holds |
| --- | --- |
| `modules` | Parts of the product, each owned and released on its own (Checkout, Accounts). |
| `features` | A screen, flow or capability of a module, with its entry path. |
| `scenarios` | One flow with steps and expected results, its module and feature, status and last result. |
| `suites`, `suite_scenarios` | Named sets of scenarios run together. |
| `environments` | Where scenarios run (staging, a developer machine) and how to reach them. |
| `tasks`, `runs` | One go at running scenarios on one environment, and one attempt per scenario. |
| `trackers` | Where tickets live and how to file new ones. |
| `member_profiles` | Aliases for app members. Never grants access. |
| `filter_options` | Choices for the view filters. |

The seed data is a small sample (two modules, three scenarios, one suite). Every scenario
belongs to a module; a feature is optional and must belong to the same module.
