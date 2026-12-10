# MechaBee Plugins

This public repository distributes MechaBee's plugins for Codex and Claude Code from one versioned
Git marketplace, and the same plugins packaged for Google Antigravity.

| Plugin | What it does |
| --- | --- |
| **MechaBee Builder** | Build and safely evolve declarative [MechaBee Keeper](https://mechabee.com/keeper) apps from a conversation. |
| **MechaBee Work** | Read and revise workspace content, read the views Keeper apps share, and carry out app procedures with scoped context and validated results. |

**MechaBee Builder** creates complete operational apps: schemas, records, boards, tables,
dashboards, forms, workflows, providers, and agent-assisted actions. It validates the complete
candidate, previews a path-by-path diff, and requires review before applying a change. Existing
live records are preserved by default. App files move between a local folder and Keeper by
reference, so building and deploying needs a coding agent with a shell and Node.js 18 or newer.

**MechaBee Work** works with the files in your workspaces: browse permitted folders,
read and revise text with a version check on every edit, and move larger assets with short-lived,
single-path transfer capabilities. It can also read the views Keeper apps share with agents and
carry out the procedures an app author has exposed: the agent reads the procedure's scoped records
and documents and submits validated results through the app's existing workflows, with in-app
review when the procedure asks for approval.

See the public [installation, permissions, update, and support guide](https://mechabee.com/keeper/app-author).

> **Distribution status:** the Git marketplace is available now as an independent distribution
> channel. MechaBee Builder is not yet published in OpenAI's universal Plugins Directory.

## Install for Codex

```bash
codex plugin marketplace add MechaBee/mechabee-plugins
codex plugin add mechabee-builder@mechabee
codex plugin add mechabee-work@mechabee
```

Install either plugin on its own, or both. Complete the MechaBee OAuth flow when prompted, then
start a new Codex task so the plugin's skills and tools are loaded. Each plugin authenticates
separately.

## Install for Claude Code

```bash
claude plugin marketplace add MechaBee/mechabee-plugins
claude plugin install mechabee-builder@mechabee
claude plugin install mechabee-work@mechabee
```

Install either plugin on its own, or both. Complete the MechaBee OAuth flow when prompted, then
start a new Claude Code session. Each plugin authenticates separately.

## Install for Antigravity

Antigravity installs a plugin from a local path, git URL or archive. Clone this repository, then
install the plugin folders you want:

```bash
git clone https://github.com/MechaBee/mechabee-plugins.git
agy plugin install ./mechabee-plugins/antigravity-plugins/mechabee-builder
agy plugin install ./mechabee-plugins/antigravity-plugins/mechabee-work
```

Complete the MechaBee OAuth flow when prompted, then start a new Antigravity conversation. Each
plugin authenticates separately. To update, pull the repository and install the plugin again.

## Renamed plugins

On 2026-12-10 the plugins were renamed, and this repository moved from
`MechaBee/keeper-authoring-plugins` to `MechaBee/mechabee-plugins` (the old URL redirects):

| Old name | New name |
| --- | --- |
| `keeper-app-author` | `mechabee-builder` |
| `keeper-workspace-content` | `mechabee-work` |

The old names stay in the marketplace so existing installs keep working, but they get no more
updates and their only skill tells your agent to point you to the new plugin. Install the new
names and uninstall the old ones:

```bash
claude plugin marketplace update mechabee
claude plugin install mechabee-builder@mechabee
claude plugin install mechabee-work@mechabee
claude plugin uninstall keeper-app-author@mechabee
claude plugin uninstall keeper-workspace-content@mechabee
```

In Codex, run `codex plugin marketplace upgrade mechabee`, add the new names, and remove the old
ones. For Antigravity, pull your clone and install from `antigravity-plugins/mechabee-builder` and
`antigravity-plugins/mechabee-work`.

## Update

Refresh the marketplace, then reinstall the plugin to pick up a newly published version:

```bash
# Codex
codex plugin marketplace upgrade mechabee
codex plugin add <plugin-name>@mechabee

# Claude Code
claude plugin marketplace update mechabee
claude plugin install <plugin-name>@mechabee
```

Every published release increments that plugin's version in both of its platform manifests and in
the marketplace catalogs. Plugins are versioned independently of each other.

## Start with a real brief

Try one of these after installation:

- `Build a service dispatch app with customers, equipment, work orders, technicians, and recurring maintenance.`
- `Inspect my existing Keeper app and add an approval step without changing its live records.`
- `Create a project delivery board with owners, status, due dates, and a weekly summary action.`

The plugin will discover the exact MechaBee agent and workspace, read the current Keeper contract,
and show the deployment diff before asking to apply it.

## Repository layout

```text
.
├── .agents/plugins/marketplace.json
├── .claude-plugin/marketplace.json
├── plugins/                      Codex packages
│   ├── mechabee-builder/
│   └── mechabee-work/
├── claude-plugins/                Claude Code packages
│   ├── mechabee-builder/
│   └── mechabee-work/
└── antigravity-plugins/           Antigravity packages
    ├── mechabee-builder/
    └── mechabee-work/
```

The Codex, Claude and Antigravity packages are kept separate because their manifests and validation rules can
evolve independently. Runtime resources are duplicated inside each package because plugin clients
install packages into isolated caches.

## Authentication and security

Each plugin connects to its own MechaBee MCP endpoint using MechaBee OAuth — MechaBee Builder to
`https://mechabee.com/mcp/keeper`, MechaBee Work to
`https://mechabee.com/mcp/workspace`. Do not paste access tokens, passwords, or MFA codes into
prompts. The plugin bundles contain no credentials and request separate read and write scopes.

Please report security concerns privately to [info@mechabee.com](mailto:info@mechabee.com). For
product support, visit [MechaBee Builder support](https://mechabee.com/keeper/app-author#support).

See the [privacy policy](https://mechabee.com/privacy) and
[terms of service](https://mechabee.com/terms).

## Publication materials

The reviewer-ready listing copy, test cases, release notes, and submission checklist are maintained
in [docs/MARKETPLACE_SUBMISSION.md](docs/MARKETPLACE_SUBMISSION.md).
