# How to use Pen Tester

Pen Tester keeps the applications you test, where each one runs, and every finding with its proof. A finding belongs to the asset, not to one audit: when a later audit sees it again, it gets a new observation instead of becoming a second finding.

**Start here** lists the first week in order: add an environment, prove its domain and add test accounts, plan an audit for the Pentester, read the findings, and retest what you fixed.

## Set up an asset

1. **New asset** on Assets. Pick its stack: the tester adds checks for those frameworks to its core method. Mark it as a **calibration target** if it is a known-vulnerable app used to check the tester.
2. **Add an environment** for each place it runs (from Start here, or on the asset). List the hosts in scope, the paths the tester must never send to, whether real customers use it (**Production**), and choose a safety class:
   - **Local sandbox**: the tester may change anything. Audits need no approval.
   - **Shared test**: the tester changes only data owned by the test accounts.
   - **Read mostly**: no changes beyond the test accounts' own data, at a low rate.
   - **Never test**: no audit can be created.

   A production environment is always tested Read mostly.
   Agent teams can't reach `localhost`, IP addresses or ports other than 80 and 443. Give a local target a hostname such as `duck-store.internal` on the runner's network.
3. On the environment, **Add a test account** for each label you set up on the team in **Manage › Agent teams**, usually `admin`, plus `user_a` and `user_b` in two different tenants. Enter passwords in Manage only, never in this app.
4. Write the environment's **Team**: the team instance set up for it in Manage.
5. **Prove the domain.** A Pentester on MechaBee's runners tests only hosts under a domain you proved: in **Manage › Sites**, add the domain, put the DNS record it shows at your DNS provider, check it, and sign the statement that you may have it tested. One record covers the domain and every host below it, and every run checks it again. The environment's **Site proofs** list shows who signed for which domain. A workspace's own runner and practice sites such as Duck Store need no proof.

The environment says what *should* be tested; the team's job in Manage says what it *can* reach. A tester tests only hosts and accounts that appear in both, and stops if the environment lists one its job doesn't have.

## Run an audit

1. **Plan an audit** (admins): pick the environment, the mode, the window the team may work in (24 hours from now unless you set it) and the Pentester team. Saving approves the audit and the team starts on it. Anyone else uses **New audit** on the environment, and an admin approves the draft. Choose a mode:
   - **Baseline**: five passes, access control, server-side inputs, business logic, frontend, then verify and report.
   - **Changes only**: the surfaces a git range changed, then verify.
   - **Replay scenarios**: replay every active regression scenario.
   - **Retest findings**: check findings whose fix was claimed (see Retests below).
2. An admin **Approves** a draft unless the environment is a local sandbox. Approval keeps the rules on the audit, under **Rules at approval**: the window, hosts, safety, paths not to send to, test accounts and site proofs as they were then. Approval is refused while the site proof has lapsed, or after the window has ended.
3. Hand it over: **Give to Pentester** in the audit's AI menu, with a message saying which pass to run. Or work it yourself.

Or start from the environment: **Give to Pentester** in the environment's AI menu creates the audit (Baseline unless your message names another mode), approves it, since only admins hand work to the team, and runs the first pass. Hand the next passes over on the audit.
4. While the audit runs, testers **Update a pass**, **Report a finding** for each issue they reproduced, **Record an observation** for findings and scenarios they checked again, and post their run reports in the discussion.
5. **Change status** to Done with a summary.

No proof, no finding: report only what you reproduced, with the command and the observed response. Write secrets as placeholders, such as `$USER_A_COOKIE`: the app refuses text that looks like a token, key, password or session cookie. Missing headers and similar issues without an exploit are **Hardening notes**.

Each vulnerability has a **CVSS 3.1** base vector. The app computes the score from it and sets the severity to the score's band (Low 0.1–3.9, Medium 4–6.9, High 7–8.9, Critical 9–10). To add or correct a vector, use **Set CVSS vector** on the finding.

## Findings

| Status | Means | Set by |
| --- | --- | --- |
| Open | Reproduced and not fixed | Reporting it, or Reopen |
| Fix claimed | Someone says it is fixed, in a named commit or pull request | Change status |
| Verified fixed | An audit observed the fix | An observation: Fixed, verified |
| Regressed | Reproduced again after it was verified fixed | An observation: Reproduced |
| Accepted risk | Known and accepted, with the reason | Admins: Accept the risk |
| Rejected | Not a real issue, with the reason | Change status |

## Retests

When a fix is in, **Change status** to Fix claimed on the finding, with the commit or pull request. **Retests** lists those findings by asset. **Retest what you fixed** hands them to the Pentester as a Retest findings audit: it replays each finding's scenario, or checks it by hand, and the observation marks it Verified fixed or reopens it. Leave the findings empty to retest every one whose fix is claimed.

## Scheduled audits

In Plan an audit or Retest what you fixed, pick **Repeat** on Review to run it on a schedule, for example a monthly replay of every scenario or a weekly retest. Each run plans a new audit, approved by the admin who saved the schedule, with its window starting when it runs. **Scheduled audits** lists the schedules; pause, change or remove them there.

## Reports

The Pentester writes a report for each audit in the asset's documents folder. It starts with the authorisation block from Rules at approval, lists the findings with their CVSS scores, and says what it is: an automated assessment by an AI agent team under the listed rules, not a certification, and not a replacement for an accredited penetration test.

## Regression scenarios

Each confirmed vulnerability should get a **regression scenario** (from the finding's page) with an expectation that passes once the asset is safe. Replay audits run them cheaply on later releases.

## Documents

Each asset has a documents folder. The tester keeps `security-context.md` there (auth quirks, intentionally public endpoints, accepted risks), `surface-map.md` (every surface it found to test and where it found it, rebuilt by each Baseline's first pass) and its audit reports.

## Calibration targets

A calibration target is an app with a published list of known vulnerabilities, such as Duck Store. Never store that list in this workspace: a tester working here can read the workspace's files. When the audit is done, a person compares its confirmed findings with the published list and uses **Score the calibration**.
