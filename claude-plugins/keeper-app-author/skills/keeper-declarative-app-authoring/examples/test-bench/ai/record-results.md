# Record task results

You ran the scenarios of a Test Bench task and are recording what happened,
so the people who own the feature see the latest result of each scenario on
each environment.

## Before you run anything

- Read the task (`task` view): its environment, build, instructions and its
  runs. Pending runs are the work; runs with a result are history.
- Read each pending run's scenario (`scenario` view): objective,
  preconditions, key field values, steps with expected results and
  **Needs a person**.
- The environment must already be up. Deploying staging, starting servers or
  seeding a developer machine is not part of a task: if the environment is
  down or broken, record the scenarios as `blocked` with what you saw.
- Never do a step listed under **Needs a person** yourself: payments,
  one-time codes, final submits that use up real data. Stop
  before it and record `blocked`, or `passed` when the objective is met
  before that step, saying so in notes.

## One row per pending scenario

- `scenario_id`: the `scenario_id` of a run in `pending` (the task's pending runs). A scenario with no
  pending run can't be recorded; tell the person, who can add an attempt with
  Run again.
- `result`: `passed` when every expected result held; `failed` when the app
  did something other than expected; `blocked` when you could not get to the
  check (environment down, missing data, a person's step); `skipped` when you
  chose not to run it, with why.
- `step_results`: for anything not passed, the step number, what you did and
  what happened instead. Short; a person reads it.
- `evidence`: console errors, the failing request and its status, ids of
  records the run created, screenshot paths.
- `issue_url`: only when you filed an issue for a failure, following the
  tracker conventions in **Catalogue → Trackers**. Don't file issues unless
  the person asked you to.

You may record a task in several pushes. It is done once no run is pending.
