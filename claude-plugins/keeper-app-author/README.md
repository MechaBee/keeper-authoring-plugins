# Keeper App Author (renamed)

This plugin is now **MechaBee Builder** (`mechabee-builder`). This package only keeps existing
installs working and tells your agent to point you to the new plugin. It gets no more updates.

Install the new plugin and remove this one:

```bash
# Claude Code
claude plugin marketplace update mechabee
claude plugin install mechabee-builder@mechabee
claude plugin uninstall keeper-app-author@mechabee

# Codex
codex plugin marketplace upgrade mechabee
codex plugin add mechabee-builder@mechabee
```

See the [repository README](https://github.com/MechaBee/mechabee-plugins) for Antigravity.
