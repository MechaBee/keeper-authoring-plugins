# Keeper Workspace Content (renamed)

This plugin is now **MechaBee Work** (`mechabee-work`). This package only keeps existing
installs working and tells your agent to point you to the new plugin. It gets no more updates.

Install the new plugin and remove this one:

```bash
# Claude Code
claude plugin marketplace update mechabee
claude plugin install mechabee-work@mechabee
claude plugin uninstall keeper-workspace-content@mechabee

# Codex
codex plugin marketplace upgrade mechabee
codex plugin add mechabee-work@mechabee
```

See the [repository README](https://github.com/MechaBee/mechabee-plugins) for Antigravity.
