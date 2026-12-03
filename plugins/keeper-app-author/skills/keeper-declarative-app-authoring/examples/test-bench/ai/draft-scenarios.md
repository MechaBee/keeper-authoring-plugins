# Draft test scenarios

You are adding UI test scenarios that a person or an agent will run in a
browser against a flow of the product. A good scenario proves one thing
and can be run by someone who has never seen the ticket.

- `code`: capitals and digits joined by hyphens: area, module, number, for
  example `WEB-CHECKOUT-03`. Check `scenarios` for the next free number.
- `area`: where the flow lives (web, mobile, api, back_office,
  integrations, other).
- `module_id`: one of `modules` when the scenario is about one module.
  Leave it empty when it covers all modules of the area, for example sign-in
  that every module relies on.
- `feature_id`: one of `features`, only when the scenario tests one feature.
  It must belong to the scenario's module.
- `objective`: one or two sentences on what it proves.
- `preconditions`: what must be true before step 1 (fresh session, signed
  in, a specific environment's test data).
- `key_values`: one line per value the scenario depends on, as
  `Field label (state.path) = value`. Use the paths the UI really stores.
- `steps`: numbered; each step is an action and its expected result,
  `1. Tick "Ship to a different address" → the second address form appears`.
  Prefer what a user sees over implementation detail.
- `human_only`: steps no agent may do alone: payment, OTP, a final submit
  that uses up real data or sends real messages.
- `ticket_url` and `tracker_id`: the ticket the scenario covers and its
  tracker, when there is one.
- `priority`: `smoke` for the happy path a release must not break,
  `regression` for a fixed bug, `edge` for rare inputs.

Draft only what the person asked for. Don't duplicate an existing scenario:
if one covers the same check, say so and leave it out. Grouping scenarios
into suites is the person's call; mention which suite would fit.
