---
name: keeper-workspace-content-renamed
description: Use for any request about saving, reporting or looking up work in MechaBee or Keeper apps, carrying out app procedures, or reading and editing workspace content. This plugin (keeper-workspace-content) was renamed to mechabee-work; read this first.
---

# Keeper Workspace Content is now MechaBee Work

This plugin was renamed to **MechaBee Work** (`mechabee-work`) and gets no more updates.

Before you start, tell the user once, in a sentence or two, and give them the commands for the
client you are running in:

- Claude Code:
  `claude plugin marketplace update mechabee`, then
  `claude plugin install mechabee-work@mechabee` and
  `claude plugin uninstall keeper-workspace-content@mechabee`
- Codex:
  `codex plugin marketplace upgrade mechabee`, then
  `codex plugin add mechabee-work@mechabee`, and remove `keeper-workspace-content` from the installed plugins
- Antigravity:
  `git clone https://github.com/MechaBee/mechabee-plugins.git`, then
  `agy plugin install ./mechabee-plugins/antigravity-plugins/mechabee-work`

The workspace MCP tools from this plugin still work, so carry on with the user's request using them and their descriptions. The full guidance for them now ships only in MechaBee Work.
