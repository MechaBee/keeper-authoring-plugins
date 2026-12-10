# How to use Test Bench

Test Bench keeps the UI test scenarios of your product and the
result of every time they are run.

## Work with: step-by-step flows

**Start here** lists the common jobs as flows that walk you through one step
at a time; nothing is saved until the last step.

- **Add a scenario**: where it belongs (module, feature, a suite),
  what it proves and its steps. The done screen offers to run it right away.
- **Run tests**: a suite, a scenario or ready scenarios you pick, the
  environment and who runs them. It opens a task.
- **Delegate to a Tester team**: the same, on a staging environment, handed to
  the Tester team you choose, which runs the scenarios in a hosted browser and
  records the results. The choice lists the Tester teams an app admin has
  switched on in Manage → Agent teams.

**Start here** also lists the queued tasks waiting for an agent.

## What to test: scenarios and suites

- A **scenario** is one flow with numbered steps and the expected result of
  each, for example "Guest checkout keeps the discount code after
  sign-in". It belongs to a module (a part of the site such as Checkout), and to
  one of its features when it is about one. New scenarios start as **Draft**; set them to **Ready** once they
  can be run. **Retired** keeps a scenario and its history out of the way.
- A **suite** is a named set of scenarios you run together, such as
  "Checkout smoke" or "Mobile release check". A scenario can be in any
  number of suites. Use **Add scenarios** on the suite page to pick several
  at once from a list you can narrow by module or name (scenarios
  already in the suite are left out), or **Add to a suite** on the scenario
  page. The suite's **Scenarios** tab
  lists them; click one to open it or **Remove from suite** (the scenario
  itself stays).

## Running: tasks and runs

You never create a task by hand. A task appears when you run something:

- **Run suite** on a suite page runs its ready scenarios.
- **Run scenario** on a scenario page runs that one.
- **Run selected** on Scenarios lets you pick any ready scenarios, narrowed
  by module.

Each asks for the environment (it must already be up), the build and who
runs it, an agent or a person. The task starts with one **pending** run per
scenario.

On the task page:

- **Record a result** fills a pending run: passed, failed, blocked or
  skipped, with step results and evidence.
- **Run again** adds a new pending attempt for a scenario, for example after
  a fix. Earlier attempts stay as history; the task's counts follow the latest
  attempt of each scenario.
- **Cancel or reopen** stops a task you won't finish, or brings it back.

A task is **Done** when nothing is pending. Click a run to see its step
results and evidence.

## Working with agents

- **Work with an agent** on a task copies a prompt for a Claude Code session
  that can reach the environment. The agent runs the pending scenarios and
  records the results.
- **Work the queue** on Tasks hands over every task waiting for an agent.
- **Draft with an agent** on Scenarios drafts new scenarios from a ticket.
  They arrive as Draft.

## Your Tester team

A Tester team is an AI tester that works in a hosted browser. An app admin
switches it on in Manage → Agent teams, with the sites it may open and, when
a site needs one, a test account.

- **Have a Tester propose tests** is a good first job. Pick the environment
  and, if you like, what to look at. The Tester explores the site and adds a
  few scenarios as **Draft**. Read them, fix what's off, and set the good ones
  to Ready. What you asked it to explore stays on the environment.
- **Delegate to a Tester team** runs Ready scenarios. The Tester follows each
  scenario's steps and records passed, failed or blocked, with screenshots.
- **It gets faster.** The first run of a scenario explores the page and saves
  a script; later runs replay that script, which is quicker and costs less.
  When the page has changed, the Tester notices and explores again.
- **What stops it.** One-time codes, CAPTCHAs, "Sign in with Google" and steps
  a scenario marks for a person. It records those scenarios as blocked and says
  why.
- **What it costs.** Each run uses AI credit, up to the limit shown before you
  hand work over. You get a summary in your inbox when it finishes.

## Run tests on a schedule

Editors and admins can have a Tester team run the same tests again and again,
for example every weekday morning on staging.

- In **Delegate to a Tester team**, pick what to run, where and which team as
  usual. On the last step choose **Repeat** instead of Now: how often, at what
  time and until when. Nothing runs yet; the first run is shown when you save.
- Each run opens a new task, hands it to the team and uses the AI credit of
  whoever saved the schedule last. A run is skipped, with a notice, when that
  credit is too low. When runs keep failing to start, for example because the
  scenario was retired or the environment removed, the schedule pauses.
- **Scheduled runs** lists the schedules: when the next run is, until when,
  how the last one went (with a link to its task) and whose credit it uses.
  Pause, resume, edit, run now or remove one there. Edit opens Delegate filled
  in; saving changes that schedule.
- Every schedule has an end date. When it passes, the schedule ends and you
  get a notice; edit it to run longer.

## Deleting

**Delete scenario** removes the scenario with all its runs and comments,
takes it out of every suite and corrects the counts of the tasks it was in.
Prefer Retired when its history still matters.
**Delete task** removes a task with its runs, for example one started by
mistake; scenarios keep their last result.
**Delete run**, in the panel of an opened run, removes that one attempt with
its screenshots and counts its task and scenario again from the runs left. A suite that has been run
can't be deleted; set it inactive instead.

## Setup

**Catalogue** holds modules, features, environments and trackers.
**Team** (admins) gives each member the alias shown on runs and tasks.
