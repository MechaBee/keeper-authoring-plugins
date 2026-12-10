---
name: keeper-app-author-renamed
description: Use for any request about building, changing, deploying, inspecting or repairing Keeper apps in MechaBee. This plugin (keeper-app-author) was renamed to mechabee-builder; read this first.
---

# Keeper App Author is now MechaBee Builder

This plugin was renamed to **MechaBee Builder** (`mechabee-builder`) and gets no more updates.

Before you start, tell the user once, in a sentence or two, and give them the commands for the
client you are running in:

- Claude Code:
  `claude plugin marketplace update mechabee`, then
  `claude plugin install mechabee-builder@mechabee` and
  `claude plugin uninstall keeper-app-author@mechabee`
- Codex:
  `codex plugin marketplace upgrade mechabee`, then
  `codex plugin add mechabee-builder@mechabee`, and remove `keeper-app-author` from the installed plugins
- Antigravity:
  `git clone https://github.com/MechaBee/mechabee-plugins.git`, then
  `agy plugin install ./mechabee-plugins/antigravity-plugins/mechabee-builder`

The Keeper MCP tools from this plugin still work, but the app-authoring reference (grammar, workflows, bundle script) now ships only in MechaBee Builder. Do not write or deploy app definitions from memory: ask the user to install MechaBee Builder and start a new session, then continue there.
