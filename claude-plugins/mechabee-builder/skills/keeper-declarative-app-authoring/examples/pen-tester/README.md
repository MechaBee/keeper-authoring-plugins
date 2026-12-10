# Pen Tester

Security testing of the applications a team owns, by people or by a Pentester agent team. An
**asset** runs in **environments** (hosts in scope, a safety class, test accounts by label); an
**audit** tests one environment inside a window, in passes; a **finding** belongs to the asset and
lasts across audits, with an **observation** each time an audit sees it again.

## What it shows

- **Guided flows** (`start`, `add_environment`, `plan_audit`, `request_retest`): a first-week card
  toolbar and flow pages that end by handing the new audit to a Pentester team
  (`start_agent_team_assignment` bound to an `agent_team` input).
- **One workflow, several flows**: `plan_audit` and `request_retest` both run `new_audit`, with
  presets (`input__mode: retest`, hidden `for_team` and `approve_now`) instead of a workflow each.
- **Scheduled flow runs**: both flow sources are `schedulable: true`; `scheduled_audits` lists the
  schedules with `agent_team_schedules`.
- **Approval that freezes its inputs**: approving an audit (`approve_audit`, or `new_audit` with
  Approve it now) writes `rules_snapshot`, a markdown copy of the hosts, safety, excluded paths,
  test accounts, site proofs and window as they were.
- **Validation checks in JavaScript**: `findings.cvss_31` computes the CVSS 3.1 base score from the
  vector and refuses a score or severity that doesn't match; `no_secrets` on findings and
  observations refuses token, key, password and cookie shapes, checking only text that changes.
- **A table written by one workflow**: `authorizations` admits only `record_authorization` through
  its `workflow` channel, which the platform calls after it checks a domain's DNS proof.
- **Dedupe by fingerprint**: `report_finding` recognises a finding the asset already has by
  method, path, CWE and account labels, and adds an observation instead.
- **Workflow-only state** throughout: refs, statuses, approval, scores and counts.

## Data model

| Table | Holds |
| --- | --- |
| `assets` | An application under test, its stacks, contacts, a calibration flag |
| `environments` | Hosts, safety class, production flag, excluded paths, proof status, team instance |
| `environment_accounts` | Test account labels, roles and tenants (passwords live in Manage) |
| `authorizations` | Who authorised testing which domain, as recorded by the platform |
| `audits` | Mode, window, brief, status, approval, rules snapshot, summary, calibration scores |
| `audit_passes` | Passes with coverage notes and the team run |
| `findings` | One issue per asset: severity, CVSS, endpoint, roles, status history |
| `observations` | What one audit saw of a finding or scenario, with proof and attachments |
| `scenarios` | Regression checks with saved scripts |
| `collections`, `documents`, `asset_documents` | Each asset's documents folder (reports, security context) |

## Agent teams

`agent-teams/pentester-job.md` is the job description pasted into Manage › Agent teams ›
Pentester: the app's rules for the team. The testing method itself is the team's own.
